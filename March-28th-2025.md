Alex’s progress:
- Completely done with codegen testing. Msg_intf, emit_core, toplevel_shm, all have full unit testing with 100% coverage checked with Bisect.

Ethan’s progress:
- Started working on the parser file. 
- Need to write a new lexer instead of just adding new things. 
- Need to also figure out the conflicts and bugs.

Julia and Claire’s progress:
- Made 4 test cases for the DOT graph using pirouette code
- Currently writing the DOT unit tests 
- Was struggling to find some types for some of the functions, but knows how to track it now

Scrum discussion:
#17 needs to have its description and its tests updated, then we can close it.

Tasks:

Ethan: Continue to work on the previous tasks

Claire and Julia: Continue to work on the previous tasks

Alex: Add a variant type into Pirouette, to eventually replace TProd and TSum. Hint: start with the AST. 
Suggested order of implementation: Put it in AST, then type check it, then compile it, then put it in the parser.
