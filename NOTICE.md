# NOTICE

`glsl_ast` (`Blood-Libs/glsl-ast`) is an independent, clean-room pure Blood implementation of an
OpenGL Shading Language (GLSL 4.50 / 4.60) zero-allocation streaming lexer, preprocessor directive
parser, typed flat-arena AST, recursive-descent + Pratt parser, and canonical GLSL transpiler.

## Upstream Reference Studied

- **Project:** `phaazon/glsl` (crate `glsl` `7.0.0`)
  - **Repository:** <https://github.com/phaazon/glsl> (published crate `glsl-7.0.0.crate` on crates.io)
  - **Commit SHA studied:** `74673ce95179e56ca1e12f2aea268a342c5a8aa9` (from `.cargo_vcs_info.json` of `glsl 7.0.0`)
  - **Original Author:** Dimitri Sabadie `<dimitri.sabadie@gmail.com>`
  - **Original License:** `BSD-3-Clause`

## Specifications Implemented

- **Khronos OpenGL Shading Language (GLSL) Specification 4.50 & 4.60** — lexical grammar (all 113
  built-in scalar, vector, matrix, sampler, shadow sampler, image, and `atomic_uint` types; storage,
  layout, precision, interpolation, `invariant`, and `precise` qualifiers; control-flow keywords;
  decimal/octal/hexadecimal signed and unsigned integer literals; single- and double-precision
  floating-point literals; C/GLSL operators and comments), preprocessor directives (`#version`,
  `#extension`, `#define`, `#undef`, `#if`, `#ifdef`, `#ifndef`, `#elif`, `#else`, `#endif`,
  `#include`, `#line`, `#pragma`, `#error`), full 15-level expression precedence grammar, statements,
  structs, interface blocks, function prototypes/definitions, and canonical formatting.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the BSD 3-Clause
License (see `LICENSE`).
