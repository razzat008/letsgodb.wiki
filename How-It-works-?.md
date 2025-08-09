# How It Works ?

## From User Input to Data Storage

1. **User Input:**  
   Example: `SELECT name FROM students WHERE age > 18;`
2. **REPL:** Reads input.
3. **Tokenizer:** Converts input to tokens.
4. **Parser:** Converts tokens to AST.
5. **Executor:** Processes AST, interacts with Catalog & Pager.
6. **Catalog:** Provides schema info.
7. **Pager:** Reads/writes data pages.

## Example Walkthrough

```
User: SELECT name FROM students WHERE age > 18;
→ Tokenizer: [SELECT, name, FROM, students, WHERE, age, >, 18]
→ Parser: AST for SELECT statement
→ Executor: Checks schema, reads pages, filters rows
→ Output: List of names matching condition
```


---