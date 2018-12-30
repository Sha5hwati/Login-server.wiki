
Typically, a functions parameters and local variables are allocated on the stack. Data that has longer lifespan than the scope it was created in finds place on heap. Data segment where global variables are sorted.
    Go routines have threads on which the memory is managed as follows:
as threads share same address space, so for each thread, it must have its own stack.
A large amount of memory is reserved for each thread’s stack along with a guard page
Large memory is allocated to make sure the threads stack will never hit the guard page
Go run time schedules a large number of goroutines onto a small number of threads. Instead of using guard pages, the Go compiler inserts a check as part of every function call to check if there is sufficient stack for the function to run. If there is not, the runtime can allocate more stack space. Because of this check, a goroutines can start with much smaller stack of as small as 8kb.
Go has its own garbage collectors. The garbage collector has to be aware of both heap and stack allocated items. This is easy to see if you consider a heap allocated item, H, referenced by a stack allocated item, S. Clearly, the garbage collector cannot free H until S is freed and so the garbage collector must be aware of lifetime of S, the stack allocated item.
