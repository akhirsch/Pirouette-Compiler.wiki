# About the cluster
The cluster is a connected group of 16 Raspberry Pi computers. They can communicate with each other via IP addresses. Together, they form a distributed system. All computers in the cluster have a shared memory in the directory /scratch. You can access this directory by simply typing `cd /scratch` while connected to any one of the computers (see below on how to connect to the cluster). 

Note that `cd scratch` will not work. You must include the '/'.

This shared memory makes it easy to download files into the cluster, either by pulling from github or by using the usb hard drive that is plugged into the main raspberry pi. Using the shared directory is also currently the quickest and easiest way to run programs on each individual computer.

# How do I ssh into the cluster?

1. Turn on both switches at the desk. You should hear the cluster power up and see the lights turn on.
2. Plug the hdmi chord into your computer, either directly or with an adapter, and make sure it is connected to the root node (the top right raspberry pi). *Note: Connecting to the cluster is currently finicky on non-linux machines. We haven't yet been able to fix this.
3. Open your terminal and enter this command:
`ssh chourante@10.42.0.42`.
It will prompt you for a password. Enter [Password redacted for security reasons]
4. You should now be connected to the cluster.

# Common issues/questions

## How do I ssh into individual computers in the cluster?
Once you are connected to the cluster (see above), simply type the command:
`ssh pi@rpi_`.
and fill the underscore with a number from 1-15 (this is because there are 16 computers in the cluster). There is no pi@rpi0.
If you wanted to connect to node 1, you would enter `ssh pi@rpi1`. Notably, there is no pi@rpi0. The 0th node is actually just the head node, chourante, which you are already accessing when you first ssh into the cluster.

# Compiling and Running Pirouette Programs on the Cluster

## To compile a .pir program (namely, test/demo.pir):
First, make sure you have run the commands
`dune build @install
dune install`.
You only need to do this once.
Then, type the command: 
`dune exec bin/main.exe -- test/demo.pir --msg-backend http`.
Your code should compile into some number of executables. For demo.pir, you should have 16 .exe files.

## To run a program:
1. open a new terminal window for each endpoint in your program. For demo.pir, this would require 16.
2. in each terminal, ssh into a unique individual computer. (see above on how to do this)
3. if you want to see the output of each program, run exactly one executable in each window. for example, on pi@rpi1, you could run `./program_A.exe`. If you don't care about watching the output, you could write a bash script that SSHes into each pi and runs their corresponding program without opening a new window.
4. You should now be able to sit back and watch the program run!

