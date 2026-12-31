# `glsl_ast` (`Blood-Libs/glsl-ast`)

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

## License

Licensed under the BSD 3-Clause License (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
