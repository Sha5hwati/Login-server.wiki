# Comparison to C++, Java, Python and Scala
Compare and contrast Go to C++, Java, Python, and/or Scala

### Location it is used
The biggest comparison would have to be Go Language (GoLang), C++, and Python. The heaviest comparisons should be between GoLang and Python. One quick sentence for background, GoLang is a language by Google to solve the frustrations they had with Python (their goal was to combine the performance advantages of C++ with Python), and Google is a good authority on this as early Googlers (Sergey, Larry, Craig, etc.) solidified the decision of “Python where we can, C++ where we must.” [source] Naturally then, Python and GoLang have overlaps in usages.

Some uses of Python include data and API libraries. Also a lot of new web development and applications are completely Python. Google’s YouTube for example is entirely Python.


GoLang also tackles these same problems. Web applications, data servers, dockers and microservices are what GoLang is known for in particular.

### Where it excels
Strictly in comparison to Python, GoLang excels in data ranking and aggregation, so consequently data retrieval and data serving. GoLang is also well known for their simple and lightweight approach to serialization and deserialization, through their own approach towards threading with Goroutines.

It is almost like python but faster. Due to the simplicity of the language it compiles fast. It is a small simple language. Like python it is easy to learn. It is safe and reliable like Java. It is also concurrent, maintainable and portable.


### Where it fails
Python generally isn’t vanilla Python in large scale projects. Python has a variety of frameworks such as Ruby on Rails, Django, etc. the list really can go on forever. However, GoLang does not. GoLang’s package management in comparison to Python is also less than perfect, as there’s no way to specify version dependency or create reproducible builds. Finally, GoLang returns errors up the call stack, which make it easy to lose scope and difficult to truly make error messages meaningful. Though this seems to be an issue with Python as well.

It has a weak abstraction support. Unlike Java, Go does not have any classes hence not being very object oriented. Instead it has interfaces to support objects. It is not possible to write a library with a function that accepts any type of value without proper casting. It does not support function overloading. Like Java, it does not support multiple inheritance.


### Portability
GoLang’s compiler needs to be installed, but much like Java’s virtual machine, the compiler is written in C and C++. Since nearly every target platform has a C compiler available to it, GoLang is a portable language.

Go compiles the source code into binary code targeted at your platform to improve performance and at the same time it allows cross-platform compilation for different architecture and operating systems using the same source code on the sam machine when specified with the build flags, making it highly portable.

### Simplicity
GoLang forces programmers to stick to the basics, practically to the point of strictly enforcing it. It doesn’t really introduce new concepts other than their approach towards concurrency with Goroutines. The advantages are that this makes GoLang easy to learn, easy to read, and in Goroutines, light weight. Python is simple as well. Which is one of the advantages GoLang pulled from Python rather than C++.

### Orthogonality
As described by GoLang’s FAQ, GoLang is orthogonal to the point of making tradeoffs. GoLang would rather not have a feature than to break orthogonal concepts. A few examples of course include: methods can be implemented for any type; and structures represent data while interfaces represent abstraction. Python tries to stick with this paradigm as well, but C++ is a different story. While this allows for expressivity when programming in C++, it can easily become difficult to read and debug. By trying to be orthogonal, GoLang keeps simple, and keeps with its desire to be easy to read and learn.

### Reliability
You can create very reliable software with Go. I think the reliability heavily delves into statically typed and scoped, and GoLang decided to pull from C++ for this one rather than Python. It makes it so sadly you can’t have a list of all sorts of data types like Python, but it certainly makes it so the work is on the compiler, as it is statically typed AND statically scoped (Python is statically scoped but not statically typed). The language is simple and readable which also increases reliability. 
