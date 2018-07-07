* SingleCall vs Singleton  
* Marshal by value vs Marshal by reference


## SingleCall vs Singleton

The difference between SingleCall and Singleton is that, for SingleCall , every incoming request will get a new instance of the defined type created to handle that call. Each instance will have its own memory space and instance variables, but they can still share static and global variables, external resources, files, network connections, etc. If the SingleCall class is coded to access any shared memory state in a thread-unsafe manner, then you will have issues.

A Singleton, on the other hand, only gets one instance created for all incoming requests, so by definition, every instance variable in use within that singleton is, in fact, shared among all incoming requests.