# Implementation Details

## Tokenizer

- Types: keywords, identifiers, literals, symbols.
- Rules: splits on whitespace, handles strings/numbers.

## Parser

- Grammar: SQL-like.
- AST: Represents parsed statements.

## Statement Executor

- Executes SELECT, INSERT, CREATE TABLE, etc.
- Validates against catalog/schema.

## Pager

- Allocates 4KB pages.
- Reads/writes from disk.
- Caches pages for performance.

## Catalog

- Stores schema definitions.
- Manages metadata (table/column info).

---