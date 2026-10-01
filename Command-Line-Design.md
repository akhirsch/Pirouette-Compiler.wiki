# What is a Command Line Interface?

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

# Implementation details

We describe our usage message with "pirouette [<file> | -input <input_string>] [-o <output>] [--pretty]". This implies that for any command to include the parser, it must include either an input file or string, and optionally can take an output file along with an optional pretty printing mode. 

The command line runner uses the Ocaml Arg library to parse an argument and save any strings and/or files that were given as part of the argument. It uses flags like '-i' or '--pretty' as indicators for what these input fields should be used for. Given these arguments, the runner feeds our program through the entire pipeline from beginning to end. This looks like:

Input Program -> Lexer -> Parser -> AST -> Type Checking (to be implemented) -> Ocamlgen (with chosen backend) -> OCaml Program

If the flags do not match their arguments, or are given in a form that is not permitted, the command line throws an error and prints out the usage message.
