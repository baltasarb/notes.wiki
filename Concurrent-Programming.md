<div align="justify">

# Table of Contents

* [Exercises](#exercises)
    * [Synchronization with implicit and explicit monitors](#synchronization-with-implicit-and-explicit-monitors)
    * [Synchronization without locks](#synchronization-without-locks)


## Synchronization with implicit and explicit monitors

<b>1. Implement the Semaphore, SimpleSemaphore using implicit or explicit monitors, with the following public interface:</b>

```java
public class SimpleSemaphore{
    public SimpleSemaphore(int initialUnits);
    public void acquire();
    public void release();
}

```
<b>The constructor receives the initial available slots `initialUnits` as an argument.
The method `acquire` should  acquire exactly one unit from the semaphore if the number of units is greater than zero. If it cannot acquire it should wait for availability to do so.</b>  

<b>The method `release` should make one unit available to the semaphore allowing for another successfull call of the `acquire` method. This method is non-blocking.</b>

[Solution](https://github.com/baltasarb/notes/blob/master/concurrent-programming/jvm/src/test/java/synchronizationWithMonitorsTests/SimpleSemaphoreTests.java)  

[Tests](https://github.com/baltasarb/notes/blob/master/concurrent-programming/jvm/src/test/java/synchronizationWithMonitors/SimpleSemaphoreTests.java)


<b>2. Implement in either C# or Java, using implicit or explicit monitors, the synchronizer keyed exchanger, that haves the following public interface:</b>

```java
public class KeyedExchanger<T> {   
    public Optional<T> exchange(int ky, T mydata, int timeout) throws InterruptedException; 
} 
```

<b>The synchronizer supports information exchange between pairs of threads identified by a key. The threads that use this synchronizer manifest their availability to begin an exchange by calling the method `exchange`, specifying the pair identificator `key`, the object they they wish to give to the partner thread `myData` and optionally the maximum time they are willing to wait for the exchange to succeed `timeout`.</b>

<b>The method `exchange` terminates: </b>      
* <b>returning an `Optional` with a value, when a successfull exchange with another thread occurrs, being the object offered returned in the value of the `Optional`.</b>
* <b>return an empty `Optional`, if the waiting time is exceeded.</b>
* <b>throwing a `ThreadInterruptedException` when the wait is interrupted.</b>

[Solution](https://github.com/baltasarb/notes/tree/master/concurrent-programming/jvm/src/main/java/synchronizationWithMonitors/keyedExchanger)  
[Exhanger Tests](https://github.com/baltasarb/notes/blob/master/concurrent-programming/jvm/src/test/java/synchronizationWithMonitorsTests/ExchangerTests.java)  
[KeyedExchanger Tests](https://github.com/baltasarb/notes/blob/master/concurrent-programming/jvm/src/test/java/synchronizationWithMonitorsTests/KeyedExchangerTests.java)  


<b>3. Implement in either C# or Java the class EventBus with the follinw public interface:</b>  

```csharp
public class EventBus {   
    public EventBus(int maxPending);   
    public void SubscribeEvent<T>(Action<T> handler) where T: class;   
    public void PublishEvent<E>(E message) where E: class;   
    public void Shutdown(); 
} 
```
<b>This class provides a mecanism so that system events (e.g., user registered sucessfully, database connection failed) are published to every subscriber interested in that type of event. For instance, the system can have a component subscribed in the event of a successfull registration of a user to send him a welcome email.  
The publication of an event consists in an object being sent, called message, to every subscriber registered to that type of object.</b>  

<b>The method `SubscriberEvent` registers a `handler` to be executed when a message of type `T` is published, being the `handler` executed by the thread that made the respective handler registration with the `SubscribeEvent` method. Calling this method blocks execution, returning only after a `shutdown` or a thread interruption.</b>

<b>The method `PublishEvent`, which never blocks the calling thread, sends the specified message to the bus so that it is processed by every `handler` registered until that moment, whether they are or not processing another message. In case there are more than `maxPending` messages peing processed by the same `handler` the `PublishEvent` method should discard that event for that specific `handler`. `SubscribeEvent` should throw a `ThreadInterruptedException` in case the calling thread is interrupted while waiting or during the `handler` execution. After calling the method `Shutdown`, calls to `PublishEvent` should throw `InvalidOperationException` and all calls to `SubscriberEvent` should return after processing of all published messages. The `Shutdown` method should block the calling thread until the shutdown process is completed, that is, the processing of all messages given to the bus in finalized.</b>

[Solution](https://github.com/baltasarb/notes/tree/master/concurrent-programming/jvm/src/main/java/synchronizationWithMonitors/eventBus)  
[Tests](https://github.com/baltasarb/notes/blob/master/concurrent-programming/jvm/src/test/java/synchronizationWithMonitorsTests/EventBusTests.java)  

<b>4. Implement in either C# or Java, using implicit or explicit monitors, the synchronizer message queue that haves the folling public interface in Java:</b>

```java
public class MessageQueue<T> {   
    public SendStatus send(T sentMsg);   
    public Optional<T> receive(int timeout) throws InterruptedException; 
} 
public interface SendStatus { 
    boolean isSent();   boolean tryCancel();   
    boolean await(int timeout) throws InterruptedException; 
} 
```

<b>This synchronizer allows communication between producer threads and consumer threads.  
The operation `send` delivers a message to the queue `sentMsg`, and terminates imediatly, returning an object that implements the interface `SendStatus`. This object allows for the synchronization with the delivery of the respective message to another thread.  
The `isSent` method returns:</b>    
* <b>`true` if the message was delivered to another thread.</b>
* <b>`false` otherwise.</b>

<b>The method `await` synchronizes with the message delivery:</b>  
* <b>returns `true` when the message is received by a consumer thread.</b>
* <b>returns `false` if the waiting time is exceeded.</b>
* <b>throwing an `InterruptedException` if the thread is interrupted while blocked.</b>

<b>The method `tryCancel` tries to remove the message from the queue, returning the success of that removal (it may no longer be possible).</b>  
<b>The method `receive` allows for the receival of a message from the queue and terminates:</b>
* <b>returns an `Optional` with the message, in case of success.</b>
* <b>returns an empty `Optional` if the waiting time is exceeded.</b>
* <b>throwing an `InterruptedException` if the thread is interrupted while blocked.</b>  

<b>The implementation of this synchronizer should optimize the number of thread commutations that occur under different circumstances.</b>

[Solution](https://github.com/baltasarb/notes/tree/master/concurrent-programming/jvm/src/main/java/synchronizationWithMonitors/messageQueue)  
[Tests](https://github.com/baltasarb/notes/blob/master/concurrent-programming/jvm/src/test/java/synchronizationWithMonitorsTests/MessageQueueTests.java)  

<b>5. Implement in either C# or Java, using implicit or explicit monitors, the synchronizer  simple thread pool               executor that executes the commands that it receives in one of the threads it creates and manages for that effect. The public interface for the synchronizer is the following:</b>

```csharp  
public class SimpleThreadPoolExecutor {   
    public SimpleThreadPoolExecutor(int maxPoolSize, int keepAliveTime);   
    public boolean execute(Runnable command, int timeout) throws InterruptedException;   
    public void shutdown();   
    public boolean awaitTermination(int timeout) throws InterruptedException; 
} 
```

<b>The maximum number of worker threads `maxPoolSize` and the maximum time that a thread may be inactive before terminating `keepAliveTime` are passed as arguments to the constructor of the class `SimpleThreadPoolExecutor`.
The management, by the synchronizer, of the worker threads must adhere the following criteria:</b>
* <b>if the number of worker threads is inferior to the specified maximum, it is created a new worker thread upon work submition, as long as there is no worker thread available to handle the work.</b>
* <b>the worker threads must terminate after `keepTimeAlive` milliseconds are passed without receiving any `command`.</b>
* <b>the number of worker threads existing in the pool may vary between zero and `maxPoolSize`.</b>

<b>The threads that pretend to execute functions through the `ThreadPoolExecutor` invoke the `execute` method, specifying the `command` to be executed. This method may block the calling thread because it has to guaranteed that the specified `command` is delivered to a working thread to execution and may terminate:</b>
* <b>normally, returning `true` if the command was delivered to execution.</b>
* <b>throwing a `RejectedOperationException` if the pool is in shutting down mode.</b>
* <b>returning `false` if the waiting time specified as `timeout` is passed with the work not being given to a thread.</b>
* <b>throwing an `InterruptedException` if the calling thread is interrupted.</b>

<b>Calling the method `shutdown` sets the pool state as shutting down and returns immediatly. In this mode, every call to the method `execute` should throw a `RejectedOperationException`. Every sumbition made before the method is called should be handled normally.</b>

<b>The method `awaitTermination` allows the calling thread to synchronize with the conclusion of the shutdown process of the executor, that is, until all the pending commands are accepted and all the active worker threads terminate:</b>
* <b>normally, returning `true`.</b>
* <b>returning false, on waiting time exceeded without the shutting down process concluded.</b>
* <b>throwing an `InterrutpedException` if the waiting is interrupted.</b>

<b>The implementation of this synchronizer should optimize the number of thread commutations that occur under different circumstances.</b>

[Solution](https://github.com/baltasarb/notes/tree/master/concurrent-programming/jvm/src/main/java/synchronizationWithMonitors/simpleThreadPoolExecutor)  
[Tests](https://github.com/baltasarb/notes/blob/master/concurrent-programming/jvm/src/test/java/synchronizationWithMonitorsTests/SimpleThreadPoolExecutorTests.java)  


## Synchronization without locks

<b>1. Implement the Semaphore, SimpleSemaphore without the use of monitors (lock free), with the following public interface:</b>

```java
public class SimpleSemaphore{
    public SimpleSemaphore(int initialUnits);
    public void acquire();
    public void release();
}

```
<b>The constructor receives the initial available slots `initialUnits` as an argument.
The method `acquire` should  acquire exactly one unit from the semaphore if the number of units is greater than zero. If it cannot acquire it should wait for availability to do so.</b>  

<b>The method `release` should make one unit available to the semaphore allowing for another successfull call of the `acquire` method. This method is non-blocking.</b>

[Solution](https://github.com/baltasarb/notes/blob/master/concurrent-programming/jvm/src/main/java/synchronizationWithoutLocks/SimpleSemaphore.java)  

[Tests](https://github.com/baltasarb/notes/blob/master/concurrent-programming/jvm/src/test/java/synchronizationWithoutLocksTests/SimpleSemaphoreTests.java)



</div>