* [Time, Sinchronization and Coordination](#time-,-sinchronization-and-coordination)
* SingleCall vs Scingleton  
* Marshal by value vs Marshal by reference

# Time, Sinchronization and Coordination

## Network Time Protocol

Modos de sincronização do NTP
• Multicast - Usado em LANs de alta velocidade. Periodicamente, um ou mais
servers enviam mensagens com um valor de relógio para os outros servidores
que acertam o seu relógio.  
• Procedure-call - Usado em LANs vizinhas. Similar ao algoritmo de Cristian.  
• Modo simétrico (symmetric mode) - os servidores, organizados em pares, trocam mensagens. Cada mensagem transporta os tempos da mensagem anterior e o tempo da mensagem enviada (na figura m´ transporta ti-3, ti-2 e ti-1).  

## SingleCall vs Singleton

The difference between SingleCall and Singleton is that, for SingleCall , every incoming request will get a new instance of the defined type created to handle that call. Each instance will have its own memory space and instance variables, but they can still share static and global variables, external resources, files, network connections, etc. If the SingleCall class is coded to access any shared memory state in a thread-unsafe manner, then you will have issues.

A Singleton, on the other hand, only gets one instance created for all incoming requests, so by definition, every instance variable in use within that singleton is, in fact, shared among all incoming requests.