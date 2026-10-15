# Emulated Backend and OCaml_gen Research and Design Doc

**Created by:** Jacqueline Parke

## Table of Contents

1. [NetIR Introduction](#1-netir-introduction)
2. [Background and Task Overview](#2-background-and-task-overview)
3. [Skeleton Outline](#3-skeleton-outline)
4. [Ppxlib](#4-ppxlib)
   - [Quotations](#quotations)
   - [Splice Holes](#splice-holes)
   - [Ast_builder](#ast_builder)
5. [Error Reporting](#5-error-reporting)

---

## [1] NetIR Introduction

**Local never communicates.**
**NetIR communicates: `send` and `recv` are in it.**

### Example of NetIR communication

Say you have a choreo that has `A.3 ~> B`. That is the choreo.

When compiled:

- NetIR is individual, but unlike Local, Net has `send` and `recv`.
- Net is the language that actually contains the communication instructions.
- Unlike choreo, where one program has every single instruction.
- NetIR replaces the choreo part but only for one person. Alice would only get the one instruction in the NetIR program, not the choreographic program.

---

## [2] Background and Task Overview

### Task Overview: Implement the Backend

A **LOCAL** multi-processor backend.

A first backend for Pirouette: take a NetIR program and emit, per participant, an OCaml file that "runs" cheaply and uselessly by logging every communication instead of performing it.

**Why:** Locations in Pirouette are typed by the backend they target. An emulated location never really sends or receives anything. It just records what *would* have happened. This lets the team run compiled programs and debug the compiler without any real networking, and the logs give cram tests something concrete to check.

**Pipeline:** NetIR AST → translator (`ocamlgen`) → OCaml AST (ppxlib Parsetree, built with metaquot) → pretty-printer → one `.ml` file per participant.

### The two parts

- **`ocamlgen` (compile time)** translates each participant's NetIR program into OCaml. Every generated file starts with a header that records who the participant is (`let me = "alice"`) and registers that name with the runtime. `send`, `receive`, `choose`, `allow choice` and `AmI` become calls to the runtime or simple checks against `me`.
- **`Dummybackend` (runtime)** is the library the generated files call into. Each operation prints one line to stdout, prefixed with the participant's name, for example `alice: would have sent to bob`. Logging to stdout means cram tests can capture the output directly.

**Scope:** This backend handles NetIR to OCaml translation and the logging runtime. The lexer, parser, type checker and cram tests are handled by other team members.

---

## [3] Skeleton Outline

NetIR AST → translator (`ocamlgen`) → ppxlib Parsetree → `Pprintast` → one `.ml` file per participant

### `ocamlgen.ml`: the translator, a functor

- `MkOcamlGen (Net : Ast.AST)` takes the NetIR AST module as a parameter, so the translator isn't tied to one AST implementation.
- One `*_gen` function per kind of NetIR AST node. Each one takes a NetIR node and returns the matching ppxlib Parsetree node, built with metaquot (`[%expr ...]`, `[%stri ...]`, with `[%e ...]` to insert pieces).
  - Types: `type_gen`
  - Patterns: `pattern_gen`
  - Labels: `label_gen`
  - Operators: `unop_gen` and `binop_gen`
  - Expressions: `expr_gen`
- `decl_gen` translates top-level declarations:
  - **ImportDecl:** uses the OCaml keyword `include` followed by the module name. The module name must be capitalized, since OCaml module names always start with an uppercase letter.
    - **Exporting:** `include` re-exports those definitions. Anyone who uses the generated module will also see all the functions from the included module. This differs from `open`, which only brings names into scope inside the file and doesn't re-export them.
  - **Type declarations:** become OCaml type definitions, for example `type nonrec foo = 'bar` or `type color = |`.
- `program_gen me prog` builds the full file for one participant:
  - **Header:** `let me = "alice"` binds the participant's name so `AmI` checks (`"A" = me`) compile. `let () = Backend.Dummybackend.who_i_am me` registers the name with the runtime for logging.
  - **Body:** each declaration translated by `decl_gen`, in program order.

### Communication: emitted as calls to the runtime

- `send X to Y` → `Backend.Dummybackend.send "Y" x`
- `receive T from Y` → `Backend.Dummybackend.recv "Y"`
- `choose [L] for Y` → `Backend.Dummybackend.choose "Y" "L"`
- `allow Y choice | [L] -> ...` → `match Backend.Dummybackend.recv_label "Y" with "L" -> ...`
- `AmI Y` → `"Y" = me`

### `dummybackend.ml`: the runtime (library `backend`)

- Plain OCaml with no ppxlib, because generated programs link against it.
- `who_i_am` stores the participant's name. `log` prints `name: message` to stdout.
- `send` and `choose` log and return `unit`.
- `recv` and `recv_label` log and then fail, until it's decided what they should return.
- `dummybackend.mli` exposes only what generated code calls. `log` and the `me` ref stay private.

### Testing

- OUnit tests compare `Pprintast` output against expected strings.
- The runtime is checked by hand in `utop` (the acceptance tests).

---

## [4] Ppxlib

> **Think: we are always working with NODES.**

A node is any value whose type is one of ppxlib's parse tree types:

- `core_type`
- `pattern`
- `expression`

### Nodes come from exactly 3 places

1. **The result of a quotation**
   - `[%expr ()]` is an expression
   - `[%type: unit]` is a core type
   - `[%pat? ()]` is a pattern
2. **The result of a builder**
   - `eint ~loc 3` is an expression
   - `pvar ~loc "x"` is a pattern
3. **The result of the gen functions I am creating!**
   - `type_gen t1` is a `core_type` because it's a declared return type

### When and where to use Quotations, Splice Holes, and/or Ast_builder

### Quotations

**`[%kind …]`**

**USE:** only has one shape.

A quotation allows you to type actual OCaml code.

Think: `[%expr 1 + 2]` is fixed forever, it will always generate `1 + 2`.
`[%expr [%e left] + [%e right]]` generates "something + something" where the two somethings are whatever the expression values `left` and `right` hold when the translator runs.

| You want | Write | Example |
|---|---|---|
| Type | `[%type: …]` | `[%type: int]` → the type `int` |
| Pattern | `[%pat? …]` | `[%pat? ()]` → the pattern `()` |
| Expression | `[%expr …]` | `[%expr 1 + 2]` → the expression `1 + 2` |
| Top-level item | `[%stri …]` | `[%stri let x = 1]` |

### Splice Holes

Splice holes let you drop an already built node into a quotation.

The thing inside the hole must already be a node of that kind, not a string, not an int, which is why those name literals go through a builder first before they can be spliced.

- Holes **CAN'T** and **WON'T** take raw data, so you will need to build a node, which is where `Ast_builder` comes into play.

| Hole | Accepts a … | Example |
|---|---|---|
| `[%t x]` | `core_type` | `[%type: [%t a] -> [%t b]]` |
| `[%p x]` | `pattern` | `[%pat? ([%p a], [%p b])]` |
| `[%e x]` | `expression` | `[%expr Dummybackend.send [%e destination] [%e payload]]` |

> **Note:** only whole nodes go into splice holes. You cannot put a string or int in a hole: `[%expr [%e n]]` where `n : int` is a type error.

### Ast_builder

**Builders: `Ast_builder.Default` functions**

**USE:** when the shape isn't fixed.

Ex: with `ConstructorPat` the shape is:

```ocaml
| None -> None
| Bar n -> Bar n
| Pair a b -> (a, b)
(* note: here it would not be a * b because * is used when it's a type and comma when it's data *)
```

> **Remember:** A string can't go into a hole and can't be typed into a quotation as itself, so the only way to get it into the generated tree is a builder that accepts a string!!!!

- `evar` for a name being used
- `pvar` for a name being bound
- `estring` / `pstring` for a string literal
- `Located.lident` for a constructor or type name

**This is necessary, which you can see if you look at the `ppat_construct` type signature.**

- Builders are plain functions. They take the `~loc` and data (strings, ints, lists, other nodes).
- **Return:** a node.

| Builder | Takes | Makes |
|---|---|---|
| `evar ~loc "x"` | string | Expression: the variable `x` |
| `eint ~loc 3` | int | Expression: `3` |
| `estring ~loc "hi"` | string | Expression: `"hi"` |
| `eapply ~loc f [a; b]` | expression, expression list | Expression: `f a b` |
| `pvar ~loc "x"` | string | Pattern: `x` (binds) |
| `pint ~loc 3` | int | Pattern: `3` |
| `pstring ~loc "hi"` | string | Pattern: `"hi"` |
| `ptyp_constr ~loc (Located.lident ~loc "foo") []` | ident, type list | Type: `foo` |
| `ptyp_var ~loc x` | string (`Ptyp_var of string`) | Type: a type variable such as `'a` |
| `pexp_match ~loc e cases` | expression, case list | Expression: `match e with …` |

**References:**

- Parsetree: https://ocaml.org/manual/5.5/api/compilerlibref/Parsetree.html
- Ppxlib constructors: https://ocaml.org/p/ppxlib/0.38.0/doc/src/ppxlib/ast_builder.ml.html#module-Default

### NetIR nodes and how they translate

**`VarTy of m * name` (in `typ`):**

- A variable, the type-level version: a reference to a type by name, like `foo`.
- Here I had to use a ptyp constructor: `ptyp_constr`.

**`Var of m * name` (in `expr`):**

- A reference to a variable by name.
- In `three_to_alice () := send n to Alice`, the `n` is a `Var`.
- It translates to an OCaml identifier: `evar ~loc "n"`.

**`VariantDecl` (in `decl`):** declaring a variant type, i.e. `type foo := | bar : int -> foo | …`. This is the "variant" one. And `ConstructorPat` is how you match on a variant's constructors.

### Syntax

The `expr` extension node to generate expressions:

```ocaml
let e = [%expr 1 + 1]
```

The `pat` extension node to generate patterns:

```ocaml
let p = [%pat? ("", _)]
```

The `type` extension node to generate core types:

```ocaml
let t = [%type: int -> string]
```

The `stri` extension node to generate a `structure_item`, with its `sigi` counterpart for `signature_item`:

```ocaml
let stri = [%stri let a = 1]
let sigi = [%sigi: val i : int]
```

The `str` and `sig` extension nodes to respectively generate a `structure` and `signature`.

### LOCATIONS!!!

`Located.mk` vs. `Located.lident` (which is used for constructors): they produce different things.

- **`Located.mk ~loc n`** → `string loc`: a plain identifier with a location. Right for a type name or a variable, which are single lowercase words.
- **`Located.lident ~loc n`** → `Longident.t loc`: a qualified identifier with a location, the kind that can have dots (`List.map`, `Foo.Bar`). Right for constructor names and module names, which live in that dotted namespace.

### The same correspondence at every level

- expression syntax → `Pexp_*` → `pexp_*` (e.g. `match` → `pexp_match`)
- pattern syntax → `Ppat_*` → `ppat_*` (e.g. constructor → `ppat_construct`)
- top-level syntax → `Pstr_*` → `pstr_*` (e.g. `type` → `pstr_type`)
- `core_type_desc` (`Ptyp_var`, `Ptyp_arrow`, `Ptyp_constr`) → type expressions → `type_gen`, `[%type: …]`, `[%t …]`
- `structure_item_desc` (`Pstr_value`, `Pstr_type`, `Pstr_open`) → top-level items → `decl_gen`, `[%stri …]`, `pstr_*`

---

## [5] Error Reporting

### Things I THINK the typechecker guarantees

| OCaml error | Guarantee |
|---|---|
| "Unbound value" | Every variable is bound; no free variables |
| "Unbound constructor" | Every `ConstructorPat` names a declared constructor |
| "non-exhaustive pattern" | Patterns are the right kind for their position |
| Type error | `TypeConstr` annotations are correct; types well-formed |
| "not exhaustive" | No duplicate definitions; matches exhaustive |

### Generation Time Errors

#### [1] Error One: Reserved Words

These words would generate invalid OCaml.

**Idea:** NetIR's names and OCaml keywords cannot be the same.

**OCaml keyword list:**

```ocaml
["and"; "as"; "assert"; "begin"; "class"; "constraint"; "do"; "done";
 "downto"; "else"; "end"; "exception"; "external"; "false"; "for"; "fun";
 "function"; "functor"; "if"; "in"; "include"; "inherit"; "initializer";
 "lazy"; "let"; "match"; "method"; "module"; "mutable"; "new"; "nonrec";
 "object"; "of"; "open"; "or"; "private"; "rec"; "sig"; "struct"; "then";
 "to"; "true"; "try"; "type"; "val"; "virtual"; "when"; "while"; "with"]
```

We want to always generate names that OCaml will accept, so when we generate the code we will have something like `__pirc`.

#### [2] Error Two: Capitalization Mismatches

In OCaml, constructors and modules must be capitalized, and type and value names are lowercase. NetIR does not enforce the same rules.

- Add a known tag in front of every constructor: `PIR_`
- And then lowercase `pir_` on every variable, so now every variable will be lowercase.
- Possibly add the version number, so we can see the compiler version.

**Currently:** We are not enforcing lowercase type names, which is necessary in OCaml. However, we have handled the capitalization of