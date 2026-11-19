# What is the Foreign Function Interface?

The Foreign Function Interface (FFI) is a system that allow you to call OCaml functions within NetIR. Since we are compiling into OCaml, we don't need to reproduce all of the functions in OCaml, we can simply expose them. The FFI allows you to bind a function from OCaml to a name in NetIR, and indicate its type.

# How is it implemented?

OCaml functions in PPXLib are represented as "evar"s. This represents some variable bound by a name in OCaml. Built-in functions in OCaml are also just functions bound to names, so code generation for the function calls themselves will be handled no differently than standard NetIR functions. What needs to be added is foreign function declarations. These declarations will need to contain the name of the function as it will be used in NetIR, the name of the function in OCaml, and the type of the function. The syntax might look something like;

```foreign print = print_endline : str -> unit```

Since the NetIR name is user defined, we will want to add "pirc_" to the start of the NetIR function name to prevent naming collisions. This can be done during parsing. We can then take these declarations and make them toplevel declarations in the generated OCaml;

```let print = print_endline```

The types are only declared to tell NetIR how to typecheck the function. OCaml will already know the type of the function, so we do not need to generate the types.

# Modules

We are also exposing module based functions, such as `List.forall`. PPXLib's "evar" handles this automatically, so this needs no special consideration.