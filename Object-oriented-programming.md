# Object-oriented programming in Go Language

While it may seem like GoLang doesn’t have classes, they do actually define objects that can be used to define common code for code reuse of objects that are “the same”. However, they followed Java in the multiple inheritance scheme with interfaces, rather than having classes. This would still make GoLang module based.

```
type Animal struct {
    Name string
    mean bool
}

type Cat struct {
    Basics Animal
    MeowStrength int
}

type Dog struct {
    Animal
    BarkStrength int
}
```

Above are three structs OOP for example. We have a base struct and two other structs that are specific to the base. The Animal structure contains attributes that all animals share and the other two structs are specific to cats and dogs.

All of the member properties (fields) are public except for mean. The mean field in the Animal struct starts with a lowercase letter. In Go, the case of the first letter for variables, structs, fields, functions, etc. determine the access specification. Use a capital letter and it’s public, use a lowercase letter and it’s private. An identifier that starts with a capital letter is exported from the package, and can be accessed by anyone outside the package that declares it.
If an identifier starts with a lowercase letter, it can only be accessed from within the package.

### Structure
    
**Modules**. A module is a collection of related Go packages that are versioned together as a single unit. Most often, a single version-control repository corresponds exactly to a single module, but alternatively, a single version-control repository can hold multiple modules. Modules are an experimental opt-in feature in Go 1.11, with the hope of incorporating feedback and finalizing the feature for Go 1.12. 

**Packages**. Go programs are constructed by linking together packages. A package in turn is constructed from one or more source files that together declare constants, types, variables and functions belonging to the package and which are accessible in all files of the same package. Those elements may be exported and used in another package.

**Namespace**. Namespace is handled using third party package. 

Scope operator. Go is scoped using blocks. Blocks are sequence of statements within curly braces. An identifier declared in a block may be re-declared in an inner block. While the identifier of the inner declaration is in scope, it denotes the entity declared by the inner declaration. 
