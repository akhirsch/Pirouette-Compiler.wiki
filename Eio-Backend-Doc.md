# Eio Backend Design Doc
Eio Documentation can be found on their git page [here](https://github.com/ocaml-multicore/eio). They have a very well written README, so I highly suggest checking it out.

## Current status

The implementation of the Eio backend is still in progress as of 11/3/26, and so this design doc will continue to be updated in the future. The first implementation of the Eio backend will be multithreaded and will use eio fibers rather than domains despite the fact that a multiprocessed backend using domains is the end goal. I believe that fibers will be an easier implementation and will help with understanding how to build a fully fleshed-out multiprocessed backend with domains. 

## How Eio works (with fibers)

This is a simple hello world program in OCaml using the Eio library:
`let () = Eio_main.run (fun _env -> Eio.traceln "hello world")`

Often in Eio, you’ll see the OCaml function application operator ‘@@’ being used instead of nested parenthesis, which looks like this:
`let () = Eio_main.run @@ fun _env -> Eio.traceln "hello world"`

Eio_main.run will be used to run all of our programs. It functions as a sort of program wrapper for the Eio library to capture effects, exceptions, and so that Eio can choose the correct concurrency type based on your hardware.

### Simple send and receive example:

`let () =  ` \
 &ensp; `Eio_main.run @@ fun _ -> ` \
 &ensp; `let s = Eio.Stream.create 10 in ` \
 &ensp; `Eio.Fiber.both` \
 &ensp; &ensp; `(fun () -> Eio.Stream.add s 42)` \
 &ensp; &ensp; `(fun () -> Eio.traceln "got %d" (Eio.Stream.take s))`


This example shows a simple concurrent communication between two fibers. Fibers are lightweight threads, so they don’t technically run in parallel. Domains are used for that. 

Here, the number 42 is added to a stream which has a capacity of 10 items. Streams can be thought of as queues where the message is enqueued when it is added with `Eio.Stream.add`and dequeued with `Eio.Stream.take`.

`Eio.Fiber.both` is a function that runs two concurrent fibers and only returns once both have finished. This is a very helpful function for blocking communications between processes, like the simple send and receive above. It also has exception handling so that it fails gracefully if either fiber throws an exception.

## EIO Processes (Fiber vs Domain vs Process)

EIO offers three main ways of representing programs: Fibers, Domains, and Processes. 

`Eio.Fiber`: Fibers are analogous to operating system level threads, where each process/task runs as a thread. There is no fixed limit to how many fibers can be used, so one could have thousands or even more “processes” running at once, but importantly they run in series, not in parallel.

`Eio.Domain_manager`: Domains are heavy weight threads. Though multiple Domains can be run on the same core, it is more fitting for our use case to use one Domain per core and represent every process as a unique domain. This will allow us to run processes in parallel and give us the multiprocessed backend that we want.

`Eio.Process`: Eio processes are used for running external child processes. We don't have any interest in these for the Pirouette backend.

The end goal of our backend is to have true parallelism between processes. That means that one process can do its tasks the same time another process does its own. At the hardware level, that means each task will run on its own core. This is multiprocessing, and Domains will be the tool we use to achieve this. 

## EIO Processes Final Decision

We decided to use Eio.Domain_manager, with each Pirouette location represented by its own OCaml domain. This approach allows locations to execute independently and potentially in parallel, while using Eio.Stream for communication between them.

Before implementing this functionality in the backend, we created two proof-of-concept tests to verify how communication between domains works.

Test 1: Successful Communication (domain_test.ml)

The first test creates two domains, Alice and Bob, and uses an Eio stream to communicate between them. Alice sends the integer 42 using Eio.Stream.add, and Bob receives it using Eio.Stream.take.

The test successfully demonstrated that two domains can communicate through a shared stream on a single machine. It also confirmed that we could use this approach to represent communication between Pirouette locations.

Test 2: Blocked Communication (domaintest2.ml)

The second test was intentionally designed to demonstrate what happens when communication between domains is implemented incorrectly. Instead of sending a value using Eio.Stream.add, Alice attempts to receive a value using Eio.Stream.take. Bob also attempts to receive from the same stream.

Since neither domain sends a message, both domains wait indefinitely for data that never arrives. This demonstrates the blocking behavior of Eio.Stream.take when a stream is empty.

We intentionally included this test to better understand how Eio handles communication when messages are not available and to identify potential problems that could occur in the backend.

Conclusion

Together, these tests demonstrated both successful communication and a failure scenario involving blocked communication between domains. They helped establish that Eio streams are a suitable mechanism for communication between Pirouette locations while also highlighting the importance of correctly coordinating sending and receiving operations.

Based on these results, we decided to move forward with using one domain per Pirouette location, with Eio streams handling communication between them.

## Implementation of backend functions:


Location_type:
Fibers

Who_i_am:
Currently unknown

Send:
`Eio.Stream.add`

Recv:
`Eio.Stream.take`

Choose:
Currently unknown

am_i:
Currently unknown

