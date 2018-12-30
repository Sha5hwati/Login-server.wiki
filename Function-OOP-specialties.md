# Function/OOP/specialties

### Functions

GoLang has first class functions, so functions can be assigned to variables and passed in as parameters. As for parameters, it is very C++ like. It is only pass-by-value.

The pass-by-value and looks like this:

```
func zero(x int) {
  x = 0
}
func main() {
  x := 5
  zero(x)
  fmt.Println(x) // x is still 5
}
```

Pass by reference can be faked using pointers, as follows:

```
func changeValue(p *int) {
    p = 10
}

func main() {
    var x:= 5

    changeValue(&x)

    fmt.Println(x) //x is 10
}
```

### OPP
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

### Function overloading and overriding

GoLang does not support overloading of methods and operators. It makes method dispatching simpler, which was ultimately GoLang’s decision to have rather than the convenience overloading provides. GoLang does not support function extension or function overwriting. It matches functions with their names only and not parameters.

### Specialties

One of the main specialties of Go language is it’s goroutines. Goroutines are functions or methods that run concurrently with other functions or methods. Goroutines are extremely cheap when compared to threads.
Here is an example:

```
package main

import (  
    "fmt"
)

func hello() {  
    fmt.Println("Hello world goroutine")
}

func main() {  
    go hello() //invokes hello() in a goroutine
    fmt.Println("main function")
}
```

In the above example, ``` go hello() `` starts a new Goroutine. Now the ``` hello() ``` function will run concurrently along with the main() function. The main function runs in its own Goroutine and it is called the main Goroutine. 

The advantages of goroutines is that they are cheaper and faster than threads. It allows two or more functions to execute at once. Several goroutines communicate through channels.
