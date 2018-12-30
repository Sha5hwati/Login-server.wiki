# Type Systems

### Dynamically typed language
Go Language (GoLang) is Statically typed. This makes sense with Go’s overall goals and aspirations. One of the quotes directly from the GoLang FAQ specifically states, “Go addressed these issues by attempting to combine the ease of programming of an interpreted, dynamically typed language with the efficiency and safety of a statically typed, compiled language.”
Go is a strongly typed language. Therefore something like, ``` “3” + 5 ``` which fails because strongly typed languages don’t allow for type coercion. However, the important part to note about this failure is when it fails. Statically typed languages fail these kinds of errors before it they’re run, and GoLang would exhibit this behavior.

### Statically scoped language
Go Language (GoLang) has static scope. GoLang has blocks which are sequence of statements (can be empty) enclosed with curly braces. (Blocks should not to be confused with functions which cannot be nested). This means for the blocks, the static scope is that variables declared within a block can only be seen within that block. Here is an example:
package main

```
import “fmt”

func main() {
   {//nestedBlock1
       v := 1
       {//nestedBlock2
           fmt.Println(v) //successfully prints v
       }
       fmt.Println(v) //successfully prints v
   }
   // “undefined: v” compilation error
   fmt.Println(v)
}
```

This shows the core component of static scoping. v is declared within a block (nestedBlock1) that is nested within main here. Notice that another block (nestedBlock2) is created shortly after v is declared. nestedBlock2 can see v because v was declared before the nestedBlock2 was created, so the print inside of nestedBlock2 will succeed. Similarly, the print inside of nestedBlock1 will succeed because it is called after v was declared and both the print function and v declaration happen within nestedBlock1. However, the print that happens outside and after of nestedBlock1 and inside the main function fails, this is because the block v is declared in, nestedBlock1, has closed, and nothing outside of nestedBlock1 may access parts of nestedBlock1. 
We’ve actually seen this behavior before in C++. If a variable is declared within a For Loop, If Statement, or While Loop, then it cannot be accessed once we exit the loop or If Statement. Furthermore, exiting a Loop and re-entering the loop for the next iteration destroys the variable and recreates it each time.