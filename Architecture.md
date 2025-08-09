# Architecture

## High-level Overview

```
REPL → Tokenizer → Parser → Executor → Catalog + Pager
```

## Block Diagram

```
┌──────┐   ┌─────────┐   ┌───────┐   ┌──────────┐   ┌─────────┐   ┌───────┐
│ REPL │→→│ Tokenizer│→→│ Parser│→→│ Executor │→→│ Catalog │
└──────┘   └─────────┘   └───────┘   └──────────┘   └─────────┘
                                                      │
                                                    ┌───────┐
                                                    │ Pager │
                                                    └───────┘
```

## Components and Roles

- **REPL:** Handles user input/output.
- **Tokenizer:** Splits queries into tokens.
- **Parser:** Builds AST from tokens.
- **Executor:** Executes parsed statements.
- **Catalog:** Manages schemas/metadata.
- **Pager:** Handles page-based I/O and caching.

## Data Flow

User query → REPL → Tokenizer → Parser → Executor → (Catalog, Pager) → Data storage/retrieval

---