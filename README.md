<h1 align="center">UDF Compiler</h1>

<p align="center">
  <strong>A C++20 compiler pipeline for the UDF language with Flex/Bison, semantic analysis, and code generation.</strong>
</p>

<p align="center">
  Parses UDF source into a typed AST with tensor and pointer support, validates types and symbol scopes, and lowers to XML or postfix target code.
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-4F46E5" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/C%2B%2B-20-20201D" alt="C++20">
  <img src="https://img.shields.io/badge/Frontend-Flex%20%2B%20Bison-20201D" alt="Flex and Bison">
  <img src="https://img.shields.io/badge/Build-Makefile-20201D" alt="Makefile">
</p>

<p align="center">
  <a href="#overview">Overview</a> Â·
  <a href="#architecture">Architecture</a> Â·
  <a href="#getting-started">Getting started</a> Â·
  <a href="#pipeline-entrypoints">Entrypoints</a> Â·
  <a href="#limitations">Limitations</a>
</p>

## Overview

This repository implements a compiler for the UDF language on top of the CDK infrastructure used at Instituto Superior TÃ©cnico. It covers lexical analysis, grammar-driven AST construction, symbol-table-driven type checking and `auto` inference, and visitor-based XML and postfix backends, including primitive, pointer, functional, and tensor constructs.

See the official [UDF Language Reference Manual](https://web.tecnico.ulisboa.pt/~david.matos/w/pt/index.php/Compiladores/Projecto_de_Compiladores/Projecto_2024-2025/Manual_de_Refer%C3%AAncia_da_Linguagem_UDF) for the language specification.

## Key features

- Flex lexical scanner and Bison LALR grammar
- Typed AST for declarations, expressions, functions, control flow, and tensors
- Symbol-table-driven semantic validation and `auto` type inference
- Primitive, pointer, functional, and tensor types
- Visitor-based XML and postfix backends
- Runtime-backed tensor operations and structured diagnostics

## Architecture

```mermaid
flowchart LR
    SRC["UDF source"] --> SCAN["Flex scanner"]
    SCAN --> PARSE["Bison parser"]
    PARSE --> AST["Typed AST nodes"]
    AST --> TYPE["Semantic analysis<br/>type checker"]
    TYPE --> XML["XML writer"]
    TYPE --> POSTFIX["Postfix writer"]
    POSTFIX --> RTS["CDK / RTS runtime boundary"]
```

The scanner and parser construct UDF-specific nodes under `ast/`. `targets/type_checker.cpp` annotates and validates the tree, and backend visitors consume the typed AST without coupling code generation to parsing.

Further detail is in [docs/architecture.md](docs/architecture.md), [docs/language.md](docs/language.md), and [docs/semantics.md](docs/semantics.md).

## Pipeline entrypoints

| Phase | Source |
| --- | --- |
| Scanning | [`udf_scanner.l`](udf_scanner.l) |
| Parsing and AST construction | [`udf_parser.y`](udf_parser.y) |
| Semantic analysis and type checking | [`targets/type_checker.cpp`](targets/type_checker.cpp) |
| XML output | [`targets/xml_writer.cpp`](targets/xml_writer.cpp) |
| Postfix code generation | [`targets/postfix_writer.cpp`](targets/postfix_writer.cpp) |

## Repository structure

```text
.
|-- .auto/                  # Generated visitor and node declarations
|-- ast/                    # UDF abstract syntax tree nodes
|-- docs/                   # Architecture, language, and development notes
|-- scripts/                # Local regression helpers
|-- targets/                # Semantic analysis and backend visitors
|-- factory.cpp             # CDK compiler registration
|-- udf_parser.y            # Grammar and AST construction
|-- udf_scanner.l           # Lexical specification
`-- Makefile
```

## Getting started

The compiler depends on the CDK and RTS packages supplied for the course environment. On the supported openSUSE setup:

```bash
zypper ar https://download.opensuse.org/repositories/home:/d4vid:/co25/openSUSE_Tumbleweed/ CO25
zypper refresh
zypper install libcdk20-devel librts6-devel
git clone https://github.com/jorgeflmendes/udf-compiler.git
cd udf-compiler
make
```

For a manually installed toolchain, set `ROOT` in the [Makefile](Makefile), then run:

```bash
make clean
make rebuild
```

## Running tests

Compare compiler output against a local authorized course fixture set:

```bash
./scripts/check-expected.sh
```

Course test inputs and expected outputs are not distributed in this repository, and GitHub CI is not configured because the CDK/RTS toolchain and fixtures are tied to the course environment.

## Limitations

- Building requires the course CDK/RTS toolchain.
- Authorized regression fixtures are not distributed here.
- Targets the UDF course language rather than a general-purpose ABI.
- Validated only on the supported Linux toolchain environment.

## Project origins

Developed for the **Compilers** course at Instituto Superior TÃ©cnico, University of Lisbon.

## License

Licensed under the [MIT License](LICENSE). The external CDK/RTS toolchain and course materials remain subject to their respective terms.
