   
Go is a compiled language. There are three phases of the compiler:

**Scanner(lexer)**: converts source code into a list of tokens for use by the parser

**Parser**: converts the tokens into an abstract syntax tree to be used by code generation

**Code generation**: converts abstract syntax tree to machine code

Scanner converts source code text into tokens. Tokens are represented by its position, type and raw text in Go. 
Parser converts the tokens into an Abstract Syntax tree (AST). AST enables you to see the program structure like functions and constant declarations. The AST is converted to binary code when it is passed through the code generator.