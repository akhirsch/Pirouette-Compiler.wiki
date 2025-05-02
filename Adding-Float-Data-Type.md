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

From here, you should be able to use dune build and get a series of errors. These errors will be from incomplete pattern matching. Go to the line numbers from the errors and add floats to the pattern match. Below are the files that we added to for creating floats.

## ast_core
In ast_core we are only adding to local files since choreo and net would be affected by adding primitive data types.
* local.ml
* local.mli

## ast_utils
* pprint_ast.ml
* jsonify_ast.ml
* dot_ast.ml

## Codegen
	
* emit_core.ml

## Typing
Currently, floats are partially implemented in the type checker.
* typ_infer.ml


## Notes:
* Functions for floats in OCaml do not always have intuitive parameter and return types. For example in this file the function efloat has a string as an input. 
* The lexer and parser will not raise an error if you have incomplete or incorrect information for the data type.
* While it is easy enough to find the closest related data type and based every insertion on this, ensure that you change every relevant part of the code with the new data type. Once the pattern matching has been satisfied it is much more difficult to find an error in logic afterwards.

***

# Making operators for floats

Similar to OCaml, there are separate operators for floats and ints in pirouette. Unlike OCaml, for the time being there has to be separate operators made for equal, greater than, less than, greater than or equal, less than or equal, not equal, and negative. This is because the **unification algorithm** in the type checker is reliant on these operators only being used with ints. 

## Already added:

* Float Plus +.
* Float Minus -.
* Float Multiply *.
* Float Divide /.

## Need to still add:

* Float equal =.
* Float not equal !=.
* Float greater than >.
* Float less than <.
* Float greater than or equal >=.
* Float less than or equal <=
* Float negative **(tbd)**


The process for adding operators for floats is the same process as adding the float data type.







