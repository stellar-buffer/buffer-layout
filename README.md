# @stellar/buffer-layout

`@stellar/buffer-layout` is a TypeScript library for translating between JavaScript values and binary buffers. It gives you a composable, schema-driven way to encode and decode structured binary data — without writing a single byte-manipulation loop by hand.

Built on top of the original [`buffer-layout`](https://github.com/pabigot/buffer-layout) by Peter A. Bigot, this fork adds full TypeScript types and is the standard serialization tool used across the Solana ecosystem.

[![NPM version](https://img.shields.io/npm/v/@solana/buffer-layout.svg)](https://www.npmjs.com/package/@solana/buffer-layout)
[![Build Status](https://travis-ci.org/pabigot/buffer-layout.svg?branch=master)](https://travis-ci.org/pabigot/buffer-layout)
[![Coverage Status](https://coveralls.io/repos/pabigot/buffer-layout/badge.svg?branch=master&service=github)](https://coveralls.io/github/pabigot/buffer-layout?branch=master)

---

## What It Does

You define a layout — a schema describing the shape of your binary data — and use it to encode JavaScript values into a `Uint8Array` or decode bytes back into JavaScript objects.

Layouts are composable and immutable. A structure can contain sequences, sequences can contain unions, unions can contain bit fields. The library handles fixed-length and variable-length data, little-endian and big-endian byte order, and everything in between.

---

## Who Is This For?

- **Solana developers** building programs or clients that need to serialize on-chain account data or instruction payloads.
- **Protocol implementers** working with binary wire formats, file formats, or network packets.
- **Anyone** who needs a clean, typed alternative to manual `Buffer.read*` / `Buffer.write*` calls.

---

## Installation

```bash
npm install @solana/buffer-layout
```

Requires Node.js 5.10 or later.

---

## Supported Types

### Scalar Numerics

| Factory | Description |
|---|---|
| `u8()`, `u16()`, `u24()`, `u32()`, `u40()`, `u48()` | Unsigned integers, little-endian, 1–6 bytes |
| `u16be()`, `u24be()`, `u32be()`, `u40be()`, `u48be()` | Unsigned integers, big-endian |
| `s8()`, `s16()`, `s24()`, `s32()`, `s40()`, `s48()` | Signed integers, little-endian |
| `s16be()`, `s24be()`, `s32be()`, `s40be()`, `s48be()` | Signed integers, big-endian |
| `nu64()`, `nu64be()` | 64-bit unsigned integer decoded as a JavaScript `Number` |
| `ns64()`, `ns64be()` | 64-bit signed integer decoded as a JavaScript `Number` |
| `f32()`, `f32be()` | 32-bit float |
| `f64()`, `f64be()` | 64-bit float (double) |
| `constant(value)` | Zero-span constant — takes no space in the buffer |

### Aggregate Types

| Factory | Description |
|---|---|
| `struct(fields)` | Heterogeneous object with named fields |
| `seq(elementLayout, count)` | Homogeneous array; count can be fixed or data-dependent |
| `union(discriminator, defaultLayout)` | Discriminated union with registered variants |
| `bits(word)` | Packed bit fields within an 8, 16, 24, or 32-bit integer |

### Strings & Raw Data

| Factory | Description |
|---|---|
| `cstr()` | NUL-terminated UTF-8 string |
| `utf8(maxSpan?)` | UTF-8 string with optional length bound |
| `blob(length)` | Fixed or variable-length raw bytes |

### Metadata Layouts

| Factory | Description |
|---|---|
| `offset(layout, offset?)` | Reads a value at a fixed offset from another layout |
| `greedy(elementSpan)` | Calculates element count from remaining buffer space |

---

## Core Concepts

### Layouts are immutable

Every layout instance is frozen after construction. To reuse a layout under a different property name, call `.replicate('newName')` — it returns a shallow copy with the new name.

### Span

Every layout has a `span` — the number of bytes it occupies. A positive span is fixed at definition time. A negative span means the size is data-dependent and must be resolved at runtime via `getSpan(buffer, offset)`.

### Properties

When a layout has a `property` name, it maps to a key in the decoded object. Unnamed layouts act as padding — they consume bytes but don't appear in the output.

### Composability

Layouts nest freely. A `struct` can contain a `seq` of `union`s, each with `bits` fields inside. The library resolves spans and offsets recursively.

---

## Examples

All examples assume:

```js
const lo = require('@solana/buffer-layout');
```

### Array of integers

Encode and decode a four-element array of 16-bit signed little-endian integers:

```js
const ds = lo.seq(lo.s16(), 4);
const b = Buffer.alloc(8);

ds.encode([1, -1, 3, -3], b);
// b → <01 00 ff ff 03 00 fd ff>

ds.decode(b);
// → [1, -1, 3, -3]
```

### Struct with padding

Matching a C struct with alignment padding on a 32-bit little-endian machine:

```c
struct ds {
  uint8_t v;
  uint32_t u32;
} st;
```

```js
const ds = lo.struct([
  lo.u8('v'),
  lo.seq(lo.u8(), 3), // alignment padding — no property name
  lo.u32('u32'),
]);

const b = Buffer.alloc(8);
b.fill(0xbd);

ds.encode({ v: 1, u32: 0x12345678 }, b);
// b → <01 bd bd bd 78 56 34 12>

ds.decode(b);
// → { v: 1, u32: 305419896 }

ds.offsetOf('u32'); // → 4
```

### Packed struct (no padding)

```js
const ds = lo.struct([lo.u8('v'), lo.u32('u32')]);

ds.offsetOf('u32'); // → 1
```

### Tagged union

A 5-byte structure where the first byte determines how the remaining four bytes are interpreted:

```js
const t = lo.u8('t');
const un = lo.union(t, lo.seq(lo.u8(), 4, 'u8'));

un.addVariant('w'.charCodeAt(0), lo.u32(), 'u32');
un.addVariant('h'.charCodeAt(0), lo.seq(lo.s16(), 2), 's16');
un.addVariant('f'.charCodeAt(0), lo.f32(), 'f32');

un.decode(Buffer.from('7778563412', 'hex'));
// → { u32: 305419896 }

un.decode(Buffer.from('660000bd41', 'hex'));
// → { f32: 23.625 }
```

### Packed bit fields

Matching a C bit field struct:

```c
struct ds {
  unsigned int b00l03 : 3;
  unsigned int flg03  : 1;
  unsigned int b04l18 : 24;
  unsigned int b1Cl04 : 4;
};
```

```js
const ds = lo.bits(lo.u32());
ds.addField(3, 'b00l03');
ds.addBoolean('flg03');
ds.addField(24, 'b04l18');
ds.addField(4, 'b1Cl04');

const b = Buffer.alloc(4);
b.fill(0xff);

ds.encode({ b00l03: 3, b04l18: 24, b1Cl04: 4 }, b);
ds.decode(b);
// → { b00l03: 3, flg03: true, b04l18: 24, b1Cl04: 4 }
```

### Variable-length sequence with external count

A struct where a leading byte stores the count of following pairs:

```js
const n = lo.u8('n');
const pr = lo.seq(lo.cstr(), 2);
const vla = lo.seq(pr, lo.offset(n, -1), 'a');
const st = lo.struct([n, vla], 'st');

const b = Buffer.alloc(32);
b.fill(0);

st.encode({ a: [['k1', 'v1'], ['k2', 'v2'], ['k3', 'etc']] }, b);
st.decode(b);
// → { n: 3, a: [['k1', 'v1'], ['k2', 'v2'], ['k3', 'etc']] }
```

### Greedy sequence (implicit length from buffer size)

Useful when data arrives over a packetized interface and the packet length implies the array size:

```js
const st = lo.struct([
  lo.u8('prop'),
  lo.seq(lo.u16(), lo.greedy(lo.u16().span), 'data'),
], 'ds');

const b = Buffer.from('21010002030405', 'hex');
st.decode(b);
// → { prop: 33, data: [1, 770, 1284] }
```

### Decoding into class instances

Use `bindConstructorLayout` to couple a class with a layout, enabling OOP-style encode/decode:

```js
const util = require('util');

function MyUnion() {}
lo.bindConstructorLayout(MyUnion, lo.union(lo.u8('t'), lo.seq(lo.u8(), 4, 'u8')));

function Vu32(v) { this.u32 = v; }
util.inherits(Vu32, MyUnion);
lo.bindConstructorLayout(Vu32, MyUnion.layout_.addVariant('w'.charCodeAt(0), lo.u32(), 'u32'));

const v = MyUnion.decode(Buffer.from('7778563412', 'hex'));
// v instanceof Vu32 → true
// v.u32 → 305419896

const b = Buffer.alloc(MyUnion.layout_.span);
new Vu32(0x12345678).encode(b);
```

### NUL-terminated C string

```js
const ds = lo.cstr();
const b = Buffer.alloc(8);

ds.encode('hi!', b);
ds.decode(b); // → 'hi!'
ds.getSpan(b); // → 4  (3 chars + NUL)
```

### Fixed-length blob at an offset

```js
const ds = lo.blob(4);
const b = Buffer.from('0102030405060708', 'hex');

ds.decode(b, 2);
// → <03 04 05 06>
```

---

## Getting Started

### Build

```bash
npm run build
```

Compiles TypeScript source from `src/` to `lib/` using `tsc`.

### Test

```bash
npm test
```

Runs the full test suite with Mocha (TDD interface). Tests live in `test/LayoutTest.js` and `test/examples.js`.

### Lint

```bash
npm run eslint
```

### Docs

```bash
npm run docs
```

Generates API documentation with TypeDoc into `docs/`.

---

## API Reference

Full API documentation is available at [pabigot.github.io/buffer-layout](http://pabigot.github.io/buffer-layout/).

Key classes:
- [`Layout`](http://pabigot.github.io/buffer-layout/module-Layout-Layout.html) — abstract base
- [`Structure`](http://pabigot.github.io/buffer-layout/module-Layout-Structure.html)
- [`Sequence`](http://pabigot.github.io/buffer-layout/module-Layout-Sequence.html)
- [`Union`](http://pabigot.github.io/buffer-layout/module-Layout-Union.html)
- [`BitStructure`](http://pabigot.github.io/buffer-layout/module-Layout-BitStructure.html)
- [`Blob`](http://pabigot.github.io/buffer-layout/module-Layout-Blob.html)
- [`CString`](http://pabigot.github.io/buffer-layout/module-Layout-CString.html)
- [`NearUInt64`](http://pabigot.github.io/buffer-layout/module-Layout-NearUInt64.html)

---

## License

MIT © Peter A. Bigot
