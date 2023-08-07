Welcome to the NodeTimerFADetachedThread Wiki!

Example of using a detached thread in **Node.JS**

Mainly the difference between a detached and synchronized thread is the following:
- Detached Threads will execute while the **Main Thread** / **Caller Thread** will continue executing and the **Caller Thread** will not wait for the **Child Thread** to complete
- Synchronized Threads will await the return of the method to the **Caller Thread** before the **Caller Thread** will continue execution