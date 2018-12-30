Go Language (GoLang) is imperative. The syntax is as follows:

No semicolon at the end of each line

**Comments**: Line comments using ```//``` and multiple line comments as ```/* */```

**I/O**: Import the ```fmt``` package for formatting input and output and import the ```bufio``` package for read and writing

```
fmt.Print(5)//prints 5
reader := bufio.NewReader(os.Stdin) //creates an input buffer to read from the console
text := reader.ReadString(‘\n’) //reads a string
```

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

**Functions**: Functions are declared using the keyword ```func```. It allows multiple returns

```
//function name: add
//parameters: x - integer
//            y - integer
//return int
func add(x int, y int) int {
       return x + y
}
```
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

> Function overloading and overriding

GoLang does not support overloading of methods and operators. It makes method dispatching simpler, which was ultimately GoLang’s decision to have rather than the convenience overloading provides. GoLang does not support function extension or function overwriting. It matches functions with their names only and not parameters.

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
