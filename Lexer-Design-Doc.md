# Why a lexer?
The purpose of a lexer is to turn the source code of a program (in this case a NetIR program) from a sequence of characters into a sequence of tokens. These tokens contain meaning when grouped together which can then be used by a parser (see the parser design doc) to be turned into an AST.

# How are we doing it?
We will be using the [ocamllex](https://ocaml.org/manual/5.5/lexyacc.html#s:ocamllex-overview) lexer generator tool. This is an OCaml tool that takes in regular expressions that describe the tokens of a language, and outputs a lexer written in OCaml.

# Why Ocamllex?
Ocamllex is the standard for OCaml lexer generation, and we were told to use it for Pirouette.