# Syntax, parsing, binding

### Compiled language
    
Go is a compiled language. There are three phases of the compiler:

**Scanner(lexer)**: converts source code into a list of tokens for use by the parser

**Parser**: converts the tokens into an abstract syntax tree to be used by code generation

**Code generation**: converts abstract syntax tree to machine code

Scanner converts source code text into tokens. Tokens are represented by its position, type and raw text in Go. 
Parser converts the tokens into an Abstract Syntax tree (AST). AST enables you to see the program structure like functions and constant declarations. The AST is converted to binary code when it is passed through the code generator.

### Structure
    
**Modules**. A module is a collection of related Go packages that are versioned together as a single unit. Most often, a single version-control repository corresponds exactly to a single module, but alternatively, a single version-control repository can hold multiple modules. Modules are an experimental opt-in feature in Go 1.11, with the hope of incorporating feedback and finalizing the feature for Go 1.12. 

**Packages**. Go programs are constructed by linking together packages. A package in turn is constructed from one or more source files that together declare constants, types, variables and functions belonging to the package and which are accessible in all files of the same package. Those elements may be exported and used in another package.

**Namespace**. Namespace is handled using third party package. 

Scope operator. Go is scoped using blocks. Blocks are sequence of statements within curly braces. An identifier declared in a block may be re-declared in an inner block. While the identifier of the inner declaration is in scope, it denotes the entity declared by the inner declaration. 
    

### Memory management
Typically, a functions parameters and local variables are allocated on the stack. Data that has longer lifespan than the scope it was created in finds place on heap. Data segment where global variables are sorted.
    Go routines have threads on which the memory is managed as follows:
as threads share same address space, so for each thread, it must have its own stack.
A large amount of memory is reserved for each thread’s stack along with a guard page
Large memory is allocated to make sure the threads stack will never hit the guard page
Go run time schedules a large number of goroutines onto a small number of threads. Instead of using guard pages, the Go compiler inserts a check as part of every function call to check if there is sufficient stack for the function to run. If there is not, the runtime can allocate more stack space. Because of this check, a goroutines can start with much smaller stack of as small as 8kb.
Go has its own garbage collectors. The garbage collector has to be aware of both heap and stack allocated items. This is easy to see if you consider a heap allocated item, H, referenced by a stack allocated item, S. Clearly, the garbage collector cannot free H until S is freed and so the garbage collector must be aware of lifetime of S, the stack allocated item.
