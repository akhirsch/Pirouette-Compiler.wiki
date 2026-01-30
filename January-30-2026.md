Jackie - 
Add to the wiki, questions about typing, ask those, and create a document so that when other people have questions about the typing system, they can refer to that. Add foreign types to the typing system  

 
Ocaml – lex: 
Reads in the lexer file  
And creates its own functions  
The lexer file is compiled into ocaml code, and that contains a lot of helper functions. 
OCAML LEX is the tool 

Owen: look at the http and add comments, add tests, if there are no tests then try to add them if you don’t know how to then add it to an issue to the git hum 

Julia/Sam: made progress, you can have multiple constructors and multiple arguments  
Added to DOT, parser, ast_core,  
Need to verify that dot does what  
Then doing pprint and json 
Then to typing 
The original syntax was to have arrows between them, the arrows recognize them as function types, so we did commas between them 

Type -> type 
But arrow can appear in types 
Push Push conflict* : so its resolving this arbitrarily  
Fix: will have to go in and make the syntax non ambiguous TBD , requires a change in the grammar  
Ex: if you try to create a variant type with a constructor that takes in multiple arguments it says it is trying to take in a function which is not what we want  

Type checker: Unification algo, unification methodology  
- beautiful, efficient, and correct  

Sean: keep working on the linter issue 