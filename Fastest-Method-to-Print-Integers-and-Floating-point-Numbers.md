# Fastest Method to Print Integers and Floating-point Numbers

## Overview

Puff prints an integer by choosing a code path from its magnitude, so every path
knows its digit count before it writes, and by copying digits out of a table.
There are two configurations: **Puff2**, the classic 100-entry table of
two-digit pairs (200 bytes), and **Puff4**, a 10,000-entry table of four-digit
quads (40 KB).

On one core of a Xeon Gold 6230 at about 3.7 GHz (Section 4.1), converting
uniformly random values:

| Printer | uint32 cycles/op | uint64 cycles/op |
|:---|---:|---:|
| **Puff4** | **13.26** | **30.97** |
| Puff2 | 16.51 | 38.84 |
| jeaiii | 22.29 | 40.59 |
| mod-1e4 (40 KB LUT) | 30.43 | 58.68 |
| mod-100 (pair loop) | 41.01 | 87.46 |

Puff4 is the fastest printer in five of the ten distributions in Table 4.2, and
in 46 of the 66 distribution rows in Tables 4.2–4.7 and 4.10; three more are
statistical ties credited to neither. jeaiii wins the two small-uniform buckets
and four digit-length rows; a plain four-digit-LUT printer wins eleven rows,
mostly short values. Every number is printed in Section 4; none is
extrapolated.

A warm batch is not a workload. The tables in Section 4 reuse 4,096 values, which
is the right way to measure a printer and an easy number to attack. Section 4.10
repeats the comparison over 8.4 million distinct `mixed 50/50` inputs, one pass
per trial, with
a working set larger than the 27.5 MB L3: Puff4 still wins, by 1.26x on 32-bit
and 1.22x on 64-bit. The margin narrows slightly because every printer pays the
same memory cost, not because the table stops paying.

The four-digit table also makes `.text` **smaller**: 497 bytes against 906 for
the 32-bit instantiation, and 1,197 against 2,015 for the 64-bit one — a 41–45%
reduction, 409 and 818 bytes (Section 4.11) — even as `.rodata` grows by 40 KB. Collapsing the tree removes more
instructions than the table adds data.

Two defects in the earlier drafts are fixed here, and both changed the ranking.

- **The bounds check came too late.** The printer wrote its last eight or
  sixteen digits *before* testing `nil_ptr >= stop`, so an undersized buffer was
  corrupted even though the call returned `nullptr`. The checked and unchecked
  paths are now separate functions, and the checked path makes one decision at
  the door (Section 3.1).
- **The pair was written one byte at a time.** The table was packed big-endian
  and `PrintCharPair` stored two `char`s, so GCC could not emit a single 16-bit
  move. Drafts 5 and 6 measured the paper's own listing losing to jeaiii on
  full-range data for that reason. It was a store-width bug, not an algorithmic
  result. Once the table is packed in native order and written with one
  `memcpy`, Puff4 leads the full-range row by 1.68x (32-bit) and 1.31x (64-bit).

A third change is new in this draft: a four-digit table variant, Puff4, built
from the same code with a `bool Use4DigitLut` template parameter. It costs a
40 KB table and buys 1.25x on both full-range rows over Puff2, because eight
digits then cost one multiply-shift instead of three.

For floating point this paper uses **Ryu** (Adams). Puff supplies the 16-bit
digit-pair table that Ryu's printer writes from. On this host the pair table is
worth 2.9% on `d2s`; on `f2s` the difference is inside the run-to-run noise, and Section 6.3 says so rather than quoting the older, larger claim.

Puff and Ryu split the work cleanly:

- **Puff** is the integer printer (ItoS). Its advantage is largest for small
  numbers, where a size-dispatched path writes one to four digits with no loop.
- **Ryu** is the floating-point printer (FtoS). It decides *which* digits to
  print; Puff decides how to write them.

---

## 1. State of the Art

### 1.1 Printing integers

The standard fast integer printer extracts two digits at a time with a
modulo-100 loop and a 200-byte table of ASCII pairs:

```cpp
while (value >= 100) {
    const uint16_t pair = kDigits00To99[value % 100];
    value /= 100;
    write_pair(cursor, pair);
}
if (value >= 10) write_pair(cursor, kDigits00To99[value]);
else             write_digit(cursor, value);
```

Two things are worth stating precisely, because both are commonly misreported.

First, **there is no division instruction**. Division by a constant is compiled
to a reciprocal multiply and a shift [6]. On x86-64 the loop body is one `imul`,
one `shr`, one back-multiply for the remainder, a table load, and a store. Every printer's fast path in this paper compiles to zero `div`
instructions; Section 7 shows the counts.

Second, what decides the runtime is the **depth of the serial multiply chain**,
not the instruction count. Each quotient depends on the previous one:

| Printer | Divisions per `d` digits | Serial depth |
|:---|---:|---:|
| modulo-10 | `d` | `d` |
| modulo-100 | `d/2` | `d/2` |
| four-digit LUT | `d/4` | `d/4` |
| Puff2's eight-digit block | 3 per 8 | 2 |
| Puff4's eight-digit block | 1 per 8 | 1 |

The last two rows are the point of Section 2. Grouping eight digits does not by
itself shorten the chain: with a two-digit table the block still performs three
constant divisions, and only the first two are independent. A four-digit table
is what makes an eight-digit block one division deep.

### 1.2 Printing floating-point numbers

The shortest-round-trip printer has gone through three generations. Dragon4
(Burger and Dybvig) is exact but slow. Grisu (Loitsch) made it fast by scaling
with cached powers of ten. **Ryu** (Adams) is the current fastest: it computes
the same shortest decimal using fixed-size integer arithmetic and a small cache
of powers of five, with no bignum fallback.

This paper uses Ryu, not Grisu. The Grisu code that remains in the ASCIICrabs
tree is legacy and is not on the active float path. The active path is Ryu:

```
Puff.hpp  TSPrint(FPC/FPD)
   -> Ryu.hpp  TRyuF2S / TRyuD2S      (capacity-checked wrapper)
      -> Ryu.hxx  RyuF2S_N / RyuD2S_N (port of ~/3P/ryu)
```

`Ryu.hxx` is a line-for-line port of the C in `~/3P/ryu/ryu/` (`d2s.c`,
`f2s.c`, the `*_intrinsics.h` and `*_table.h` files), with the C types mapped
onto the ASCII integer types. The upstream C is the reference implementation.

---

## 2. The Puff Integer Printer

### 2.1 Digit pairs

Puff stores `"00"` through `"99"` as 100 `uint16_t` words in native byte order,
so one store writes two characters. Each word holds the tens digit in the low
byte and the ones digit in the high byte on a little-endian target (and the
reverse on big-endian); a compile-time expression selects the order.

```cpp
inline char* PrintCharPair(char* cursor, u16 pair) noexcept {
    std::memcpy(cursor, &pair, sizeof(pair));
    return cursor + 2;
}
```

`memcpy` of a two-byte object is the portable way to say "one 16-bit store"; it
has no aliasing or alignment undefined behaviour, and GCC lowers it to a single
`movw`. The disassembly of the eight-digit core shows exactly four of them and
**no 16-bit arithmetic** (no `addw`, `subw`, `imulw`, or `movsw`), which is what
keeps the store from becoming a partial-register merge.

### 2.2 Choosing a path by bit range

Puff does not loop to find the length. It tests the magnitude with a few integer
shifts, each of which separates one decimal length from the next, and the
top-level dispatch splits at `10^8` so that small values never pay the
`/ 10^8` and large values never walk the small-number tree:

| Test | Range | Digits |
|:---|:---|---:|
| `value >= 10^8` | 100000000 and up | 9–20 |
| `value < 10` | 0 – 9 | 1 |
| `value < 100` | 10 – 99 | 2 |
| `value >> 10 == 0` | 100 – 1023 | 3 – 4 |
| `value >> 14 == 0` | 1024 – 16383 | 4 – 5 |
| `value >> 17 == 0` | 16384 – 131071 | 5 – 6 |
| `value >> 20 == 0` | 131072 – 1048575 | 6 – 7 |
| `value >= 10^7` | 10000000 – 99999999 | 8 |
| else | 1048576 – 9999999 | 7 |

Where a range spans two lengths, a single comparison splits it, and that is also
where the leading digit is known. Every number in `[1000, 1023]` starts with
`10`, so that path writes `"10"` and converts only the last two digits.

This table is `PrintUpTo8Digits` — the **Puff2** dispatcher. `PrintUpTo8Digits4`
does not use the shift tests at all: it compares against decimal thresholds
(`< 10`, `< 100`, `< 1000`, `< 10000`), and above `10^4` it splits on
`hi = value / 10000`, dispatching `hi` and `lo` separately (Section 2.4).

The `uint64_t` side is a separate branch, not a runtime width test. The earlier
code chose between 32- and 64-bit arithmetic with `value >= (~(u32)0)`, which
put a mispredicting branch at `2^32` in the middle of the hot path; `if constexpr
(sizeof(UI) == 4)` removes it at compile time.

### 2.3 Eight digits at a time

`Print8Decimals` turns a `uint32_t` of exactly eight digits into eight
characters with three multiply-shifts (by `10^4`, then by `100` twice) and four
table writes:

```cpp
inline char* Print8Decimals(char* cursor, u32 value, const u16* lut) noexcept {
    const u32 hi4 = value / 10000u;
    const u32 lo4 = value - 10000u * hi4;
    const u32 d87 = hi4 / 100u;
    const u32 d65 = hi4 - 100u * d87;
    const u32 d43 = lo4 / 100u;
    const u32 d21 = lo4 - 100u * d43;
    PrintCharPair(cursor,     lut[d87]);
    PrintCharPair(cursor + 2, lut[d65]);
    PrintCharPair(cursor + 4, lut[d43]);
    PrintCharPair(cursor + 6, lut[d21]);
    return cursor + 8;
}
```

The chain is two deep: `hi4` and `lo4` come from one division, and the two
`/ 100` splits are independent of each other.

### 2.4 A four-digit table

Ten thousand four-byte quads turn the same eight digits into one division and
two stores:

```cpp
inline char* Print8Decimals4(char* cursor, u32 value, const u32* lut4) noexcept {
    const u32 hi = value / 10000u;
    const u32 lo = value - 10000u * hi;
    PrintChar4(cursor, lut4[hi]);
    return PrintChar4(cursor + 4, lut4[lo]);
}
```

`kDigits0000To9999` is generated at compile time by a `constexpr` loop into a
`std::array<u32, 10000>`, so the source carries no 10,000-line literal. It is
40,000 bytes of data, larger than the 32 KB L1d of the test machine, which is
the trade-off Section 4.8 measures. Its *text* is smaller than Puff2's: 497
bytes against 906 for the 32-bit printer, because one division and two table
reads replace a three-level branch tree (Section 4.11). Puff4 is the same
printer with `Use4DigitLut = true`. Its dispatcher routes through the quad table
from **four digits up** (`value >= 1000`); one-, two- and three-digit values,
and the upper three digits of a five-to-seven-digit value, still use the 200-byte
pair table, because a three-digit block is one pair plus one byte and a quad
store would write a digit that does not exist.

### 2.5 The 5.63 versus 8.26 cycle gap was the store

Draft 6 reported two numbers for the same eight-digit core — 5.63 cycles for the
listing printed in the paper and 8.26 for the shipped code — and treated the gap
as unexplained. It was the store. The paper's listing packed pairs big-endian
(`tens << 8 | ones`) and wrote them as two `char` stores; the shipped code
packed natively and wrote one 16-bit word. On x86-64 the first form needs a byte
swap or two byte stores, and the second is one `movw`.

The absolute numbers from draft 6 cannot be reconciled because the harness
changed: they came from an inline loop over a repeated value, whereas Section 4
measures an outlined call in a dependent chain. The *ratio* is what matters, and
it is gone. Both cores now compile to the same store form (four 16-bit moves,
zero 16-bit arithmetic), and the remaining difference between the two-digit and
four-digit cores is purely the reciprocal chain: 10.02 cycles versus 5.29
(Table 4.9).

The related trap, still worth stating: 16-bit intermediates in a 32-bit hot
block are not a register saving. A `uint16_t` division makes GCC emit a 16-bit
reciprocal sequence and then read the result through a 32-bit register, which is
a partial-register merge on every step. The rule is to keep every intermediate
at least as wide as the machine word unless a narrower instruction is the whole
point.

---

## 3. The Integer Algorithm

The listing below is `Puff/Puff.hpp`, the complete integer printer compiled for
every measurement in this paper. It is C++23, `-Wall -Wextra -Wconversion`
clean, and it is byte-for-byte the file the benchmarks include. It carries no
dependency beyond the standard library, so it can be dropped into a project and
tested on its own.

```cpp
// Puff ItoS: Puff2 (two-digit LUT) and Puff4 (four-digit LUT), C++23.
// -Wall -Wextra -Wconversion clean; checked and unchecked APIs.
#pragma once
#include <array>
#include <bit>
#include <cstddef>
#include <cstdint>
#include <cstring>
#include <limits>
#include <type_traits>

namespace puff {

using u8  = std::uint8_t;
using u16 = std::uint16_t;
using u32 = std::uint32_t;
using u64 = std::uint64_t;

inline constexpr bool kIsLittleEndian =
    (std::endian::native == std::endian::little);

// ---- two-digit table "00".."99", native byte order ------------------------
inline constexpr u16 kDigits00To99[100] = {
#define P2(t, o) (kIsLittleEndian ? u16((u32((o) + '0') << 8) | u32((t) + '0')) : u16((u32((t) + '0') << 8) | u32((o) + '0')))
  P2(0,0),P2(0,1),P2(0,2),P2(0,3),P2(0,4),P2(0,5),P2(0,6),P2(0,7),P2(0,8),P2(0,9),
  P2(1,0),P2(1,1),P2(1,2),P2(1,3),P2(1,4),P2(1,5),P2(1,6),P2(1,7),P2(1,8),P2(1,9),
  P2(2,0),P2(2,1),P2(2,2),P2(2,3),P2(2,4),P2(2,5),P2(2,6),P2(2,7),P2(2,8),P2(2,9),
  P2(3,0),P2(3,1),P2(3,2),P2(3,3),P2(3,4),P2(3,5),P2(3,6),P2(3,7),P2(3,8),P2(3,9),
  P2(4,0),P2(4,1),P2(4,2),P2(4,3),P2(4,4),P2(4,5),P2(4,6),P2(4,7),P2(4,8),P2(4,9),
  P2(5,0),P2(5,1),P2(5,2),P2(5,3),P2(5,4),P2(5,5),P2(5,6),P2(5,7),P2(5,8),P2(5,9),
  P2(6,0),P2(6,1),P2(6,2),P2(6,3),P2(6,4),P2(6,5),P2(6,6),P2(6,7),P2(6,8),P2(6,9),
  P2(7,0),P2(7,1),P2(7,2),P2(7,3),P2(7,4),P2(7,5),P2(7,6),P2(7,7),P2(7,8),P2(7,9),
  P2(8,0),P2(8,1),P2(8,2),P2(8,3),P2(8,4),P2(8,5),P2(8,6),P2(8,7),P2(8,8),P2(8,9),
  P2(9,0),P2(9,1),P2(9,2),P2(9,3),P2(9,4),P2(9,5),P2(9,6),P2(9,7),P2(9,8),P2(9,9),
#undef P2
};

// ---- four-digit table "0000".."9999", native byte order -------------------
constexpr u32 P4(u32 v) {
    const u32 a = u32('0' + (v / 1000u) % 10u);
    const u32 b = u32('0' + (v / 100u) % 10u);
    const u32 c = u32('0' + (v / 10u) % 10u);
    const u32 d = u32('0' + v % 10u);
    return kIsLittleEndian ? (a | (b << 8) | (c << 16) | (d << 24))
                           : (d | (c << 8) | (b << 16) | (a << 24));
}
constexpr std::array<u32, 10000> MakeQuadTable() {
    std::array<u32, 10000> t{};
    for (u32 i = 0; i < 10000u; ++i) t[i] = P4(i);
    return t;
}
inline constexpr auto kDigits0000To9999 = MakeQuadTable();

inline char* PrintNil(char* cursor) noexcept {
    *cursor = '\0';
    return cursor;
}
inline char* PrintCharPair(char* cursor, u16 pair) noexcept {
    std::memcpy(cursor, &pair, sizeof(pair));
    return cursor + 2;
}
inline char* PrintChar4(char* cursor, u32 quad) noexcept {
    std::memcpy(cursor, &quad, sizeof(quad));
    return cursor + 4;
}

// ---- Puff2 digit writers --------------------------------------------------
// Exactly eight zero-padded digits, value in [0, 99999999].
inline char* Print8Decimals(char* cursor, u32 value, const u16* lut) noexcept {
    const u32 hi4 = value / 10000u;
    const u32 lo4 = value - 10000u * hi4;
    const u32 d87 = hi4 / 100u;
    const u32 d65 = hi4 - 100u * d87;
    const u32 d43 = lo4 / 100u;
    const u32 d21 = lo4 - 100u * d43;
    PrintCharPair(cursor,     lut[d87]);
    PrintCharPair(cursor + 2, lut[d65]);
    PrintCharPair(cursor + 4, lut[d43]);
    PrintCharPair(cursor + 6, lut[d21]);
    return cursor + 8;
}

// 1..8 digits, value in [0, 99999999], no NUL; returns past-the-last digit.
inline char* PrintUpTo8Digits(char* cursor, u32 value, const u16* lut) noexcept {
    if (value < 10u) {
        *cursor = char('0' + value);
        return cursor + 1;
    }
    if (value < 100u) {
        return PrintCharPair(cursor, lut[value]);
    }
    if ((value >> 10) == 0u) {                 // 100..1023
        if (value >= 1000u) {                  // 1000..1023
            PrintCharPair(cursor, lut[10]);
            return PrintCharPair(cursor + 2, lut[value - 1000u]);
        }
        const u32 d3 = value / 100u;           // 100..999
        *cursor = char('0' + d3);
        return PrintCharPair(cursor + 1, lut[value - d3 * 100u]);
    }
    if ((value >> 14) == 0u) {                 // 1024..16383
        if (value >= 10000u) {                 // 10000..16383
            *cursor++ = '1';
            value -= 10000u;
        }
        const u32 d43 = value / 100u;
        const u32 d21 = value - d43 * 100u;
        PrintCharPair(cursor, lut[d43]);
        return PrintCharPair(cursor + 2, lut[d21]);
    }
    if ((value >> 17) == 0u) {                 // 16384..131071
        if (value >= 100000u) {                // 100000..131071
            goto Print6;
        }
        const u32 d5 = value / 10000u;         // 16384..99999
        const u32 rem = value - d5 * 10000u;
        const u32 d43 = rem / 100u;
        const u32 d21 = rem - d43 * 100u;
        *cursor = char('0' + d5);
        PrintCharPair(cursor + 1, lut[d43]);
        return PrintCharPair(cursor + 3, lut[d21]);
    }
    if ((value >> 20) == 0u) {                 // 131072..1048575
        if (value >= 1000000u) {               // 1000000..1048575
            *cursor++ = '1';
            value -= 1000000u;
        }
    Print6:                                    // [0, 999999]
        const u32 d65 = value / 10000u;        // in [0, 99]
        const u32 rem = value - 10000u * d65;
        const u32 d43 = rem / 100u;
        const u32 d21 = rem - 100u * d43;
        PrintCharPair(cursor,     lut[d65]);
        PrintCharPair(cursor + 2, lut[d43]);
        return PrintCharPair(cursor + 4, lut[d21]);
    }
    if (value >= 10000000u) {                  // 8 digits
        return Print8Decimals(cursor, value, lut);
    }
    // 1048576..9999999 (7 digits)
    const u32 hi3 = value / 10000u;
    const u32 lo4 = value - 10000u * hi3;
    const u32 d7  = hi3 / 100u;
    const u32 d65 = hi3 - 100u * d7;
    const u32 d43 = lo4 / 100u;
    const u32 d21 = lo4 - 100u * d43;
    *cursor = char('0' + d7);
    PrintCharPair(cursor + 1, lut[d65]);
    PrintCharPair(cursor + 3, lut[d43]);
    return PrintCharPair(cursor + 5, lut[d21]);
}

// ---- Puff4 digit writers --------------------------------------------------
// Exactly eight zero-padded digits: one /10000 and two 4-byte stores.
inline char* Print8Decimals4(char* cursor, u32 value, const u32* lut4) noexcept {
    const u32 hi = value / 10000u;
    const u32 lo = value - 10000u * hi;
    PrintChar4(cursor, lut4[hi]);
    return PrintChar4(cursor + 4, lut4[lo]);
}

// 1..8 digits using the 4-digit table for every 4-digit block.
inline char* PrintUpTo8Digits4(char* cursor, u32 value, const u32* lut4) noexcept {
    if (value < 10u) {
        *cursor = char('0' + value);
        return cursor + 1;
    }
    if (value < 100u) {
        return PrintCharPair(cursor, kDigits00To99[value]);
    }
    if (value < 1000u) {
        const u32 d3 = value / 100u;
        *cursor = char('0' + d3);
        return PrintCharPair(cursor + 1, kDigits00To99[value - d3 * 100u]);
    }
    if (value < 10000u) {
        return PrintChar4(cursor, lut4[value]);
    }
    const u32 hi = value / 10000u;
    const u32 lo = value - 10000u * hi;
    char* p;
    if (hi < 10u) {
        *cursor = char('0' + hi);
        p = cursor + 1;
    } else if (hi < 100u) {
        p = PrintCharPair(cursor, kDigits00To99[hi]);
    } else if (hi < 1000u) {
        const u32 d3 = hi / 100u;
        *cursor = char('0' + d3);
        p = PrintCharPair(cursor + 1, kDigits00To99[hi - d3 * 100u]);
    } else {
        p = PrintChar4(cursor, lut4[hi]);
    }
    return PrintChar4(p, lut4[lo]);
}

// ---- unchecked fast path --------------------------------------------------
// Caller guarantees (digits10 + 2) writable bytes. Writes NUL, returns it.
template <typename UI, bool Use4 = false>
char* TPrintUnsignedUnchecked(char* cursor, UI value) noexcept {
    static_assert(std::is_unsigned_v<UI>, "UI must be an unsigned integer type");
    static_assert(sizeof(UI) <= 8, "UI must be 64 bits or narrower");
    const u16* lut = kDigits00To99;
    const u32* lut4 = kDigits0000To9999.data();

    if constexpr (sizeof(UI) >= 4) {
        constexpr UI k1e8 = UI(100000000ULL);
        if (value >= k1e8) {
            if constexpr (sizeof(UI) == 4) {   // uint32_t: 9..10 digits
                const u32 v   = u32(value);
                const u32 msd = v / 100000000u;  // [1, 42]
                const u32 lsd = v - 100000000u * msd;
                if (msd >= 10u) {              // 10 digits
                    PrintCharPair(cursor, lut[msd]);
                    if constexpr (Use4) return PrintNil(Print8Decimals4(cursor + 2, lsd, lut4));
                    else                return PrintNil(Print8Decimals(cursor + 2, lsd, lut));
                }
                *cursor = char('0' + msd);     // 9 digits
                if constexpr (Use4) return PrintNil(Print8Decimals4(cursor + 1, lsd, lut4));
                else                return PrintNil(Print8Decimals(cursor + 1, lsd, lut));
            } else {                           // uint64_t: 9..20 digits
                const u64 msd = u64(value) / 100000000ULL;
                const u32 lsd = u32(u64(value) - 100000000ULL * msd);
                if (msd >= 100000000ULL) {     // 17..20 digits; hi in [1, 1844]
                    const u32 hi  = u32(msd / 100000000ULL);
                    const u32 mid = u32(msd - 100000000ULL * hi);
                    char* p;
                    if constexpr (Use4) {
                        p = PrintUpTo8Digits4(cursor, hi, lut4);
                        p = Print8Decimals4(p, mid, lut4);
                        return PrintNil(Print8Decimals4(p, lsd, lut4));
                    } else {
                        if (hi >= 1000u) {     // 20 digits
                            const u32 d43 = hi / 100u;
                            p = PrintCharPair(cursor, lut[d43]);
                            p = PrintCharPair(p, lut[hi - 100u * d43]);
                        } else if (hi >= 100u) { // 19 digits
                            const u32 d3 = hi / 100u;
                            *cursor = char('0' + d3);
                            p = PrintCharPair(cursor + 1, lut[hi - 100u * d3]);
                        } else if (hi >= 10u) {  // 18 digits
                            p = PrintCharPair(cursor, lut[hi]);
                        } else {                 // 17 digits
                            *cursor = char('0' + hi);
                            p = cursor + 1;
                        }
                        p = Print8Decimals(p, mid, lut);
                        return PrintNil(Print8Decimals(p, lsd, lut));
                    }
                }
                // 9..16 digits; msd in [1, 99999999]
                char* p;
                if constexpr (Use4) p = PrintUpTo8Digits4(cursor, u32(msd), lut4);
                else                p = PrintUpTo8Digits(cursor, u32(msd), lut);
                if constexpr (Use4) return PrintNil(Print8Decimals4(p, lsd, lut4));
                else                return PrintNil(Print8Decimals(p, lsd, lut));
            }
        }
    }

    if constexpr (Use4) return PrintNil(PrintUpTo8Digits4(cursor, u32(value), lut4));
    else                return PrintNil(PrintUpTo8Digits(cursor, u32(value), lut));
}

// ---- checked API ----------------------------------------------------------
// Cold fallback for undersized buffers. Deliberately out of line: keeping the
// stack array out of TPrintUnsigned stops -fstack-protector-strong from
// emitting a canary and frame setup on the fast path.
template <typename UI, bool Use4>
[[gnu::noinline, gnu::cold]] char* TPrintUnsignedTightFallback(char* cursor, char* stop,
                                                              UI value) noexcept {
    constexpr std::ptrdiff_t kMaxBytes = std::numeric_limits<UI>::digits10 + 2;
    char tmp[kMaxBytes];
    char* end = TPrintUnsignedUnchecked<UI, Use4>(tmp, value);
    const std::ptrdiff_t len = end - tmp;
    if (len >= stop - cursor) return nullptr;   // buffer stays untouched
    std::memcpy(cursor, tmp, static_cast<std::size_t>(len + 1));
    return cursor + len;
}

template <typename UI, bool Use4 = false>
char* TPrintUnsigned(char* cursor, char* stop, UI value) noexcept {
    static_assert(std::is_unsigned_v<UI>, "UI must be an unsigned integer type");
    static_assert(sizeof(UI) <= 8, "UI must be 64 bits or narrower");
    if (!cursor || !stop || cursor >= stop) [[unlikely]] return nullptr;

    constexpr std::ptrdiff_t kMaxBytes = std::numeric_limits<UI>::digits10 + 2;
    if (stop - cursor >= kMaxBytes) [[likely]] {
        return TPrintUnsignedUnchecked<UI, Use4>(cursor, value);
    }
    return TPrintUnsignedTightFallback<UI, Use4>(cursor, stop, value);
}

} // namespace puff
```

### 3.1 The bounds contract

There are two entry points, and the difference is a single decision:

- `TPrintUnsignedUnchecked<UI, Use4>(cursor, value)` requires
  `std::numeric_limits<UI>::digits10 + 2` writable bytes (11 for `uint32_t`, 21
  for `uint64_t`). It writes the digits and the terminating NUL, and returns a
  pointer to the NUL.
- `TPrintUnsigned<UI, Use4>(cursor, stop, value)` accepts any capacity. It
  rejects null and inverted pointers, takes the unchecked path when
  `stop - cursor >= kMaxBytes` (the common case, marked `[[likely]]`), and
  otherwise formats into a `char tmp[kMaxBytes]` and copies only if
  `len + 1` fits. If it does not fit, it returns `nullptr` and **the caller's
  buffer is untouched**.

The old design checked `nil_ptr >= stop` at every exit, after the digit helpers
had already written 8 or 16 bytes, and three exact-length paths had no check at
all. Moving the check to the door removes both the corruption and the
per-path branches; Section 7 fuzzes capacities 0 through 24 under ASan and
confirms that a too-small buffer is never modified.

### 3.2 Using it

```cpp
char buffer[32];
char* end = puff::TPrintUnsigned<uint32_t>(buffer, buffer + sizeof buffer, 123456789u);
// buffer == "123456789"; end points at the terminating NUL.

char small[4];
char* bad = puff::TPrintUnsigned<uint32_t>(small, small + sizeof small, 123456789u);
// bad == nullptr; small is still whatever it was.
```

Pass `uint32_t` for 32-bit values and `uint64_t` for 64-bit values; the width is
a compile-time parameter, not a runtime branch.

---

## 4. Measurements

### 4.1 How the numbers were produced

Every integer number in this section comes from **one binary, one invocation**, on
one core of the Xeon Gold 6230. The command is:

```
g++ -std=c++23 -O3 -DNDEBUG -DNOINLINE -fstack-protector-strong \
    -falign-functions=32 -falign-loops=32 bench/bench_all.cpp
taskset -c 11 ./bench_all all 128 25
```

`-DNOINLINE` keeps each printer an out-of-line call, because what this paper
measures is a library function, not code the caller inlined. The harness is one
translation unit, so every method in a table was compiled by the same compiler
with the same flags and measured in the same process; there is no second
implementation of any competitor, which is what produced the contradictions in
draft 7 (Section 4.8).

Each row is **25 trials of 128 passes over 4,096 values** — 524,288 conversions
per trial. The tables print the median cycles per conversion. The full CSV also
carries the IQR, branch misses, L1d misses, and `ns/op` for every cell: 314
cells over 70 cases. Across them the largest IQR is 0.74 cycles and the median
0.03, so a difference below about 0.15 cycles is not treated as a result and is
left unbolded; a row where the two best printers fall inside that window is
printed as a tie and credited to neither. The tables below reproduce all 314
cells, and Tables 4.8a and 4.8b add the 108 pressure cells.

`cycles / ns` on the rows gives 3.63–3.78 GHz. The core runs at about **3.7
GHz**, not the 2.10 GHz nameplate, so cycles are reported throughout and `ns`
is only a sanity check.

Before any case is timed, the harness concatenates every method's output for
that case and compares its FNV-1a hash with Puff2's. A mismatch prints a line;
none did. The hashes and the bounds/differential suites are in Section 7.

### 4.2 Tier A: unchecked, dependent

**Table 4.2 — cycles per conversion, unchecked API, dependent chain.**

| Distribution | puff2 | puff4 | jeaiii | mod100 | mod1e4 |
|:---|---:|---:|---:|---:|---:|
| u32 full-range | 16.51 | **13.26** | 22.29 | 41.01 | 30.43 |
| u32 by digit length | 29.64 | **25.95** | 36.78 | 36.40 | 28.25 |
| u32 small uniform (<10^6) | 24.70 | 15.76 | **12.95** | 23.65 | 15.99 |
| u32 small log-uniform (1-6 digits) | 29.91 | 22.93 | 25.54 | 23.92 | **21.64** |
| u32 mixed 50/50 | 28.11 | **21.56** | 26.67 | 38.53 | 30.41 |
| u64 full-range | 38.84 | **30.97** | 40.59 | 87.46 | 58.68 |
| u64 by digit length | 48.07 | 43.70 | 52.89 | 57.92 | **41.33** |
| u64 small uniform (<10^6) | 26.43 | 17.14 | 16.03 | 23.68 | 15.97 |
| u64 small log-uniform (1-6 digits) | 32.84 | 24.12 | 27.61 | 23.88 | **21.52** |
| u64 mixed 50/50 | 41.11 | **33.54** | 35.52 | 65.80 | 46.02 |

Puff4 wins five of the ten rows. mod-1e4 takes three (`u32` small log-uniform
21.64, `u64` by digit length 41.33, `u64` small log-uniform 21.52) and jeaiii
takes `u32` small uniform (12.95 against 15.76). The `u64` small-uniform row is a
**tie**: jeaiii 16.03, mod-1e4 15.97, four tenths of one percent apart.

Against the best other printer in each row, Puff4's margin is 1.25x on both
full-range rows, 1.30x and 1.23x on the mixed rows, and 1.68x and 1.31x against
jeaiii's full-range rows. The two-digit printer never wins a row and is 1.10x to
1.57x behind Puff4. The modulo-100 loop is last in nine of ten rows and is 3.09x
and 2.82x behind Puff4 on the full-range rows.

### 4.3 Tier A: independent

**Table 4.3 — cycles per conversion, fixed-slot writes, no data dependency.**

| Distribution | puff2 | puff4 | jeaiii | mod100 | mod1e4 |
|:---|---:|---:|---:|---:|---:|
| u32 full-range | 17.46 | **14.27** | 22.33 | 42.15 | 34.23 |
| u32 by digit length | 31.12 | **28.36** | 36.99 | 37.60 | 30.42 |
| u32 mixed 50/50 | 29.32 | **23.36** | 27.09 | 40.44 | 32.37 |
| u64 full-range | 40.20 | **31.55** | 41.09 | 89.02 | 59.62 |
| u64 by digit length | 50.11 | 46.04 | 53.70 | 60.12 | **43.76** |
| u64 mixed 50/50 | 43.20 | **35.80** | 36.35 | 67.15 | 48.15 |

Removing the dependency does not make the printers faster here, because the
fixed-slot form writes 24-byte strides across 96 KB instead of a packed stream
that stays in a few kilobytes: Puff4's `u32` full-range row goes from 13.26 to
14.27 cycles and its `u64` row from 30.97 to 31.55. The ranking is unchanged —
Puff4 wins five of six, mod-1e4 takes `u64` by digit length at 43.76 against
46.04 — which is the point of the table. The table advantage is not a latency
artifact that disappears when the chain is broken.

### 4.4 Tier B: bounds-checked

**Table 4.4 — cycles per conversion, checked API, dependent chain.**

| Distribution | puff2 | puff4 | jeaiii | to_chars |
|:---|---:|---:|---:|---:|
| u32 full-range | 21.96 | **18.06** | 23.16 | 64.10 |
| u32 by digit length | 32.98 | **29.62** | 37.88 | 53.84 |
| u32 small uniform (<10^6) | 25.96 | 18.09 | **14.19** | 46.34 |
| u32 small log-uniform (1-6 digits) | 33.60 | **26.41** | 27.74 | 41.98 |
| u32 mixed 50/50 | 30.67 | **27.34** | 28.66 | 64.24 |
| u64 full-range | 41.00 | **33.58** | 41.68 | 111.87 |
| u64 by digit length | 52.69 | **45.08** | 55.69 | 80.99 |
| u64 small uniform (<10^6) | 27.91 | 21.08 | **16.61** | 46.34 |
| u64 small log-uniform (1-6 digits) | 37.27 | **27.43** | 31.22 | 42.08 |
| u64 mixed 50/50 | 42.85 | **35.30** | 38.47 | 90.06 |

Puff4 wins eight of ten rows; jeaiii takes both small-uniform rows (14.19 and
16.61), where its short-value path is genuinely cheaper than any table.

The checked wrapper costs more than one compare should. Measured against Table
4.2: `u32` full-range +4.81 cycles, `u32` mixed +5.78, `u64` full-range +2.61,
`u64` mixed +1.76. On Puff2 the same wrapper costs +5.46, +2.56, +2.16 and
+1.75. The cost is code generation, not the bounds test: the checked Puff4
instantiation is 533 bytes of text against the unchecked 497 (Section 4.11), and
carrying `stop` as a second live pointer changes how the eight-digit block is
scheduled. The unchecked entry is the one to use in a hot loop; the checked one
exists for generic code that cannot prove its buffer size.

`std::to_chars` is 3.55x and 3.33x behind Puff4 on the full-range rows.

### 4.5 `uint32` per digit length

**Table 4.5 — `uint32`, one digit length per batch, cycles/op.**

| Digits | puff2 | puff4 | jeaiii | mod1e4 |
|:---|---:|---:|---:|---:|
| 1 | 13.03 | 8.01 | 6.02 | **5.01** |
| 2 | 13.01 | 8.01 | 7.01 | 7.01 |
| 3 | 15.03 | **8.02** | 13.03 | 13.02 |
| 4 | 17.09 | 11.01 | 11.26 | **8.01** |
| 5 | 20.05 | 13.02 | **11.03** | 13.03 |
| 6 | 22.55 | 14.02 | **12.02** | 14.01 |
| 7 | 19.33 | **16.02** | 17.03 | 20.04 |
| 8 | 21.05 | **15.01** | 17.48 | 16.02 |
| 9 | 13.61 | **10.09** | 18.18 | 25.04 |
| 10 | 14.07 | **10.43** | 18.14 | 26.04 |

Puff4 wins five of the ten lengths (3, 7, 8, 9, 10), jeaiii two (5, 6) and
mod-1e4 two (1, 4); the two-digit row is a **tie** between jeaiii and mod-1e4 at
7.01. The nine- and ten-digit rows are Puff4's strongest: 10.09 and
10.43 against jeaiii's 18.18 and 18.14, because `PrintUpTo8Digits4` dispatches on
`msd` and then makes two four-byte stores.

The one-digit row is a **code-placement artifact, not a table effect**. Outlined,
Puff2 measures 13.03 cycles and Puff4 8.01, because GCC places the `value < 10`
block out of line in the Puff2 instantiation and a batch of nothing but one-digit
values pays the taken jump on every call. No conclusion about the tables should
be drawn from that row.

### 4.6 `uint64` per digit length

**Table 4.6 — `uint64`, one digit length per batch, cycles/op.**

| Digits | puff2 | puff4 | jeaiii | mod1e4 |
|:---|---:|---:|---:|---:|
| 1 | 13.01 | 8.02 | 6.69 | **5.01** |
| 2 | 12.01 | 9.01 | 8.01 | **7.01** |
| 3 | 15.01 | **9.04** | 13.01 | 13.02 |
| 4 | 17.08 | 10.01 | 12.01 | **8.01** |
| 5 | 19.60 | **12.02** | 14.02 | 13.03 |
| 6 | 24.79 | 16.01 | 14.26 | **14.02** |
| 7 | 21.18 | 18.03 | 18.02 | 20.03 |
| 8 | 22.42 | 17.02 | 17.60 | **16.02** |
| 9 | 21.18 | **14.02** | 17.07 | 25.04 |
| 10 | 22.13 | **13.53** | 27.09 | 26.03 |
| 11 | 24.17 | **15.20** | 26.07 | 32.04 |
| 12 | 25.21 | **16.02** | 25.09 | 26.03 |
| 13 | 29.97 | **17.88** | 26.17 | 32.05 |
| 14 | 30.96 | **21.04** | 26.13 | 33.04 |
| 15 | 32.38 | **20.07** | 30.15 | 39.05 |
| 16 | 32.30 | **21.05** | 28.70 | 33.07 |
| 17 | 30.32 | **17.17** | 30.32 | 40.05 |
| 18 | 30.21 | **19.07** | 37.28 | 45.06 |
| 19 | 31.38 | **23.03** | 32.52 | 50.06 |
| 20 | 30.31 | **19.03** | 33.07 | 43.05 |

Puff4 wins fourteen of the twenty lengths — every length from 9 to 20, plus 3
and 5. mod-1e4 wins 1, 2, 4, 6 and 8; seven digits is a tie (18.03 against
18.02). The 9–20 digit rows are the ones that matter for 64-bit work, and there
Puff4 is 1.2x to 2.0x ahead of jeaiii (13.53 against 27.09 at ten digits, 19.07
against 37.28 at eighteen). In the four-to-eight-digit range jeaiii and mod-1e4
are competitive, because those values need one scaling multiply and almost no
dispatch; Puff4's 17.02 at eight digits is one cycle behind mod-1e4's 16.02.

### 4.7 Bit width

**Table 4.7 — `uint64`, values grouped by bit width, cycles/op.**

| Bits | puff2 | puff4 | jeaiii | mod1e4 |
|:---|---:|---:|---:|---:|
| 1–8 | 15.00 | **9.24** | 13.02 | 14.03 |
| 9–16 | 18.20 | **12.02** | 14.02 | 14.01 |
| 17–24 | 26.15 | 22.61 | **20.40** | 22.48 |
| 25–32 | 22.18 | **15.24** | 18.03 | 27.06 |
| 33–40 | 30.16 | **22.45** | 28.60 | 31.60 |
| 41–48 | 33.14 | **22.07** | 30.24 | 40.04 |
| 49–56 | 30.69 | **17.95** | 30.48 | 41.24 |
| 57–64 | 32.64 | **21.96** | 35.56 | 46.89 |

Puff4 wins seven of the eight bands. jeaiii takes 17–24 bits (20.40 against
22.61), the one band where fixed-point scaling beats both tables. In the 49–56
bit band Puff4 is 1.70x ahead of the next printer (17.95 against 30.48).

### 4.8 L1d pressure

The four-digit table is 40 KB, larger than the 32 KB L1d. To find out whether
that matters, the batch is interspersed with touches to a 64 KB scratch buffer:
every 64 conversions the harness touches *k* bytes of it, one byte per cache
line. Both tiers use the same `sweep_bytes` routine, so the checked rows are
pressured exactly like the unchecked ones.

Two things were wrong with draft 7's version of this table. The sweep ran inside
the timed region while the text claimed only conversions were timed, and the
sweep was wired into neither tier B nor the numbers reported. Both are fixed:
the harness runs a **sweep-only baseline with the same loop shape in the same
binary**, and the tables below print net cycles (measured minus baseline) as well
as the raw value, which is in `bench/press.csv`.

The one-line row, not the zero-line row, is the reference for the loop shape:
restructuring the loop to interleave the sweep costs about 2 cycles per value
even when the sweep is a single line per 64 conversions. From there to 256 lines per 64 conversions Puff4's net cost
rises 23.37 → 23.70 on `u32` (+1.4%) and 36.40 → 36.96 on `u64` (+1.5%), while
its L1d misses double.

**Table 4.8a — `uint32` mixed, net cycles/op versus eviction pressure.**

| Lines / 64 conversions | puff2 | puff4 | jeaiii | mod-1e4 | L1d puff2 | L1d puff4 | Δ L1d |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 27.65 | 21.35 | 26.03 | 30.63 | 0.25 | 0.82 | +0.58 |
| 1 | 29.34 | 23.37 | 27.57 | 31.44 | 0.25 | 0.83 | +0.58 |
| 4 | 29.31 | 23.46 | 27.55 | 31.66 | 0.25 | 0.84 | +0.59 |
| 16 | 29.28 | 23.48 | 27.80 | 31.79 | 0.25 | 0.86 | +0.62 |
| 64 | 29.76 | 23.78 | 27.97 | 32.17 | 0.24 | 0.94 | +0.70 |
| 256 | 29.57 | 23.70 | 27.84 | 32.17 | 0.25 | 1.40 | +1.15 |

**Table 4.8b — `uint64` mixed, net cycles/op versus eviction pressure.**

| Lines / 64 conversions | puff2 | puff4 | jeaiii | mod-1e4 | L1d puff2 | L1d puff4 | Δ L1d |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 40.89 | 32.89 | 34.64 | 48.89 | 0.32 | 1.21 | +0.88 |
| 1 | 42.94 | 36.40 | 37.43 | 47.81 | 0.32 | 1.24 | +0.92 |
| 4 | 42.82 | 36.50 | 37.67 | 47.97 | 0.32 | 1.26 | +0.93 |
| 16 | 42.88 | 36.32 | 37.56 | 47.82 | 0.32 | 1.30 | +0.98 |
| 64 | 43.13 | 36.49 | 38.37 | 48.19 | 0.31 | 1.48 | +1.17 |
| 256 | 43.04 | 36.96 | 37.87 | 48.56 | 0.32 | 2.53 | +2.21 |

The Δ column is the honest version of draft 7's "flat +0.57 misses". At rest the
40 KB table costs +0.58 L1d misses per conversion on `u32` and +0.88 on `u64`;
at the heaviest pressure the gap grows to +1.15 and +2.21. It was never flat.

The `k = 0` row is the reconciliation the audit asked for: 21.35 cycles for
Puff4 on `u32` against Table 4.2's 21.56 (1% apart, inside the run-to-run
spread), and 32.89 against 33.54 on `u64`. The pressure harness and the
distribution harness call the same `mod-1e4`, in the same binary, at the same
flags, which is what draft 7 violated when it printed 31.35 in one table and
48.10 in another.

Tier B is wired to the same sweep, so the checked rows are pressured exactly
like the unchecked ones. Puff4's checked `u32` mixed row goes 27.32 → 28.29
cycles net with L1d misses rising 0.82 → 1.40, and the `u64` row 35.37 → 37.23
with misses 1.23 → 2.53 — the same miss counts as Tier A, because misses belong
to the table and not to the bounds check. Puff2 goes 30.45 → 32.11 and
42.77 → 44.97. The wrapper costs 4.6 cycles on the `u32` row at full pressure
and 0.3 on the `u64` row — the sweep swamps it — the ranking does not change,
and the rows are no longer identical to their unpressured twins.

Puff2's miss rate does not move at all — 0.25 and 0.32 at every level, because a
200-byte table cannot be evicted — yet Puff2 slows down just as much, because
what a conversion pays under pressure is the scratch traffic, not the table. Puff4
finishes every row ahead: 1.25x on `u32` and 1.16x on `u64` at the heaviest
pressure, against 1.29x and 1.24x at rest. **Puff2 never overtakes Puff4 under
cache pressure**, which is what draft 6 claimed and draft 7 correctly retracted.

### 4.9 The isolated eight-digit core

**Table 4.9 — exactly eight digits, no dispatch, dependent chain.**

| Eight-digit core | cycles/op | `imul` | `shr` | instructions |
|:---|---:|---:|---:|---:|
| Puff2 (`Print8Decimals`) | 10.02 | 6 | 4 | 33 |
| **Puff4 (`Print8Decimals4`)** | **5.29** | 2 | 1 | 14 |
| mod-100 (four `/100`) | 11.56 | 8 | 4 | 54 |
| mod-1e4 (`/10000`, byte table) | 7.03 | 2 | 1 | 16 |

The cycle counts are dependency chains, and the disassembly says why. Puff2
compiles to six `imul` and four `shr` in two levels: one division by `10^4`, then
two independent divisions by `100`. Puff4 compiles to two `imul` and one `shr` in
one level. mod-100 is four serial divisions, eight `imul` in 54 instructions.

Draft 7 reported mod-100 ahead of Puff2 here (12.59 against 13.83). **That is not
reproduced.** Both cores measured in one binary at identical flags put Puff2
first (10.02 against 11.56), which is what the instruction counts predict; the
old pair came from two different harness builds.

mod-1e4 performs the same single division and the same two four-byte stores as
Puff4, in 16 instructions against 14. The 1.7-cycle gap is the address
arithmetic: indexing a `uint32_t` table folds the ×4 into the addressing mode,
while the byte table needs an explicit scale and add for each of the two blocks.
Puff4 is 1.89x the two-digit core and 1.33x the plain four-digit printer.

### 4.10 Memory-resident streaming

The 4,096-value batch is deliberate: it keeps the input in L2 and the branch
predictor trained, so the arithmetic is what gets measured. The complement is a
streaming run: **8,388,608 distinct values, mixed 50/50** — half uniform below
`10^6`, half full-range, not full-range uniform as draft 7's numbers could be
read to imply. One pass per trial, 25 trials, dependent chain.

The output buffer is 24 bytes per value, pre-faulted: 201,326,592 bytes. The
values actually write 7.81 bytes each on `u32` and 12.64 on `u64`, so the
footprint is 33.5 MB of input plus 65.6 MB of output on `u32` (99 MB) and 67.1
plus 106.0 MB on `u64` (173 MB). Both are past the 27.5 MB L3.

**Table 4.10 — cycles per conversion, distinct inputs, one pass per trial.**

| Distribution | puff2 | puff4 | jeaiii | mod100 | mod1e4 |
|:---|---:|---:|---:|---:|---:|
| u32 mixed 50/50 | 33.92 | **26.95** | 30.40 | 45.04 | 36.97 |
| u64 mixed 50/50 | 46.15 | **37.96** | 42.64 | 70.86 | 53.25 |

Puff4 wins both rows, by 1.26x over Puff2 and 1.13x over jeaiii on `u32`, and
1.22x and 1.12x on `u64`. The margin is slightly smaller than the warm one
(1.30x and 1.23x in Table 4.2) because the memory system adds a roughly constant
cost to every printer; it does not reorder them.

The L1d miss rates are the warm ones (0.81 and 1.22), because the input stream is
prefetched and each line is touched once before it is evicted: one-touch data
does not displace the table's hot lines. This table is a bandwidth check, not a
latency one.

### 4.11 Code size

**Table 4.11 — `.text` bytes and instruction counts, `-O3 -DNDEBUG`, one function per instantiation, sizes from `nm -S`.**

| Instantiation | bytes | `imul` | `shr` | `lea` |
|:---|---:|---:|---:|---:|
| Puff2, 32-bit | 906 | 26 | 20 | 29 |
| **Puff4, 32-bit** | **497** | 10 | 5 | 22 |
| Puff2, 64-bit | 2015 | 60 | 48 | 58 |
| **Puff4, 64-bit** | **1197** | 22 | 12 | 54 |
| jeaiii, 32-bit | 987 | 8 | 32 | 58 |
| jeaiii, 64-bit | 2870 | 22 | 81 | 158 |
| Puff2 core | 122 | 6 | 4 | 1 |
| Puff4 core | 48 | 2 | 1 | 2 |

Puff4 is 1.82x smaller than Puff2 at 32 bits and 1.68x smaller at 64, even though
it carries 40 KB more read-only data. The branch tree is what costs text, and the
quad table replaces three levels of it with one division and two loads. jeaiii is
2.40x Puff4's 64-bit instantiation and 1.99x its 32-bit one; its 158 `lea`
instructions are the shift-and-add cascade that replaces the divisions. For a
printer called from many sites, or in a loop whose instruction footprint matters,
that is a second advantage the cycle counts do not show.

---

## 5. Ryu: The Floating-Point Algorithm

Ryu works in two stages.

1. **Convert.** From the IEEE-754 sign, mantissa, and exponent, `d2d`/`f2d`
   compute a decimal pair `(mantissa, exponent)` whose value is the shortest
   decimal that round-trips to the original bits. This is the expensive part.
   It uses the interval of values that round to the same float, scales it by a
   cached power of five, and removes digits while the interval still contains a
   single decimal. It never allocates and never uses bignums.
2. **Print.** `to_chars` (called `RyuFToChars`/`RyuDToChars` in the port) writes
   the mantissa's decimal digits, inserts the decimal point after the first
   digit, and appends the exponent in scientific notation.

Puff only touches stage 2. Everything that makes Ryu correct — the interval
arithmetic, the cached powers, the tie-breaking — is untouched.

---

## 6. Optimizing Ryu with Puff

### 6.1 What changed

Ryu prints from a 200-byte `char` table, indexing it with `(pair << 1)` and
copying two bytes per pair. Puff replaces that with the 100-word `uint16_t`
table, so the index is the pair value itself and each pair is one store. The
four-digit chunking stays; only the table and the addressing change.

```cpp
    while (output >= 10000) {
        const uint32_t c = output % 10000;
        output /= 10000;
        puff_store2(result + index + olength - i - 1, PUFF_DIGIT_PAIRS[c % 100]);
        puff_store2(result + index + olength - i - 3, PUFF_DIGIT_PAIRS[c / 100]);
        i += 4;
    }
```

The same substitution is applied to the eight-digit high path, the two-digit
tail, the two-digit leading pair that straddles the decimal point, and the
exponent. The patched `to_chars` in `f2s.c` and `d2s.c` reads:

```cpp
  uint32_t i = 0;
  while (output >= 10000) {
    const uint32_t c = output % 10000;
    output /= 10000;
    puff_store2(result + index + olength - i - 1, PUFF_DIGIT_PAIRS[c % 100]);
    puff_store2(result + index + olength - i - 3, PUFF_DIGIT_PAIRS[c / 100]);
    i += 4;
  }
  if (output >= 100) {
    const uint32_t c = output % 100;
    output /= 100;
    puff_store2(result + index + olength - i - 1, PUFF_DIGIT_PAIRS[c]);
    i += 2;
  }
  if (output >= 10) {
    const uint16_t c = PUFF_DIGIT_PAIRS[output];
    // The decimal dot goes between these two digits. PUFF_DIGIT_PAIRS stores
    // tens in the low byte on little-endian, so these two single-byte stores
    // are little-endian-only; a big-endian build must swap them. The
    // puff_store2 calls above need no such care: PUFF_PAIR is byte-swapped at
    // compile time, so the whole word is already in memory order.
    result[index] = (char) c;
    result[index + olength - i] = (char) (c >> 8);
  } else {
    result[index] = (char) ('0' + output);
  }
```

The files changed are `~/3P/ryu/ryu/puff_digits.h` (new table) and the
`to_chars` functions in `~/3P/ryu/ryu/f2s.c` and `~/3P/ryu/ryu/d2s.c`. The
ASCIICrabs port in `Ryu.hxx` emits the two bytes of a pair separately; applying
the same 16-bit store there should help more, but that port is not benchmarked
in this paper.

### 6.2 Why not eight digits at a time

It is tempting to reuse Puff's eight-digit grouping inside Ryu. It does not help,
and the reason is a counting error in the previous draft.

Ryu uses four-digit chunks with a **two-digit** table. Each chunk performs two
constant-division sequences: `output / 10000`, and `c / 100` to split the four
digits into pairs. Eight digits therefore cost **four** multiply-shifts, not
two. A four-digit table is what would make it two, and Ryu does not use one. The
previous draft's phrase "two multiply-shifts per eight digits" described the
four-digit table Ryu does not have.

Puff's own `Print8Decimals` with the two-digit table is in the same position:
three divisions per eight digits. The four-digit variant is the one that gets to
one. So the honest statement is narrower than the earlier drafts': the pair
table is the part of Puff that Ryu can use directly, replacing a byte table and
its shift-index arithmetic with native-order words and a single store. The
eight-digit grouping is only available to a printer that also pays for the
four-digit table.

### 6.3 Measurements

The previous draft's conversion table was produced by a loop that read only
`buf[0]` and had no output pin, so parts of the printing stage could be
optimized out; its "6% printer / 2–3% total" claim is not reproduced here.

The measurement below times the whole `d2s`/`f2s` call, pins every result with
`asm volatile("" : : "r"(n) : "memory")`, hashes all output bytes, and counts
**cycles** with `perf_event_open` as well as wall time. Each binary ran three
times in an ABABAB interleave on core 11, 25 trials of 128 passes over 4,096
random bit patterns each; the table reports the median of the three medians.
The control is `std::to_chars`, which the patch does not touch, so its movement
between the two binaries is the drift floor against which the Ryu change is
judged.

Cycles are the primary column. This core's clock moves by up to 3% between runs,
which is larger than the effect being resolved on `f2s`, and a cycle count does
not move with it.

**Table 6.1 — cycles per conversion, 4,096 random bit patterns, 128 passes,
median of three interleaved runs.**

| Printer | f32 cycles | f64 cycles | f32 ns | f64 ns |
|:---|---:|---:|---:|---:|
| Ryu upstream (200-byte `char` table) | 125.96 | 155.58 | 33.84 | 41.68 |
| Ryu with Puff pairs (16-bit words) | 125.62 | **150.82** | 33.06 | **40.66** |
| `std::to_chars` (control) | 185.36 | 200.65 | 48.67 | 53.94 |
| change, pairs vs upstream | −0.3% | **−3.1%** | −2.3% | −2.4% |
| control drift, same runs | −0.1% | 0.0% | +1.4% | +1.7% |

The pair table is worth **3.1% on `d2s`**: 4.8 cycles off a 155.58-cycle call,
where the three interleaved runs of each binary spread by 0.61 and 0.14 cycles.
On `f2s` it is worth **0.3%** — 0.35 cycles against a run-to-run spread of
0.81 and 0.69 — so no improvement is claimed there.

The `ns` column is the cautionary tale. It shows 2.3–2.4% on `f2s` for the pair
table, but the control moved 1.4% and 1.7% in the same runs, and the cycle
counts put the real effect at 0.3%. That gap is clock drift, and it is exactly
what the previous draft reported as a result: draft 7 measured `f2s` at −3.4%
and had to fall back on a drift argument to defend it. With cycles counted, the
`f2s` effect simply is not there.

The output is byte-identical before and after: FNV-1a `705cfe7cd4d15124` for
`d2s` and `935b5ba9a0e6ab04` for `f2s`, in all six runs. The patch changes the
store width, not the digits.

The earlier drafts' 6% and 2–3% figures came from an unpinned loop and are
superseded, not adjusted.

The earlier draft also inherited a misleading description of the workload. Uniformly
random IEEE-754 bit patterns are not short real-world decimals:

- in `f64`, the 52-bit significand needs 15–17 significant digits, and
  essentially every value needs the full 17; the exponent is uniform over 2046
  values, and 1 in 2048 patterns (0.049%) is NaN or infinity. The 4,096-value
  sample contained 1 such pattern (0.024%) and 1 subnormal or zero (0.02%).
- in `f32`, 1 in 256 patterns (0.39%) is NaN or infinity; the sample contained
  20 (0.488%).

So the conversion benchmark is a worst case for the digit printer: maximum
mantissa length and a non-trivial fraction of non-finite inputs. It does not
measure a typical `2.5`.

---

## 7. Correctness

**Integers.** The differential suite converts 3,600,000 values — 0 through 2000,
every power of two ±1 from `2^0` to `2^64`, every power of ten ±1 from `10^0` to
`10^19`, then uniform random fill to the 3.6-million count — through all four
widths and both table variants, and compares against `snprintf`: **28.8 million
checked conversions, 0 mismatches**.

**Bounds.** 2,300 edge values are converted into heap buffers of capacity 0
through 24 under `-fsanitize=address,undefined`, for both variants and all four
widths: **460,000 cases, 0 failures**. For a capacity at or below the reference
length the call must return `nullptr` and leave every canary byte untouched; for
a larger capacity it must match `snprintf` exactly and write the NUL. Null and
inverted pointers return `nullptr`.

**Agreement.** In the benchmark, every output byte of every printer is hashed
after each case, and each row's hash is compared with Puff2's before the row is
timed. Puff2, Puff4, jeaiii, mod-100, mod-1e4 and `std::to_chars` agree on all
310 cells of the 64 multi-printer cases, in both the unchecked and checked
tiers, and on the 108 pressure cells.

**Ryu.** The FNV-1a hash of every output is identical before and after the
patch: `d2s` `705cfe7cd4d15124`, `f2s` `935b5ba9a0e6ab04`, both with and without
the output pin. The optimization changes speed and nothing else.

**Disassembly.** No printer's fast path contains a `div` or `idiv`: constant
division is a reciprocal multiply and a shift throughout. The checked entry
carries no stack canary either. Compiled at this paper's flags
(`-O3 -DNDEBUG -DNOINLINE -fstack-protector-strong`), the `uint32`/Puff2 entry is
250 instructions and the `uint32`/Puff4 entry 142; neither contains a `%fs:0x28`
load, and neither has a relocation against `__stack_chk_fail`. The object
contains exactly four `__stack_chk_fail` relocations, and all four are inside
`TPrintUnsignedTightFallback` instantiations, which is where the canary lives
now. Every `div` in the object is in that fallback too: 13 in the
`uint32`/Puff2 one and 5 in the `uint32`/Puff4 one, because GCC compiles a
`[[gnu::cold]]` function for size and uses hardware division there while the hot
path uses reciprocal multiplies. That difference is itself the proof that the
fallback is off the measured path — it runs only when the caller's buffer is
too small for the value.

The eight-digit core contains four 16-bit stores and zero 16-bit arithmetic; the
`uint32` printer contains 27 16-bit stores across all paths and zero 16-bit
arithmetic.

**The framework copy.** The ASCIICrabs header (`ASCIICrabs/Puff.hpp`) still has
the old control flow: the eight- and sixteen-digit writers are called at lines
355–421, and the `nil_ref >= stop` tests live at the labelled entry points above
them, so an undersized buffer is written before it is rejected; the exact
eight-digit return at line 355 has no test at all. This paper's reference
implementation is the one that was fuzzed under ASan. Porting the same writers
into the framework copy is a separate change that requires the CrabsTK seam
build to verify, and was not attempted here.

**Width-delegation pitfall.** A common refactor splits the integer length search
into 16-, 32-, and 64-bit versions and delegates upward. If the 32-bit version
hands values below `2^16` to the 16-bit version, it must still handle the top of
that decimal bucket: `2^16 = 65536` is five digits, so `[65536, 99999]` needs an
explicit five-digit case. The same holds at `2^32 = 4294967296`, which is ten
digits, so `[2^32, 10^10)` needs an explicit ten-digit case. Omitting either is
an off-by-one that full-width differential testing catches at once.

---

## 8. Lessons

1. **A byte store is not a 16-bit store.** Packing pairs big-endian turned one
   `movw` into two byte stores and cost the full-range rows 1.5x. The table
   layout and the store instruction are one design decision, not two.
2. **Put the bounds check at the door.** Per-path checks after the writes are
   both slower and wrong. One capacity test, one unchecked fast path, one stack
   fallback.
3. **Never narrow a hot intermediate.** A 16-bit division in a 32-bit block is a
   partial-register merge, not a register saving.
4. **The dependency chain sets the core.** Puff2's six multiplies in two levels
   beat mod-100's eight in four; Puff4's two in one level beat both. Counting
   instructions without counting depth predicts nothing.
5. **A 40 KB table is affordable when it is read once per conversion.** It costs
   +0.58 L1d misses per conversion at rest and +1.15 under the heaviest eviction
   pressure, and no cliff: 23.37 → 23.70 cycles for 256 extra lines swept per 64
   conversions. The earlier claim that the small table overtakes it under
   pressure did not survive measurement.
6. **A benchmark measures branch prediction as much as arithmetic.** The
   per-digit rows and the by-length row for the same printer differ by nearly
   3x, and the difference is the tree, not the digits.
7. **Code placement is a first-order effect at this scale.** The one-digit row
   reverses when the call boundary is removed; no table conclusion can be drawn
   from it.
8. **One invocation, one table.** Two harnesses produced two sets of numbers
   that disagreed by 15% and two drafts that contradicted each other. Medians,
   IQRs, a control, and an output hash make the claims checkable.
9. **A warm batch is an upper bound, and must be labeled as one.** The same
   printers measured 1.30x and 1.23x apart warm, and 1.26x and 1.22x apart when
   the input streamed from memory. Both are true; only the second is a claim
   about a workload.
10. **A bigger table can mean smaller code.** Puff4 carries 40 KB more data and
    1.82x and 1.68x less text than Puff2 (41–45%), because a table replaces a
    branch tree.
11. **Cold code is not free, it is just not counted.** Moving the tight-buffer
    path behind `[[gnu::noinline, gnu::cold]]` removed the canary and the frame
    setup from the checked entry, but the compiler then chose hardware division
    for the fallback, which the hot path never uses. Optimizing for size and
    optimizing for latency are different jobs, and the attribute lets the
    compiler do both in one file.

---

## 9. Conclusion

Puff is a fast integer printer because it knows the digit count before it starts
and because it writes digits straight from a table. With the four-digit table it
converts uniformly random 32-bit values in 13.26 cycles and 64-bit values in
30.97 cycles — 26.95 and 37.96 with distinct, memory-resident input — which is
1.25x the two-digit table at both widths, 1.68x and 1.31x jeaiii, and 3.09x and
2.82x the modulo-100 loop. It is not the fastest on every distribution: jeaiii
wins the narrow, predictable buckets, and a plain four-digit-LUT printer wins
eleven of the 66 distribution rows, mostly one-to-eight-digit values where
Puff4's dispatch costs more than the extra table buys. Puff4 wins 46 of the 66
and three are ties.

The multiply accounting, stated precisely this time:

| Printer | Multiplies per 8 digits | Chain depth |
|:---|---:|---:|
| Puff4 core | 2 (one reciprocal, one back-multiply) | 1 |
| Puff2 core | 6 (three per level, two levels) | 2 |
| mod-1e4, isolated 8-digit block | 2 (one `/ 10000`: reciprocal + back-multiply) | 1 |
| mod-1e4, general `% 10000` loop | 4 (two `/ 10000` steps) | 2 |
| mod-100 | 8 (four `/ 100`) | 4 |
| jeaiii | 1 scaling multiply, then a shift/LEA cascade per pair | length-dependent |

The two `mod-1e4` rows are why Section 4.9 exists: an isolated eight-digit block
and a general modulo-10000 loop perform the same division but do not have the
same chain, and a table that conflates them misstates the depth by a factor of
two.

The earlier claim that Puff's core "needs fewer multiplies and a shorter
dependency chain than either competitor" holds against mod-100 and the general
modulo loops, but not against an isolated `mod-1e4` block, which Table 4.9
measures at the same two multiplies and the same depth, and not against jeaiii,
which uses one multiply to reach fixed point. jeaiii does use a table: a 200-byte
table of digit pairs, '00' through '99', the same table Puff's two-digit
configuration uses. What its `* 100` shift-and-add cascade replaces is the
*division*, not the table: it never divides and never loops, and pays for that
in code size. What Puff4 has over jeaiii is not a lower multiply count; it is a
shorter, more predictable dispatch and a chain that does not depend on the
digit count. That is why it wins full-range and mixed traffic and loses the
four-to-eight-digit buckets.

The disassembly backs the table. jeaiii's `to_text_from_integer` contains 22
`imul`, 158 `lea`, and 81 `shr` in 2,870 bytes; that cascade is what replaces the
divisions, at 2.4x the code of Puff4's 64-bit instantiation. Puff4's 32-bit
instantiation is 497 bytes, and its eight-digit core is two `imul` and one `shr`
(Section 4.11). The two printers
reach the same digit stream by opposite trades: Puff buys table and spends one
multiply; jeaiii buys arithmetic and spends code.

For floating-point numbers, Ryu is the right algorithm and Puff is the right
table. Replacing Ryu's byte table with native-order 16-bit pairs is worth 3.1% on
`d2s` and is not resolvable on `f2s` on this host. The eight-digit
grouping that helps Puff's integer printer does not help Ryu, because Ryu groups
in fours and would have to buy a 40 KB table to group in eights.

Where this matters is anywhere large numbers of values become text — JSON and
XML, loggers, compilers, databases, protocol encoders, and battery-powered
devices — because those workloads spend a surprising fraction of their time
converting numbers to characters.

---

## Bibliography

1. U. Adams. *Ryu: Fast Float-to-String Conversion.* PLDI 2018.
   <https://github.com/ulfjack/ryu>
2. F. Loitsch. *Printing Floating-Point Numbers Quickly and Accurately with
   Integers.* 2011.
   <https://www.cs.tufts.edu/~nr/cs257/archive/florian-loitsch/printf.pdf>
3. M. Yip. *dtoa-benchmark.* <https://github.com/miloyip/dtoa-benchmark>
4. J. E. Anhalt III. *jeaiii/itoa: Fast integer to ASCII.*
   <https://github.com/jeaiii/itoa>
5. A. Fog. *Instruction Tables: Lists of Instruction Latencies, Throughputs and
   Micro-operation Counts.* <https://www.agner.org/optimize/instruction_tables.pdf>
6. T. Granlund and P. L. Montgomery. *Division by Invariant Integers Using
   Multiplication.* PLDI 1994. <https://gmplib.org/~tege/divcnst-pldi94.pdf>

## License

Copyright AStarship.

