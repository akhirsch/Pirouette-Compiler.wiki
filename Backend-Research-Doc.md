## Preamble
We want to implement a backend for the Pirouette compiler. This will be the under-the-hood functionality for sends and receives between locations (Alice sends to Bob). For the purposes of our backend choice, there are three main functionalities we are concerned with:

**Scheduling:** The method of concurrency/parallelism we are using. Think “what process needs to run and when?”. Different libraries will have different mechanisms for scheduling, including: 
Process: distinct computers and operating systems
Domain: a heavier version of a thread. Can have multiple domains in one process, but only one per core. Domains can communicate with one another and have shared memory.
Thread: a unit of execution in a process. OCaml threads within the same domain execute one after another, so they are concurrent, but not parallel. 
Fiber/Task: a lightweight unit of execution managed by the library. Thousands of fibers can be run on one domain. While one fiber is waiting, the library switches to another one.

**Channels:** A channel is a queue of messages between a sender and a receiver within a single process where there is a shared memory. Backends that handle channel creation are good for local communication.

**Transport:** Transport is the mechanism for communication between distinct processes that don’t share memory. The message being sent is first serialized (packaged up), usually with the Marshal module, then is sent over some pipe like TCP or UNIX sockets. Backends that support transport are good for true distributed systems.

### Reccomendation
Eio provides the most functionality out of any library. It handles scheduling and channels, which we care about for a multiprocessed backend. It is stable in its current state, so we will not have to worry about any updates breaking our implementation. It also provides a substantial testing suite which allows programmers to create simulated networks and fake clocks to test the backend implementation, which will be extremely helpful for implementing a test suite.


## Stdlib: ([OCaml Parallelism](https://ocaml.org/manual/5.3/parallelism.html), [OCaml API](https://ocaml.org/manual/5.3/api/index.html))

Stdlib is ocaml’s standard library. Locations (Alice or Bob) are either domains or threads. It uses the Domain module for shared-memory parallelism, Threads module for concurrency, and Unix sockets for distributed parallelism. Processes are synchronized using the modules Atomic, Mutex, Condition, and Semaphore. Because this is already included with the OCaml standard library, it would be a quick and lightweight option for a backend implementation.

### Pros
- Lightweight
- Full coverage at a low level
- Has been done before in the old pirouette compiler
- Well maintained and documented
- Stable (not subject to large functionality changes)
- Can be used for both local and distributed
- No dependencies (easy to compare to theory semantics)
- Syntax is relatively easy to follow
- Full control over channels
- Good choice for a minimal backend implementation

### Cons
- Domain creation is DIY
- Receives are blocking, so threads or domains are forced to wait
- Channel implementation is DIY, making concurrency bugs possible
- Implementation may require more labor than other libraries that offer more handling for our desired functionality 
- Not fault tolerant. Other domains are not notified when one fails


## DomainsLib (https://github.com/ocaml-multicore/domainslib)

Domainslib is a library built on top of Stdlib and gives it added functionality. It uses only two modules: Task for performing parallel computations, and Chan for creating communication channels (used for sends and receives). Tasks are managed by task queues, and each process has a domain. All programs are wrapped in Task.run

### Pros
- Simple & Easy to implement (probably the easiest)
- Has been done before in the old pirouette compiler
- Simple syntax so easy to learn
- Handles channel creation with the Chan module

### Cons
- Doesn’t handle networking, so that needs to be done DIY (Marshal + unix)
- Extra dependency (each program needs domainslib installed)


## OcamlMpi (https://github.com/xavierleroy/ocamlmpi/)

MPI (Message Passing Interface) is an interface that outlines a structure for communication between processes. It’s used extensively in high performance computing, and is very directly applicable for Pirouette. OcamlMPI does technically support networking, though is best used on a cluster or for shared computations between cores on a single computer. 

### Pros
- Simple & Easy to implement
- Very good example available in the ChorMPI compiler
- Minimal setup for local systems
- Already set up on the pi cluster
- Should have minimal setup for any arbitrary distributed system
- Really easy to write programs with (only one program for all processes, pattern match on rank)
- Works well with choreographies for the future of Pirouette
- Implementation can be done very quickly

### Cons
- Lacks a bit of functionality, but is good enough for Pirouette’s use
- Default sends are blocking, which could result in deadlock. The programmer needs to be aware of this and avoid it when creating the backend.
- Extra dependencies


## Saturn (https://github.com/ocaml-multicore/saturn)

Saturn is not a backend on its own but rather is a collection of concurrency-safe (specifically, lock-free) data structures. It does not provide any scheduler or transport, but these data structures can be used in conjunction with other libraries such as Domainslib or Stdlib. One such data structure is its queue, which would be very useful in implementing a scheduler by hand. It also offers “unsafe” data structures which compromise safety guarantees for speed benefits.

### Pros
- Offers many helpful data structures that can be used for almost any backend library
- Good fit for choreographies since it is lock-free

### Cons
- Doesn’t work as a backend on its own



## Eio (https://github.com/ocaml-multicore/eio)

Eio (effects-based I/O) is a library that offers the most functionality out of any other library on this list. It can be installed with “opam install eio_main”. Eio picks its own operating system backend and runs all tasks as fibers. Fibers are organised in switch blocks, which are scopes that hold a group of fibers and resources. Switches handle fiber cancellation in the event of a failure. 

### Pros
- Supports scheduling, channels, and message transport (All functionality)
- Works for both local and distributed applications
- Has handling for failed threads/communications (good for fault-tolerant systems)
- Built-in thread timeouts and cancellations
- Lots of examples on github
- Has a testing environment where you can test endpoint code on a simulated networks and fake clocks (Eio_mock)
- Scales well to many processes and/or threads

### Cons
- Heavyweight dependency. Multiple packages needed
- Heavier implementation. 
- Could be a bit more complicated to implement


## Moonpool (https://github.com/c-cube/moonpool)

Moonpool manages concurrency and parallelism via pools of threads within pools of domains. It pre-allocates one domain per core on the system, saving time and simplifying the scheduling structure. Multiple different pool types are offered depending on how you want to handle task scheduling as a programmer.

### Pros
- Less dependencies than Eio
- Offers multiple schedulers
- Has decent testing options

### Cons
- Unstable, labeled as experimental (built on Picos)
- Doesn’t offer distributed transport, so only good for local

## Picos (https://github.com/ocaml-multicore/picos)
Picos is an interface that describes three specific functionalities: fiber, computation (a block of operation that finishes with a value or a failure), and Trigger (a signal that the fiber waits on).

### Pros
- Seemingly no pros when compared to other libraries

### Cons
- Experimental and unstable according to the documentation
- Only an interface, so doesn’t provide a scheduler or transport, and doesn’t seem to handle channels
- Not widely used


## OxCaml (https://oxcaml.org/)
Not currently understood. Seems to be some sort of extension to OCaml’s type system.

## Pros
- 

## Cons
- Appears much too complicated and involved to be worth including in pirouette right now
- The library is still experimental, so not in a stable state to work with