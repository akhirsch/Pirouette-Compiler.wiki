# Fall 2026 Design Document for emit_core.ml 


## What should emit core do?
Emit core should take in AST nodes of both local and net types, and convert them into Ocaml parsetree nodes (which are of type structure_item) using ppxlib. It is supposed to be the part of the compiler that turns pirouette code into OCaml code.

## How should it do this?
The exact process depends on the individual AST node being converted, but the interface should be as follows:
* Have a program function that serves as the main entry point for emit_core.ml. It will match on a list of Net statements and return and use ppxlib to return an OCaml parsetree 
* Have a helper function for handling Local AST nodes
* Have a helper function for handling Net AST nodes

* We want to be able to handle statements (expressions of type stmt) differently depending on whether they are type declarations (TypeDecl, ForeignTypeDecl) or value bindings (Decl, Assign, ForeignDecl), but we want to return a valid Ocaml parsetree node for both.

## What is currently wrong?
Emit core is not currently handling type declarations. All statements are fed into the function emit_net_binding, which pattern matches on stmt types and returns an Ocaml value binding. It currently only matches on Assign and ForeignDecl statements.

`(* convert a list of statements into a let-in chain *)`
`let main_expr = ref Builder.eunit in`
`let rec emit_net_toplevel = function`
     `| [] -> !main_expr`
     `| stmt :: stmts -> (`
         `match`
           `Emit_core.emit_net_binding ~self_id:loc_id`
             `(module Msg_http_intf)`
             `stmt`
         `with`
         `| exception Emit_core.Main_expr e ->`
             `main_expr := e;`
             `emit_net_toplevel stmts`
         `| binding ->`
             `Ast_builder.Default.pexp_let ~loc Recursive [ binding ]`
               `(emit_net_toplevel stmts))`

This function matches on a list of Net statements, calls emit_net_binding to turn the statement into a ppxlib value binding (which turns into a let statement), and returns the result. It also catches any errors in the case that emit_net_binding throws an exception.

This reveals a bit of the general philosophy of the previous emit_core implementation. It assumes that all Net statements passed through it are value bindings and can be turned into let statements, ignoring the fact that some, namely TypeDecl, are type declarations. Type declarations are a separate type from value bindings, so they cannot be written as let statements, hence why we cannot currently build them in.

Below is the error that you get when you try to use type declarations in emit core:

This expression has type
  name:label loc ->
  params:(core_type * (variance * injectivity)) list ->
  cstrs:(core_type * core_type * location) list ->
  kind:type_kind ->
  private_:private_flag -> manifest:core_type option -> type_declaration
but an expression was expected of type value_binding



We did try appending structure items of type declarations to this list but the way to work around the existing structure of emit core is fragile and difficult to follow.

Notably, ppxlib has built in functions to make different kinds of type declarations, such as variants, that can be used instead of creating them piece by piece with various other builder functions. This could be true (more research needed) for assignments, functions, and other kinds of expressions,  and we should use those built in functions rather than creating expressions through multiple builder functions. 

Additionally, the function emit_net_toplevel is declared identically in each toplevel backend (the code snippet from before). This both redundant and misplaced. emit_net_toplevel should be moved into emit_core.ml and should serve as its main runner. This will allow emit core to function as more of a black box, and will allow us to generalize its return type so that type declarations and value bindings can be handled together. 


## What should change?

Emit_core.ml + Emit_core.mli
* Add a main runner function
* Refactor so we are walking through the entire NetIR AST
* Give a more general return type so that all statements can be built in. (exact type currently unknown, more research needed)

toplevel_domain.ml + toplevel_domain.mli 
toplevel_http.ml + toplevel_http.mli 
toplevel_mpi.ml + toplevel_mpi.mli 
Move the function emit_net_top_level into emit_core.ml, and make one singular call to emit_core to receive the entire ocaml parsetree.



