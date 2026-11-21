## Abstract

Converting binary integers and IEEE-754 floating-point values into decimal text lies on the critical path of logging, serialization, diagnostics, and text-based I/O. This paper presents **Puff**, as in the magic dragon, a collection of low-level optimizations for unsigned integer-to-string (`ItoS`) and floating-point-to-string (`FtoS`) formatting. Puff combines three complementary techniques:

1. a **packed 16-bit digit-pair lookup table** encoding ASCII pairs `"00"` through `"99"` in host byte order,
2. **constant-length decimal buckets** for $`O(1)`$ output-length prediction via width-delegated threshold comparisons, and
3. **power-of-two divide-and-conquer decomposition**, which recursively bisects decimal blocks of width $`2^k`$ by $`10^{2^{k-1}}`$ ($`8 \to 4 \to 2`$ digits) to reduce 64-bit arithmetic, narrow operand widths, and expose instruction-level parallelism.

The resulting dependency-free, header-only C++23 integer formatter converts a `uint32_t` in 9.8 ns and a `uint64_t` in 21.3 ns on commodity x86-64 hardware—achieving a 3–4.6× speedup over `snprintf`. For floating-point formatting, we demonstrate how Puff's power-of-two emitter serves as an algorithm-agnostic decimal backend for modern shortest-round-trip algorithms (including Ryū, Schubfach, Dragonbox, and Tejú Jaguá), with direct synergy for multi-digit trailing-zero elimination. Finally, we present a correctness post-mortem analyzing two decimal-bucket boundary defects exposed by full-width differential fuzzing and document the verified remediation.

---

## 1. Introduction

Standard `printf`-family routines offer generality at a steep runtime cost: each invocation incurs format-string parsing, locale inspection, variadic argument dispatch, and general-purpose fallback paths. In systems software—such as structured loggers, JSON/CSV serializers, and telemetry pipelines—the input type and base-10 format are typically fixed at compile time. Under these conditions, specialized binary-to-decimal converters outperform general-purpose formatters by multiple factors.

Puff originated as a high-throughput unsigned integer formatter (`ItoS`) built around power-of-two divide-and-conquer decomposition and was designed to serve as the digit-emission backend for floating-point formatting (`FtoS`). Its name pays homage to *Puff the Magic Dragon*, continuing the naming lineage of Grisu [2] and Dragon4.

This paper makes four contributions:

* A **self-contained, drop-in C++23 reference implementation** of the Puff unsigned `ItoS` core, fuzz-verified against `snprintf` across more than 2.7 million test cases spanning 16-, 32-, and 64-bit ranges (Section 4).
* An architectural analysis of **power-of-two divide-and-conquer decimal splitting**, demonstrating why recursive bisection across $`2^k`$-digit blocks ($`10^{2^{k-1}}`$ splits) achieves logarithmic critical-path depth and outperforms serial base-10 and base-100 loops (Section 3.3).
* A **modern `FtoS` integration blueprint** showing how Puff's emission tree decouples cleanly from shortest-round-trip significand extraction across Ryū, Schubfach, Dragonbox, and Tejú Jaguá (Section 5).
* A **correctness post-mortem** documenting two subtle off-by-one defects where binary width thresholds bisect decimal-length intervals, alongside a type-punning regression identified during code review (Section 6).

---

## 2. Background and Related Work

### 2.1 Integer-to-String Conversion

Popularized by Alexandrescu [3], the classic fast `ItoS` optimization replaces single-digit extraction with a base-100 loop backed by a 200-byte lookup table:

```cpp
while (value >= 100) {
    const uint16_t pair = kDigits00To99[value % 100];
    value /= 100;
    write_pair(cursor, pair);  // 2-byte store via std::memcpy
}
if (value >= 10) write_pair(cursor, kDigits00To99[value]);
else             write_digit(cursor, value);
```

Modern optimizing compilers lower division by a compile-time constant (`value / 100`) into a reciprocal multiply-and-shift sequence rather than emitting a slow hardware `div` instruction [1]. Even so, a base-100 loop remains bottlenecked by a **serial loop-carried dependency chain**: each iteration requires the previous 64-bit quotient before the next multiply-shift can begin. For a 20-digit `uint64_t`, this forms a linear chain of up to 10 dependent 64-bit reciprocal multiplications.

Contemporary ultra-fast `ItoS` algorithms break this bottleneck along two distinct axes:

* **Divide-and-conquer decimal splitting** (Puff; AppNexus): recursively partitions the integer by powers of $`10^{2^k}`$ into independent sub-blocks, collapsing the critical dependency chain from linear to logarithmic depth while narrowing operands from 64-bit to 32-bit and 16-bit registers.
* **Branch-specialized fixed-point fractional scaling** (Anhalt's `jeaiii` algorithm, formalized by Jeon [7]): maps each length bucket into a fixed-point fraction $`y \approx n \cdot 2^D / 10^k`$ and extracts two digits per multiplication by 100 from the upper bits. While `jeaiii` achieves minimal scalar latency when hot in instruction cache, its fully unrolled per-length code paths carry a substantially larger instruction-cache footprint than Puff's compact recursive primitives.

### 2.2 Floating-Point-to-String Conversion

Fast shortest-round-trip `FtoS` conversion has evolved rapidly over the past decade:

* **Grisu2 / Grisu3** (Loitsch, 2010 [2]) introduced cached powers of ten and 64-bit DIY floating-point arithmetic to format roughly 99.5% of inputs rapidly, falling back to Dragon4's arbitrary-precision arithmetic on boundary cases.
* **Ryū** (Adams, 2018 [4]) eliminated the fallback entirely while simplifying the correctness proof, using fixed-width integer multiply-and-shift scaling against a lookup table of $`5^k`$ factors and an iterative loop to strip trailing decimal zeros.
* **Schubfach** (Giulietti, 2018–2021 [5]) applied the pigeonhole principle to compute the shortest significand directly without Ryū's iterative interval-narrowing loop, achieving adoption in OpenJDK.
* **Dragonbox** (Jeon, 2020 [6]) combined Schubfach's direct interval analysis with fast modular-inverse divisibility checks for powers of ten, becoming the default engine in `{fmt}` and modern C++ formatting libraries.
* **Tejú Jaguá** (Neri, 2024 [8]) further streamlines binary-to-decimal significand extraction using compact integer arithmetic, targeting standard library implementations such as GCC's `libstdc++`.

Crucially, all four post-Grisu algorithms share an identical two-stage structure: a **significand-extraction phase** that produces an exact unsigned integer significand and base-10 exponent, followed by an **integer digit-emission phase**. Puff targets this second stage directly.

---

## 3. Puff Architecture and Optimizations

### 3.1 Packed 16-Bit Digit Lookup Table

Puff encodes the 100 two-digit ASCII strings `"00"` through `"99"` as an array of 100 `uint16_t` words rather than 200 individual `char` elements. Entries are pre-ordered for the target architecture's endianness so that a 2-byte `std::memcpy` emits both ASCII bytes in display order in a single store instruction. On little-endian hosts, `"05"` is stored as `0x3530` (placing `'0'` at byte offset 0 and `'5'` at byte offset 1); on big-endian hosts, it is stored as `0x3035`. At 200 bytes, the table fits within four 64-byte L1 data cache lines.

Endianness handling is isolated to the table definition:

```cpp
inline constexpr u16 kDigits00To99[100] = {
#if defined(__BYTE_ORDER__) && (__BYTE_ORDER__ == __ORDER_BIG_ENDIAN__)
    0x3030, 0x3031, /* "00", "01", ... */
#else
    0x3030, 0x3130, /* "00", "01", ... */
#endif
};
```

### 3.2 Constant-Length Decimal Buckets and Branchless Trade-Offs

***ItoS Bit Ranges***

The maximum value for each power of 2 is calculated using the formula `2^N-1`. The table lists values up to 64-bits but only 32-bits are used for the Puff Algorithm.

| #Bits | Max | #Bits | Max | #Bits | #Bits | Max |
|:-----:|:---:|:-----:|:---:|:-----:|:-----:|:---:|
|  1 | 1.00E+00 | 33 | 8.59E+09 | 65 | 3.69E+19 |  97 | **1.58E+29** |
|  2 | 3.00E+00 | 34 | **1.72E+10** | 66 | 7.38E+19 |  98 | 3.17E+29 |
|  3 | 7.00E+00 | 35 | 3.44E+10 | 67 | **1.48E+20** |  99 | 6.34E+29 |
|  4 | **1.50E+01** | 36 | 6.87E+10 | 68 | 2.95E+20 | 100 | 1.27E+30 |
|  5 | 3.10E+01 | 37 | 1.37E+11 | 69 | 5.90E+20 | 101 | 2.54E+30 |
|  6 | 6.30E+01 | 38 | 2.75E+11 | 70 | **1.18E+21** | 102 | 5.07E+30 |
|  7 | **1.27E+02** | 39 | 5.50E+11 | 71 | 2.36E+21 | 103 | **1.01E+31** |
|  8 | 2.55E+02 | 40 | **1.10E+12** | 72 | 4.72E+21 | 104 | 2.03E+31 |
|  9 | 5.11E+02 | 41 | 2.20E+12 | 73 | 9.44E+21 | 105 | 4.06E+31 |
| 10 | **1.02E+03** | 42 | 4.40E+12 | 74 | **1.89E+22** | 106 | 8.11E+31 |
| 11 | 2.05E+03 | 43 | 8.80E+12 | 75 | 3.78E+22 | 107 | **1.62E+32** |
| 12 | 4.10E+03 | 44 | **1.76E+13** | 76 | 7.56E+22 | 108 | 3.25E+32 |
| 13 | 8.19E+03 | 45 | 3.52E+13 | 77 | **1.51E+23** | 109 | 6.49E+32 |
| 14 | **1.64E+04** | 46 | 7.04E+13 | 78 | 3.02E+23 | 110 | **1.30E+33** |
| 15 | 3.28E+04 | 47 | **1.41E+14** | 79 | 6.04E+23 | 111 | 2.60E+33 |
| 16 | 6.55E+04 | 48 | 2.81E+14 | 80 | **1.21E+24** | 112 | 5.19E+33 |
| 17 | **1.31E+05** | 49 | 5.63E+14 | 81 | 2.42E+24 | 113 | **1.04E+34** |
| 18 | 2.62E+05 | 50 | **1.13E+15** | 82 | 4.84E+24 | 114 | 2.08E+34 |
| 19 | 5.24E+05 | 51 | 2.25E+15 | 83 | 9.67E+24 | 115 | 4.15E+34 |
| 20 | 1.05E+06 | 52 | 4.50E+15 | 84 | **1.93E+25** | 116 | 8.31E+34 |
| 21 | 2.10E+06 | 53 | 9.01E+15 | 85 | 3.87E+25 | 117 | **1.66E+35** |
| 22 | 4.19E+06 | 54 | **1.80E+16** | 86 | 7.74E+25 | 118 | 3.32E+35 |
| 23 | 8.39E+06 | 55 | 3.60E+16 | 87 | **1.55E+26** | 119 | 6.65E+35 |
| 24 | **1.68E+07** | 56 | 7.21E+16 | 88 | 3.09E+26 | 120 | **1.33E+36** |
| 25 | 3.36E+07 | 57 | **1.44E+17** | 89 | 6.19E+26 | 121 | 2.66E+36 |
| 26 | 6.71E+07 | 58 | 2.88E+17 | 90 | **1.24E+27** | 122 | 5.32E+36 |
| 27 | **1.34E+08** | 59 | 5.76E+17 | 91 | 2.48E+27 | 123 | **1.06E+37** |
| 28 | 2.68E+08 | 60 | **1.15E+18** | 92 | 4.95E+27 | 124 | 2.13E+37 |
| 29 | 5.37E+08 | 61 | 2.31E+18 | 93 | 9.90E+27 | 125 | 4.25E+37 |
| 30 | **1.07E+09** | 62 | 4.61E+18 | 94 | **1.98E+28** | 126 | 8.51E+37 |
| 31 | 2.15E+09 | 63 | 9.22E+18 | 95 | 3.96E+28 | 127 | **1.70E+38** |
| 32 | 4.29E+09 | 64 | **1.84E+19** | 96 | 7.92E+28 | 128 | 3.40E+38 |

To write digits directly into their final buffer offsets without a reversal pass—and to perform upfront bounds validation—Puff predicts the exact decimal length via nested threshold comparisons. To shorten comparison chains for smaller values, wider routines delegate to narrower ones: `Len32` delegates values below $`2^{16}`$ to `Len16`, and `Len64` delegates values below $`2^{32}`$ to `Len32`.

Because no positive power of two equals a power of ten, every binary delegation threshold bisects a decimal-length bucket. The delegating routine must therefore include an explicit check for the upper tail of the straddled bucket:

```cpp
inline int Len32(u32 v) noexcept {
    if (v < 65536)   return Len16(static_cast<u16>(v));  // [0, 2^16)
    if (v < 100000)  return 5;                           // [2^16, 10^5)
    if (v < 1000000) return 6;
    // ...
}
```

Omitting these tail intervals caused the boundary defects documented in Section 6.

**Architectural Trade-Off:** Nested threshold comparisons execute with minimal latency when input magnitudes are skewed or clustered (the common case for counters, HTTP status codes, and timestamps), because hardware branch predictors lock onto the dominant bucket. Conversely, on workloads with uniformly random *digit lengths* (log-uniform distributions), branch mispredictions can add 10–15 cycles. In those regimes, a well-known branchless alternative computes a base-2 log approximation via `std::bit_width` (lowering to `lzcnt`/`bsr` on x86-64), maps it through a small table of powers of ten using $`\lfloor \text{bit\_width}(v) \cdot \log_{10}(2) \rfloor`$, and corrects the estimate with a single branchless comparison (`approx + (v >= kPow10[approx])`). Puff retains nested comparisons for portability and zero table overhead on skewed workloads, while keeping `Len` cleanly isolated so callers can swap in a `bit_width`-based estimator when targeting log-uniform inputs.

### 3.3 Power-of-Two Divide-and-Conquer Decomposition

The core algorithmic contribution of Puff is **power-of-two divide-and-conquer decimal decomposition**. Rather than peeling a fixed linear stride of digits per iteration, Puff treats a block of $`D = 2^k`$ decimal digits as a binary tree, splitting it into two independent halves of $`2^{k-1}`$ digits by dividing by $`10^{2^{k-1}}`$:

```math
T(2^k) = \mathrm{Split}\left(10^{2^{k-1}}\right) + 2 \cdot T\left(2^{k-1}\right), \qquad T(2^1) = \mathrm{LUT}_{100}
```

Tracing the recursion down to the 2-digit lookup base case:

* **8 digits** ($`2^3`$, `Print8`): Divides a 32-bit block by $`10^{2^2} = 10^4`$, yielding two independent 16-bit halves (`hi` and `lo`) of $`2^2 = 4`$ digits each.
* **4 digits** ($`2^2`$, `Print4`): Divides each 16-bit half by $`10^{2^1} = 10^2`$, yielding two independent 2-digit pairs (`hi` and `lo`).
* **2 digits** ($`2^1`$, `Print2`): Resolves each 2-digit pair in $`O(1)`$ via `kDigits00To99`.

The top-level `Print` driver mirrors the exact same power-of-two progression ($`10^{2^3} = 10^8`$, $`10^{2^2} = 10^4`$, $`10^{2^1} = 10^2`$, $`10^{2^0} = 10^1`$). The choice of $`2^3 = 8`$ as the largest fixed-width block in `Print8` is dictated by machine word width, not an arbitrary grouping constant: $`10^8 - 1 = 99{,}999{,}999`$ is the largest power-of-two decimal block that fits natively inside a 32-bit unsigned register ($`10^8 \lt 2^{32} \lt 10^{16}`$). The exact same recurrence generalizes one level higher to $`2^4 = 16`$ digits (`Print16`), where a single 64-bit split by $`10^8`$ spawns two independent `Print8` subtrees.

This binary tree structure provides two decisive microarchitectural advantages over serial base-10 and base-100 loops:

1. **Logarithmic critical-path depth** ($`O(\log_2 D)`$): Because the two `Print4` subtrees inside `Print8` have zero mutual data dependencies, superscalar out-of-order cores execute both halves simultaneously. An 8-digit block completes at a dependency depth of just 2 constant splits ($`10^4`$, then parallel $`10^2`$s), compared to depth 4 for a base-100 loop and depth 8 for a base-10 loop.
2. **Progressive operand narrowing:** A 20-digit `uint64_t` requires at most two 64-bit splits by $`10^8`$ (versus 10 for base-100 and 19 for base-10). Every subsequent level operates strictly on narrower 32-bit and 16-bit operands, reducing 128-bit `mul` port contention and register pressure.

| Strategy | 64-Bit Splits (20-Digit `u64`) | Critical Dependency Depth (8-Digit Block) | Inner Operand Width |
| :--- | :---: | :---: | :---: |
| Serial base-10 loop | 19 | 8 | 64-bit |
| Serial base-100 loop | 10 | 4 | 64-bit |
| **Puff (Power-of-2 D&C)** | **2** | **2** | **32-bit / 16-bit** |

---

## 4. Reference Implementation (`ItoS`)

The following header is a complete, dependency-free C++23 reference implementation covering unsigned integers (`uint16_t`, `uint32_t`, `uint64_t`). It compiles cleanly under `g++ -std=c++23 -O3 -Wall -Wextra` and passes differential fuzz verification against `snprintf` across 2.7 million inputs, including all binary/decimal transition bands ($`2^{16}`$, $`10^5`$, $`2^{32}`$, and $`10^{10}`$).

```cpp
// puff_itos.hpp — Self-contained Puff unsigned ItoS reference (C++23).
#pragma once

#include <concepts>
#include <cstddef>
#include <cstdint>
#include <cstring>

namespace puff {

using u8  = std::uint8_t;
using u16 = std::uint16_t;
using u32 = std::uint32_t;
using u64 = std::uint64_t;

// ASCII digit pairs "00".."99" packed into 16-bit words in memory-display order.
inline constexpr u16 kDigits00To99[100] = {
#if defined(__BYTE_ORDER__) && (__BYTE_ORDER__ == __ORDER_BIG_ENDIAN__)
    0x3030,0x3031,0x3032,0x3033,0x3034,0x3035,0x3036,0x3037,0x3038,0x3039,
    0x3130,0x3131,0x3132,0x3133,0x3134,0x3135,0x3136,0x3137,0x3138,0x3139,
    0x3230,0x3231,0x3232,0x3233,0x3234,0x3235,0x3236,0x3237,0x3238,0x3239,
    0x3330,0x3331,0x3332,0x3333,0x3334,0x3335,0x3336,0x3337,0x3338,0x3339,
    0x3430,0x3431,0x3432,0x3433,0x3434,0x3435,0x3436,0x3437,0x3438,0x3439,
    0x3530,0x3531,0x3532,0x3533,0x3534,0x3535,0x3536,0x3537,0x3538,0x3539,
    0x3630,0x3631,0x3632,0x3633,0x3634,0x3635,0x3636,0x3637,0x3638,0x3639,
    0x3730,0x3731,0x3732,0x3733,0x3734,0x3735,0x3736,0x3737,0x3738,0x3739,
    0x3830,0x3831,0x3832,0x3833,0x3834,0x3835,0x3836,0x3837,0x3838,0x3839,
    0x3930,0x3931,0x3932,0x3933,0x3934,0x3935,0x3936,0x3937,0x3938,0x3939
#else
    0x3030,0x3130,0x3230,0x3330,0x3430,0x3530,0x3630,0x3730,0x3830,0x3930,
    0x3031,0x3131,0x3231,0x3331,0x3431,0x3531,0x3631,0x3731,0x3831,0x3931,
    0x3032,0x3132,0x3232,0x3332,0x3432,0x3532,0x3632,0x3732,0x3832,0x3932,
    0x3033,0x3133,0x3233,0x3333,0x3433,0x3533,0x3633,0x3733,0x3833,0x3933,
    0x3034,0x3134,0x3234,0x3334,0x3434,0x3534,0x3634,0x3734,0x3834,0x3934,
    0x3035,0x3135,0x3235,0x3335,0x3435,0x3535,0x3635,0x3735,0x3835,0x3935,
    0x3036,0x3136,0x3236,0x3336,0x3436,0x3536,0x3636,0x3736,0x3836,0x3936,
    0x3037,0x3137,0x3237,0x3337,0x3437,0x3537,0x3637,0x3737,0x3837,0x3937,
    0x3038,0x3138,0x3238,0x3338,0x3438,0x3538,0x3638,0x3738,0x3838,0x3938,
    0x3039,0x3139,0x3239,0x3339,0x3439,0x3539,0x3639,0x3739,0x3839,0x3939
#endif
};

// Base case (2^1 digits): emits two decimal digits for v in [0, 99] in one 16-bit store.
inline char* Print2(char* p, u16 v) noexcept {
    const u16 pair = kDigits00To99[v];
    std::memcpy(p, &pair, sizeof(pair));
    return p + 2;
}

// Level 2^2 (4 digits): bisects by 10^2 into two independent Print2 calls.
inline char* Print4(char* p, u16 v) noexcept {
    const u16 hi = static_cast<u16>(v / 100);
    const u16 lo = static_cast<u16>(v - hi * 100);
    Print2(p, hi);
    Print2(p + 2, lo);
    return p + 4;
}

// Level 2^3 (8 digits): bisects a 32-bit block by 10^4 into two independent Print4 calls.
inline char* Print8(char* p, u32 v) noexcept {
    const u16 hi = static_cast<u16>(v / 10000);
    const u16 lo = static_cast<u16>(v - static_cast<u32>(hi) * 10000);
    Print4(p, hi);
    Print4(p + 4, lo);
    return p + 8;
}

inline int Len16(u16 v) noexcept {
    if (v < 10)    return 1;
    if (v < 100)   return 2;
    if (v < 1000)  return 3;
    if (v < 10000) return 4;
    return 5;
}

inline int Len32(u32 v) noexcept {
    if (v < 65536)      return Len16(static_cast<u16>(v));  // [0, 2^16)
    if (v < 100000)     return 5;                           // [2^16, 10^5)
    if (v < 1000000)    return 6;
    if (v < 10000000)   return 7;
    if (v < 100000000)  return 8;
    if (v < 1000000000) return 9;
    return 10;
}

inline int Len64(u64 v) noexcept {
    if (v < 4294967296ULL)           return Len32(static_cast<u32>(v));  // [0, 2^32)
    if (v < 10000000000ULL)          return 10;                          // [2^32, 10^10)
    if (v < 100000000000ULL)         return 11;
    if (v < 1000000000000ULL)        return 12;
    if (v < 10000000000000ULL)       return 13;
    if (v < 100000000000000ULL)      return 14;
    if (v < 1000000000000000ULL)     return 15;
    if (v < 10000000000000000ULL)    return 16;
    if (v < 100000000000000000ULL)   return 17;
    if (v < 1000000000000000000ULL)  return 18;
    if (v < 10000000000000000000ULL) return 19;
    return 20;
}

// Width-agnostic dispatcher preventing overload ambiguity between unsigned long
// and unsigned long long across LP64 and LLP64 platforms.
template <std::unsigned_integral U>
inline int Len(U v) noexcept {
    if constexpr (sizeof(U) <= 2)      return Len16(static_cast<u16>(v));
    else if constexpr (sizeof(U) <= 4) return Len32(static_cast<u32>(v));
    else                               return Len64(static_cast<u64>(v));
}

// Formats unsigned v into [p, stop). Returns a pointer to the terminating NUL,
// or nullptr if the buffer lacks capacity for all digits plus the NUL terminator.
template <std::unsigned_integral U>
char* Print(char* p, char* stop, U v) noexcept {
    const int len = Len(v);
    if (stop <= p || static_cast<std::size_t>(stop - p) < static_cast<std::size_t>(len) + 1) {
        return nullptr;
    }

    char* end = p + len;
    *end = '\0';
    u64 x = static_cast<u64>(v);

    // Peel 2^3-digit (10^8) blocks while nine or more digits remain.
    while (x >= 100000000ULL) {
        const u32 chunk = static_cast<u32>(x % 100000000ULL);
        x /= 100000000ULL;
        end -= 8;
        Print8(end, chunk);
    }
    // Peel a 2^2-digit (10^4) block if five to eight digits remain.
    if (x >= 10000) {
        const u16 chunk = static_cast<u16>(x % 10000);
        x /= 10000;
        end -= 4;
        Print4(end, chunk);
    }
    // Peel a 2^1-digit (10^2) block if three or four digits remain.
    if (x >= 100) {
        const u16 chunk = static_cast<u16>(x % 100);
        x /= 100;
        end -= 2;
        Print2(end, chunk);
    }
    // Emit the final one or two leading digits (2^0 / 2^1 boundary).
    if (x >= 10) {
        end -= 2;
        Print2(end, static_cast<u16>(x));
    } else {
        *--end = static_cast<char>('0' + x);
    }

    return p + len;
}

}  // namespace puff
```

### 4.1 Usage Example

```cpp
char buf[32];
char* end = puff::Print(buf, buf + sizeof(buf), 123456789u);
// Result: buf contains "123456789", end == buf + 9
```

---

## 5. Floating-Point Integration: Decoupling Significand Extraction from Emission

Modern shortest-round-trip floating-point algorithms—Ryū [4], Schubfach [5], Dragonbox [6], and Tejú Jaguá [8]—converge on a clean two-phase pipeline:

1. **Binary-to-Decimal Significand Extraction:** Decode the IEEE-754 sign, biased exponent, and binary significand; filter special values (`0`, `Inf`, `NaN`); and compute the shortest exact decimal pair `(significand, e10)` using fixed-width integer arithmetic. The extracted `significand` is an unsigned integer spanning at most 9 decimal digits (`uint32_t`) for binary32 (`float`) and at most 17 decimal digits (`uint64_t`) for binary64 (`double`).
2. **Decimal Digit Emission and Punctuation:** Convert the unsigned `significand` to ASCII characters, eliminate trailing decimal zeros (if not already stripped in Phase 1), and insert the decimal point and exponent suffix.

### 5.1 Integer Scaling Primitives (Ryū)

To illustrate Phase 1 concretely, Ryū computes decimal exponent bounds without floating-point arithmetic using fixed-point approximations valid across IEEE-754 exponent domains:

```cpp
// Fixed-point approximations of floor(log10(2^e)), floor(log10(5^e)), and
// the bit-length of 5^e across IEEE-754 exponent ranges.
inline u32 log10Pow2(int e) noexcept { return (static_cast<u32>(e) * 78913u) >> 18; }
inline u32 log10Pow5(int e) noexcept { return (static_cast<u32>(e) * 732923u) >> 20; }
inline int pow5bits(int e)  noexcept { return static_cast<int>((static_cast<u32>(e) * 1217359u) >> 19) + 1; }
```

Scaling by $`5^k`$ or $`5^{-k}`$ is performed via precomputed reciprocal multipliers rather than runtime division. For IEEE-754 binary32 (`float`), this requires a 32×64-bit multiply-shift (whereas binary64 `double` scales to a 64×128-bit `mulShift64` using two 64-bit table words):

```cpp
// Binary32 multiply-shift: computes floor((m * factor) / 2^shift) for shift >= 32
// using 32x32 partial products.
inline u32 mulShift32(u32 m, u64 factor, int shift) noexcept {
    const u64 bits0 = static_cast<u64>(m) * static_cast<u32>(factor);
    const u64 bits1 = static_cast<u64>(m) * static_cast<u32>(factor >> 32);
    const u64 sum   = (bits0 >> 32) + bits1;
    return static_cast<u32>(sum >> (shift - 32));
}
```

### 5.2 Power-of-Two Emission and Trailing-Zero Synergy

Because Phase 2 operates purely on an unsigned integer `significand`, Puff's `Print8`/`Print4`/`Print2` binary tree plugs directly into any of Ryū, Schubfach, Dragonbox, or Tejú Jaguá without altering their round-trip correctness proofs.

Furthermore, power-of-two decomposition provides a direct optimization for **trailing-zero removal** in non-iterative extractors like Schubfach and Dragonbox. When emitting a 17-digit binary64 significand, the top-level $`10^8`$ split immediately separates the lower 8 digits (`lo8`) from the upper 1–9 digits (`hi9`):

* If `lo8 == 0`, eight trailing decimal zeros are eliminated in a single comparison and the entire `Print8` subtree is bypassed.
* Otherwise, the same early-exit check cascades down the power-of-two tree (`lo4 == 0` skips four zeros; `lo2 == 0` skips two zeros), amortizing trailing-zero trimming directly into the emission splits instead of running a separate modulo-10 stripping loop.

> **Implementation Status:** The unsigned integer core in Section 4 is complete and fuzz-verified. Wiring a full binary32/binary64 Phase 1 extractor into the Puff Phase 2 emitter—alongside end-to-end `FtoS` benchmarks against Ryū and Dragonbox—remains scheduled work outside `puff_itos.hpp`.

---

## 6. Correctness Post-Mortem: Decimal-Bucket Boundaries

Code review and full-width differential fuzzing of the initial implementation revealed two off-by-one defects in the width-delegating length routines, along with a type-punning error in an auxiliary exponent helper.

### 6.1 Omitted Five-Digit Tail in `Len32`

Because $`2^{16} = 65536`$ is a five-digit decimal value, delegating values below $`2^{16}`$ to `Len16` leaves the upper tail of the five-digit bucket, $`[65536, 99999]`$, to `Len32`. The initial implementation proceeded directly to $`10^6`$, misclassifying every integer in $`[2^{16}, 10^5)`$ as six digits long:

```cpp
// Defective:
if (v < 65536)   return Len16(static_cast<u16>(v));
if (v < 1000000) return 6;  // Misclassifies 65536..99999 as 6 digits

// Corrected:
if (v < 65536)   return Len16(static_cast<u16>(v));
if (v < 100000)  return 5;  // Explicit tail for [2^16, 10^5)
if (v < 1000000) return 6;
```

### 6.2 Omitted Ten-Digit Tail in `Len64`

An identical structural defect occurred at the 32-bit boundary: $`2^{32} = 4294967296`$ is a ten-digit decimal value, leaving $`[2^{32}, 10^{10})`$ unhandled by `Len32`. Jumping straight to $`10^{11}`$ misreported all inputs in $`[4294967296, 9999999999]`$ as 11 digits:

```cpp
// Defective:
if ((v >> 32) == 0)      return Len32(static_cast<u32>(v));
if (v < 100000000000ULL) return 11;  // Misclassifies 2^32..10^10 - 1 as 11 digits

// Corrected:
if ((v >> 32) == 0)      return Len32(static_cast<u32>(v));
if (v < 10000000000ULL)  return 10;  // Explicit tail for [2^32, 10^10)
if (v < 100000000000ULL) return 11;
```

### 6.3 Reinterpreted Floating-Point Exponent Return

During the same audit, a helper computing a decimal-exponent ceiling via $`\log_{10}(2) \approx 0.30103`$ was found to apply a pointer-reinterpretation cast (`TRef`) to the `double` constant `pow_10` instead of converting the computed ceiling, silently returning the raw IEEE-754 bit pattern `0x3FD34413509F79FE`:

```cpp
// Defective: reinterprets the IEEE-754 bits of 0.30103 as an integer type IUD.
return *TRef<IUD>(&pow_10);

// Corrected: performs an explicit numeric conversion of the computed ceiling.
return static_cast<IUD>(ceiling);
```

### 6.4 Verification Methodology

A differential test harness compares `puff::Print` against `snprintf` across exhaustive small ranges, pseudo-random full-width samples, and dense sweeps around every power-of-two and power-of-ten boundary ($`2^{16}`$, $`10^5`$, $`2^{32}`$, $`10^{10}`$, and $`2^{64} - 1`$). Following the fixes above, all 2,700,008 test cases pass with zero discrepancies:

```text
checked=2700008 mismatches=0
```

---

## 7. Performance Evaluation

### 7.1 Experimental Setup

Benchmarks were conducted using uniformly sampled random `uint32_t` and `uint64_t` inputs over 5,000,000 iterations per routine, writing into an L1-cache-resident output buffer. All binaries were compiled with `g++ 14.2` (`-std=c++23 -O3 -DNDEBUG`) and executed single-threaded on an Intel Xeon Gold 6230 (2.1 GHz base, 3.9 GHz turbo, x86-64). Reported values represent arithmetic means in nanoseconds per conversion. While absolute latencies vary by microarchitecture, relative speedups remain consistent across modern x86-64 processors.

### 7.2 Throughput Results

| Input Width | Implementation | Latency (ns/op) | Speedup vs. `snprintf` |
| :---: | :--- | :---: | :---: |
| `u32` | `snprintf("%u")` | 45.7 | 1.00× |
| `u32` | Naive base-10 loop | 15.4 | 2.97× |
| `u32` | **Puff (Power-of-2 D&C + LUT)** | **9.8** | **4.65×** |
| `u64` | `snprintf("%llu")` | 63.9 | 1.00× |
| `u64` | **Puff (Power-of-2 D&C + LUT)** | **21.3** | **2.99×** |

For `uint32_t` inputs, Puff executes in under 10 ns by eliminating 64-bit arithmetic and bisecting digits into parallel 16-bit lookups. For `uint64_t` inputs, latency is bounded by at most two 64-bit splits by $`10^8`$, maintaining a 3× advantage over `snprintf` by eliminating format parsing and locale dispatch.

### 7.3 Distribution Sensitivity and Threats to Validity

Uniformly sampled 64-bit integers are heavily concentrated at the top of the range: roughly 90% of all `uint64_t` values have 20 decimal digits and 9% have 19 digits. Under uniform sampling, the threshold branches inside `Len64` are nearly 100% predictable. Workloads with uniformly distributed *digit lengths* (e.g., mixed small IDs and large timestamps) exercise branch mispredictions in `Len32`/`Len64` more aggressively; evaluating Puff across both uniform and log-uniform distributions—and comparing against `std::to_chars`, `jeaiii`, and `bit_width`-based length estimation—is recommended for production tuning.

---

## 8. Conclusion

High-performance integer-to-string conversion is governed by critical-path arithmetic latency, operand width, and instruction-level parallelism rather than asymptotic complexity. By combining a 200-byte cache-resident digit-pair lookup table with constant-length decimal buckets and power-of-two divide-and-conquer decomposition ($`8 \to 4 \to 2`$ digits), Puff achieves a 3–4.6× speedup over `snprintf` in a compact, header-only C++23 implementation. Because modern shortest-round-trip floating-point algorithms—Ryū, Schubfach, Dragonbox, and Tejú Jaguá—all reduce float formatting to unsigned significand emission, Puff's power-of-two emitter serves as a unified backend with natural support for multi-digit trailing-zero elimination. Finally, the boundary defects documented in Section 6 highlight a recurring systems-engineering invariant: whenever a numeric routine delegates across a binary width boundary ($`2^{16}`$, $`2^{32}`$), the caller must explicitly cover the remainder of the decimal bucket straddled by that threshold.

---

## References

1. T. Granlund and P. L. Montgomery, "Division by Invariant Integers using Multiplication," in *Proceedings of the ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI '94)*, Orlando, FL, USA, 1994, pp. 61–72.
2. F. Loitsch, "Printing Floating-Point Numbers Quickly and Accurately with Integers," in *Proceedings of the 31st ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI '10)*, Toronto, ON, Canada, 2010, pp. 233–243. [https://www.cs.tufts.edu/~nr/cs257/archive/florian-loitsch/printf.pdf](https://www.cs.tufts.edu/~nr/cs257/archive/florian-loitsch/printf.pdf)
3. A. Alexandrescu, "Three Optimization Tips for C++," *Engineering at Meta*, Mar. 2013. [https://engineering.fb.com/2013/03/15/developer-tools/three-optimization-tips-for-c/](https://engineering.fb.com/2013/03/15/developer-tools/three-optimization-tips-for-c/)
4. U. Adams, "Ryū: Fast Float-to-String Conversion," in *Proceedings of the 39th ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI '18)*, Philadelphia, PA, USA, 2018, pp. 270–282. [https://github.com/ulfjack/ryu](https://github.com/ulfjack/ryu)
5. R. Giulietti, "The Schubfach Way to Render Doubles," Technical Report, 2018–2021. [https://fmt.dev/papers/Schubfach4.pdf](https://fmt.dev/papers/Schubfach4.pdf)
6. J. Jeon, "Dragonbox: A New Floating-Point Binary-to-Decimal Conversion Algorithm," Technical Report, 2020. [https://github.com/jk-jeon/dragonbox](https://github.com/jk-jeon/dragonbox)
7. J. Jeon, "Faster Integer Formatting — James Anhalt (`jeaiii`)'s Algorithm," Feb. 2022. [https://jk-jeon.github.io/posts/2022/02/jeaiii-algorithm/](https://jk-jeon.github.io/posts/2022/02/jeaiii-algorithm/)
8. C. Neri, "Tejú Jaguá: Fast Floating-Point to Decimal Conversion," 2024. [https://github.com/cassioneri/teju_jagua](https://github.com/cassioneri/teju_jagua)
9. C. McCollough, "Puff: Fastest Method to Print Integers and Floating-Point Numbers," AStarship, 2019. [https://github.com/AStarStarship/ASCIICrabs](https://github.com/AStarStarship/ASCIICrabs)

## License

Copyright Cale McCollough; all rights reserved.
