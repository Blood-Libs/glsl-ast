# Changelog

All notable changes to `glsl_ast` (`Blood-Libs/glsl-ast`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Span & Error Taxonomy (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `Span`, `ErrorKind`, and zero-allocation `LexError` plus structured `ParseError`.
- **Zero-Allocation Streaming Lexer (`lexer.blood`):**
  - `@derive(Copy)` `GlslTokenIter` over `[u8]` with a 256-byte ASCII classification LUT and O(1)
    length+first-byte keyword/type dispatch covering all 113 GLSL 4.50 / 4.60 built-in types
    (including `mat2x2`..`dmat4x4` canonical aliases), all qualifiers, all control keywords,
    decimal/octal/hexadecimal integer literals (`u`/`U`), float/double literals (`f`/`F`/`lf`/`LF`),
    all 3-char/2-char/1-char operators, `//` and `/* ... */` comments, `\`+newline continuations,
    and all 14 preprocessor directives.
- **Flat-Arena GLSL 4.50 / 4.60 AST (`ast.blood`):**
  - Complete typed flat-arena `TranslationUnit` with `@derive(Copy, Eq, Show)` arena nodes, zero-copy
    `Span` identifiers/strings, and contiguous `IdRange` list slices mirroring `phaazon/glsl` (`glsl 7.0.0`).
- **Recursive-Descent + 15-Level Pratt Parser (`parser.blood`):**
  - Full parser for `TranslationUnit`, all 14 preprocessor directives, `FunctionDefinition`,
    `Declaration` (`FunctionPrototype`, `InitDeclaratorList`, `Precision`, interface `Block`,
    `Global`), `Stmt` (`Compound`, `Declaration`, `Expression`, `Selection`, `Switch`, `CaseLabel`,
    `While`, `DoWhile`, `For`, `Jump`), and `Expr` (15-level Pratt precedence + comma operator),
    guarded by `MAX_DEPTH = 128`.
- **Canonical GLSL Formatter / Transpiler (`printer.blood`):**
  - `format_translation_unit`, `format_decl`, `format_stmt`, and `format_expr` producing readable,
    precedence-accurate GLSL 4.50 source guaranteed to round-trip cleanly.
- **Verification Suite (`lexer_tests.blood`, `parser_tests.blood`, `property_tests.blood`):**
  - 23 VM tests including `@budget(max_heap_allocs: 0)` proofs for `GlslTokenIter`, full Vertex /
    Fragment PBR / Geometry / Tessellation / Raymarching / Compute shaders, 15-level Pratt
    precedence checks, `MAX_DEPTH` anti-stack-overflow proofs, and seeded `std.Tape` round-trip and
    zero-trap fuzz properties.
