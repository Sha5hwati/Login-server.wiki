# Control flow, type system, and data type range

### Some syntax
Go Language (GoLang) is imperative. The syntax is as follows:

No semicolon at the end of each line

**Comments**: Line comments using // and multiple line comments as /* */

**Variables**: var declares 1 or more variable. := Is the shorthand for declaring and initializing a variable. Uninitialized variables are initialized are zero-valued.

```
var x int //Declares a variable x of type int

var b, c int = 1, 2 //Declares integers a and b and initializes it to 1 and 2 respectively.

f := “word” //Declares a string f and initializes to “word”

var d = true //sets variable d to true
```

**Selection**: if/else statements are used for selections. We do not need parentheses around the conditions in Go, but the braces are required. A statement can precede conditions.
```
if 8%4 == 0 {
    fmt.Println(“8 is divisible by 4”)
}

//Example of statements in if/else statements
if num := 9; num < 0 {
    fmt.Println(“negative”)
} else if num < 10 {
    fmt.Println(“1 digit number”)
} else {
    fmt.Println(“multiple digit number”)
}
```
        
**Repetitions**: Go has only one looping structure, the for loop. There is no parenthesis around the statement and the braces are always requires.
```
for i := 0; i < 10; i++ {
        sum += i
}
```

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

### Build-in data types and their ranges
Some of the build in data types are as follows: 
```
bool //true, false

String //collection of 0, 1 or more 1 byte character

int    //signed platform depend
int16  //16-bits -2^15 to 2^15-1
int32  //32-bits -2^31 to 2^31-1
uint   //8-bits 0 to 255
uint8   //8-bits 0 to 255
uint64  //64-bits 0 to 2^64-1
uintptr //large enough to hold bit pattern of any pointer

byte // alias for uint8
rune // alias for int32
     // represents a Unicode code point

float32 //32-bits, single-precision
float64 //64-bits, double precision(default type for floating types)

complex64 //both real and imaginary float32 type
Complex128 //both real and imaginary float64 type (default type for complex numbers)
```
The main types are the ones in bold. The other ones in each row show different width versions of the data types, which I think is important to note because it displays how explicit Go Language (GoLang) types can be. For example, int8 is an int that is 8-bits wide. Other things to note, int, uint, and uintptr depend on the system, but can be 32 bits on 32 bit systems and 64 bits on 64 bit systems. Go does not have a char data type.
