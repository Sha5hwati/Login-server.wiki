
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
