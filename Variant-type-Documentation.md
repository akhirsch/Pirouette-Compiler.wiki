# Variant type Documentation

Variant types let us create custom types that can represent different kinds of values. Each variant type has a name and one or more "constructors" that define the different forms the type can take.

OCaml examples: (https://cs3110.github.io/textbook/chapters/data/algebraic_data_types.html)

```Ocaml
type point = float * float type
shape =
| Point of point
| Circle of point * float (* center and radius *)
| Rect of point * point (* lower-left and upper-right corners *)

type string_or_int =
| String of string
| Int of int

type string_or_int_list = string_or_int list

let rec sum : string_or_int list -> int = function
| [] -> 0
| String s :: t -> int_of_string s + sum t
| Int i :: t -> i + sum t

let lst_sum = sum [String "1"; Int 2]
```

The constructors act like functions that create values of the variant type.

## Why replace TProd and TSum with Variants?

This sum type:

```Ocaml
type sum = TSum of int_type * string_type
```

Can be represented as:

```Ocaml
type variant_sum = | Left of int | Right of string

{τ1 + τ2 = type sum =
                    | inl : τ1 → sum
                    | inr : τ2 → sum
}
```

Or,

This product type:

```Ocaml
type prod = TProd of int_type * string_type
```

Can be represented as:

```Ocaml
type variant_prod = | Pair of int * string

{τ1 x τ2 = type prod =
                     | Pair : τ1 → τ2 → prod
}
```

Variants are more flexible because:

- They can have any number of constructors (not just 2)
- Each constructor can have different number/types of arguments
- They have meaningful constructor names
- They're easier to pattern match on

Suggested syntax (not final):

```Ocaml
type X :=
| constructor1 : arg1 , arg2 , arg3 , … , argn → X

constructor1 : arg1 → arg2 → … → argn → X
```

## Implementation plan:

1. Update the AST

- [x] add variant types to the AST
- [x] add expression and pattern forms

2. Update the parser and lexer

- [x] need to support new syntax for variant types

3. Add the variant type logic to existing tools and programs

- [x] DOT
- [ ] JSONIFY
- [ ] Pretty printer

4. Update the type checker

- [ ] modify the type checker to handle variant types
- [ ] implement constructor lookup and their arguments’ type checking

5. Update the code generation

Current Pirouette syntax:

```Ocaml
type tree =
          TSum of TInt,
          TProd of tree * tree ;
```

We can write that like this with variants:

```Ocaml
type tree =
          | Leaf : int -> tree
          | Node : tree * tree -> tree
```

It is much more readable and flexible, and pattern matching will be way way easier.

## Changes in AST

```Ocaml
type 'a typ =
……
| TVariant of 'a constructors list * 'a

and 'a constructors = {
name : string;
args : 'a typ list;
info : 'a;
}
```

- name: The constructor's name
- args: The types of arguments this constructor accepts (list of types)
- info: The annotation metainfo
- Constructors are records, and TVariant then contains a list of these records

```Ocaml
type 'a expr =
……
| Construct of string * 'a expr list * 'a
```

- Construct creates a variant value using a specific constructor

```Ocaml
type 'a pattern =
……
| PConstruct of string * 'a pattern list * 'a
```

- PConstruct matches a variant value with a specific constructor

## Adding variant type to the parser

Some design choices were made when adding variant types to the parser, but expected to change with some more time given.

example program with variant type:

```Ocaml
type testing :=
| None
| Some of P1.int
;

main :=
let P1.x := P1.Some(123); in
match P1.x with
| None() -> P1.0
| Some(n) -> P1.n
;
```

1. Kept the declarations’ syntax the same as other declarations in Pirouette “ := “
2. Allows constructors with no argument, 1 argument, and many arguments, split by \_
3. Had to write a new rule (constructor*arg_list_local & choreo) to solve ambiguity issues for the parser regarding * (whether it is TIMES or multiple constructors of a variant type)
4. To finish adding variant type into the parser in time for the end of sprint 4, even constructors with no arguments (e.g: None in the example program above) needs to have () with it.
5. When defining constructors, the types need to be defined with the location/caller
6. No "variant" keyword is required. Initially, a VARIANT token was required after the := in type declarations, but was later removed to make the syntax cleaner and more similar to OCaml's variant types.

> Future improvements: Remove the need for empty parentheses when using nullary constructors like None() in pattern matching
