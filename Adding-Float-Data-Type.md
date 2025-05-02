Adding the float data type allows floating point numbers to exist in Pirouette. The process for adding the float data type is simple and the process will be similar for adding another data type.

# Implementation plan

## parsing

### lexer.mll
* Add float [regular expression](https://ocaml.org/manual/5.3/api/Str.html). 
> let float = (digit+  '.'  digit+)
* Add float token  
### parser.mly
* Add float as a token
* Add float t type as a token
* Add float as a local type
* Add float as a value

From here, you should be able to use dune build and get a series of errors. These errors will be from incomplete pattern matching. Go to the line numbers from the errors and add floats to the pattern match.

## Ast_core
## local.ml

## local.mli

## Ast_utils
	
### pprinter.ml

### jsonify.ml

### dot_ast.ml

## Codegen
	
### emit_core.ml

Functions for floats in OCaml do not always have intuitive parameter and return types. For example in this file the function efloat has a string as an input. 

## Typing

### typ_infer.ml
Currently, floats are partially implemented in the type checker


***

# Making operators for floats

Similar to OCaml, there are separate operators for floats and ints in pirouette. Unlike OCaml, for the time being there has to be separate operators made for equal, greater than, less than, greater than or equal, less than or equal, not equal, and negative. This is because the **unification algorithm** in the type checker is reliant on these operators only being used with ints. 

## Already added:

Float Plus +.
Float Minus -.
Float Multiply *.
Float Divide /.

## Need to still add:

Float equal =.
Float not equal !=.
Float greater than >.
Float less than <.
Float greater than or equal >=.
Float less than or equal <=
Float negative 


The process for adding operators for floats is the same process as adding the data type.







