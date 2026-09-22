**What is a Command Line Interface?**

A command line interface allows one to use a piece of software (the Pirouette compiler, in this case) straight from the command line with a varied number of flags and arguments. For pirouette, a command to run the compiler might look like:
 
`pirouette input_program.pirc -o output.ml`

In this simple call, the compiler is invoked with the command “pirouette” and fed an input file and an output file. The compiler will take this input file, compile it, and put the generated code into output.ml. The -o (or equivalently, --output) flag tells the runner that we want to output to a file rather than the console. 

**Some other ways to use the command line:**

`pirouette -i "A.2 ~> B.num" -o output.ml`

Here, we give an input string containing a pirouette program rather than a file. We use the -i or --input flag to tell the runner we are giving it a string as input. (Disclaimer: the code in this example may or may not be valid pirouette syntax).

`pirouette input_program.pirc -o output.ml --pretty`

The -p or --pretty flag is used to tell the compiler to process the input code and print the formatted AST rather than raw OCaml code. This can be useful for debugging the compiler or verifying your code’s structure.

`pirouette input_program.pirc`

If you don’t give the compiler an output file, it will print the result out to the console. This can be used in the pretty printing mode as well.
