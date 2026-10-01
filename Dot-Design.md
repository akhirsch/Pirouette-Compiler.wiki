See[ https://github.com/akhirsch/Pirouette-Compiler/blob/ancient/lib/ast_utils/dot_ast.ml#L582](https://github.com/akhirsch/Pirouette-Compiler/blob/ancient/lib/ast_utils/dot_ast.ml#L582) for how this was implemented in the old repo

DOT is a language which allows you to define nodes and edges in a graph and render them visually

To generate dot code, we want to walk the ast and represent each node of the ast as a string: `node_name [label="Text"];`. As we walk the tree, we will keep concatenating these nodes together

We will do this on the `program` type, which is a list of decls. After walking the whole tree, we will have a list of nodes, and then we generate the full graph with: 

`digraph G {[list of nodes]}`


### Functions:

### [Generate_dot_code]

Entry point. 

-Takes a function of  `a -> string (metainfo_to_string). For this I think we can use meta.PosInfo.string_of_mi, which prints the filename and the lines of the file that it exists in

-Takes the program that needs to be visualized as a graph. (the ast program type. Decl list.)

Returns the full dot code for the ast

### [dot_decls decls] 
creates the dot code for a list of decls

-Takes a function of  `a -> string (metainfo_to_string)

-Takes the program that needs to be visualized as a graph. (the ast program type. Decl list.)

Calls dot_decl on each decl in the list

### [dot_decl decl] 
creates the dot code for one decl

-Takes a function of  `a -> string (metainfo_to_string)

-Takes the decl to generate dot code for

Matches on each decl type and returns the dot code for the input decl

### [dot_type]
-Takes a function of  `a -> string (metainfo_to_string). 

-Takes the type to generate the dot code for

Matches on each type type and returns the dot code for the input type

### [dot_pat]
-Takes a function of  `a -> string (metainfo_to_string). 

-Takes the pattern to generate the dot code for

Matches on each pattern type and returns the dot code for the input type

### [dot_expr]

-Takes a function of  `a -> string (metainfo_to_string). 

-Takes the expr to generate the dot code for

Matches on each expr type and returns the dot code for the input expr