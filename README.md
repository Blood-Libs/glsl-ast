# `glsl_ast` (`Blood-Libs/glsl-ast`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/glsl-ast/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/glsl-ast/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/glsl-ast@v0.1.0 --name glsl_ast`
> **Docs & Benchmarks:** [blood-libs.github.io/glsl-ast/](https://blood-libs.github.io/glsl-ast/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 8.938 ms | 105.407 ms | **Blood 11.79× faster** |
| WASM32 `Oz` gz | 51.1 KiB | 82.2 KiB | -38% |
| Native ELF / RSS | 294.6 KiB / 2128 KiB | 516.0 KiB / 2716 KiB | -43% ELF |
| LLVM Tests | 23/23 passed (0.98s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) OpenGL Shading Language (**GLSL 4.50 / 4.60**) zero-allocation lexer,
preprocessor directive parser, flat-arena typed AST, recursive-descent + 15-level Pratt parser, and
canonical GLSL transpiler/formatter over `[u8]`.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 `extern service`**, **0 external dependencies**, **0 I/O**
- Compatible with **native LLVM**, **BIR VM**, and freestanding **`wasm32-unknown-unknown`** (`0` host imports)
- **Zero-allocation streaming lexer (`GlslTokenIter`, `@derive(Copy)`):** proven `@budget(max_heap_allocs: 0)` on complete PBR Fragment and Compute shaders
- **Flat-arena AST (`TranslationUnit`):** every AST node is `@derive(Copy, Eq, Show)` using zero-copy `Span` byte offsets and packed `IdRange` arena slices (eliminating per-node `String`/`Box`/`Vec` heap allocations)
- **Explicit stack-overflow protection:** `MAX_DEPTH = 128` enforced across expressions, statements, structs, and initializers (0 traps on adversarial inputs)
- **1-to-1 structural parity** with Khronos GLSL 4.50 / 4.60 and `phaazon/glsl` (`glsl 7.0.0`, BSD-3-Clause)

## Features

### 1. Zero-Allocation Lexer (`lexer.blood`)
- `@derive(Copy)` `GlslTokenIter` with an O(1) 256-byte ASCII classification LUT and length+first-byte keyword/type dispatch
- All **113 built-in GLSL 4.50 / 4.60 types** (scalars, vectors, matrices including `mat2x2`..`dmat4x4` canonical aliases, float/int/uint samplers, shadow samplers, images, `atomic_uint`)
- All storage, `layout`, precision (`highp`/`mediump`/`lowp`/`precision`), interpolation (`smooth`/`flat`/`noperspective`), `invariant`, `precise`, `subroutine`, and control-flow keywords
- Integer literals (decimal, octal with strict `0..7` validation, hexadecimal `0x`/`0X`, `u`/`U` suffix), single-precision floats (`1.0`, `1.`, `.5`, `1e-3`, `1.0f`/`F`), and double-precision floats (`1.0lf`/`LF`)
- All C/GLSL operators (3-char `<<=`/`>>=`, 2-char `==`/`!=`/`<=`/`>=`/`&&`/`||`/`^^`/`++`/`--`/`<<`/`>>`/`+=`..`|=`, 1-char punctuation/operators)
- Single-line `//` comments, `/* ... */` block comments (SIMD-accelerated scan), `\`+newline line continuations, and all 14 preprocessor directives (`#version`, `#extension`, `#define`, `#undef`, `#if`, `#ifdef`, `#ifndef`, `#elif`, `#else`, `#endif`, `#include`, `#line`, `#pragma`, `#error`)

### 2. Typed Flat-Arena AST & Parser (`ast.blood`, `parser.blood`)
- `parse_translation_unit(src: [u8]) -> TranslationUnit fails { ParseError }`
- `parse_translation_unit_str(src: str) -> TranslationUnit fails { ParseError }`
- `parse_translation_unit_with_depth(src: [u8], max_depth: u64) -> TranslationUnit fails { ParseError }`
- `parse_expr_bytes(src: [u8]) -> (TranslationUnit, ExprId) fails { ParseError }`
- `parse_expr_str(src: str) -> (TranslationUnit, ExprId) fails { ParseError }`
- Full coverage of `ExternalDecl` (`Preprocessor`, `FunctionDefinition`, `Declaration`), `Declaration` (`FunctionPrototype`, `InitDeclaratorList`, `Precision`, `Block`, `Global`), `Stmt` (`Compound`, `Declaration`, `Expression`, `Selection`, `Switch`, `CaseLabel`, `While`, `DoWhile`, `For`, `Jump`), and `Expr` (all 15 GLSL 4.50 precedence levels + comma operator, swizzles, multi-dimensional array indexing, type/array constructors, method calls like `arr.length()`, and `foo(void)`).

### 3. Canonical GLSL Formatter / Transpiler (`printer.blood`)
- `format_translation_unit(tu: TranslationUnit) -> str`
- `format_decl(tu: TranslationUnit, id: DeclId) -> str`
- `format_stmt(tu: TranslationUnit, id: StmtId) -> str`
- `format_expr(tu: TranslationUnit, id: ExprId) -> str`
- Preserves exact operator precedence, unary token-separation (`-(-x)`, `+(++x)`), dangling-`else` disambiguation, comma/assignment parenthesization in constrained slots, canonical float/double suffixes, and round-trips cleanly through both `glsl_ast` and `glsl 7.0.0`.

## Quick Example

```blood
let shader: str = """
#version 450 core
layout(std140, binding = 0) uniform Camera {
    mat4 viewProj;
} u_cam;
layout(location = 0) in vec3 a_pos;
void main() {
    gl_Position = u_cam.viewProj * vec4(a_pos, 1.0);
}
"""

let tu: glsl_ast.TranslationUnit = glsl_ast.parse_translation_unit_str(shader)?
let formatted: str = glsl_ast.format_translation_unit(tu)
```

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `glsl` 7.0.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`16105041698468073404`), ABBA interleaving, and `5×` liveness gates. Full harness and all 196 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 192-glsl-ast — Benchmark Workload (GLSL 4.50 / 4.60 Full AST Parsing Suite)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 8.938 ms/call | 105.407 ms/call | **Blood 11.79× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2128 KiB | 2716 KiB | -22% |
| **Native ELF binary** (stripped release) | 294.6 KiB | 516.0 KiB | -43% |
| **Release build time** (cold) | 2.5s | 7.2s | 2.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 8.235 ms/call | 126.012 ms/call | **Blood 15.30× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 171.8 KiB / **65.2 KiB** | 229.6 KiB / 86.8 KiB | -25% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 108.5 KiB / **51.1 KiB** | 190.6 KiB / 82.2 KiB | -38% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=23 executed=23 passed=23 failed=0 skipped=0 refused=0` (0.98s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 11.79× faster natively** (`8.938 ms` vs `105.407 ms`) and **Blood is 15.30× faster in WASM32** (-38% `Oz` gz), with `0 unsafe`, `caps: []`, -43% native ELF, and -22% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the BSD 3-Clause License (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
