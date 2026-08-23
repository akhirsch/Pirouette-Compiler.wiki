## March 7, 2025
### Agenda & Action Items

#### Alex
- **Task:** Finish backend testing  
- **Estimates:**
  - **Early:** 3/14/25
  - **Late:** 3/28/25

#### Claire and Julia
- **Tasks:**
  - Ask questions for help in matrix
  - Skip testing the parser
  - Move onto core_test

#### Ethan
- **Tasks:**
  - Work on debugging the parser
  - Work on the grammar and parse trees

#### Mentorship
- **Notes:**
  - Mentorship for Alex and Ethan is challenging.
  - Contact Andrew and Luke for help on soft skills.
  - Power dynamics can be hard to overcome in mentoring.

#### Cards in Testing
- **Requirements:**
  - Each card should include a test in its description.
  - Include a sprint tag for next semester.

## March 14, 2025

Alex progress report:
Message interface testing is completely done, 100% on bisect
Now moved on to testing emit core:
-using helpers from type checker and msg interface
-currently 35 tests, 48% on bisect
-local p expressions are close, loc expressions are in progress
Timeline: done with emit core by the next time we meet
Likes tasks this semester, helpful for ocaml and the compiler!


Claire and Julia progress report:
Ast core local and ast core testing is completely done, 100% on bisect
Now moving on to testing ast utils:
-locs seems the simplest, trying to understand what is going on with these
-likely gets information on location in file
-start with the stuff that doesn't have net, need to build 
-need to build the AST very mechanically, not look at it as a program, just as a data type
Remember, ASTs are just a tree
Be careful with whitespace in particular when building the ASTs


Dot Discussion:
Dot is effectively generating a more complicated string, it adds information about what is a node and where the connections need to be drawn
Comparing trees can happen visually
Dot will be similar to testing to pretty printer
Alex looked at dot, we can only run pretty printer and jsonify right now, the dot generator was deleted=
Alex is going to restore this


<img width="441" alt="Dot example" src="https://github.com/user-attachments/assets/bd03c195-5b43-4566-b584-c43ce02419a8" />


Each node has a name and taking the AST, makes labels and puts them with the nodes created, default is unit, you can have arbitrarily many 
branches off of each node
Dot structure and AST structure are very similar
Pirouette code -> AST -> dot
When testing, it is good to test the string in the output file and compare it to something else


Dot resources:

https://graphviz.org/

https://graphviz.org/doc/info/lang.html




Scrum discussion:
Branch names are associated with requirements typically and include their writer's names
We can push to dev as tasks are completed and then continue to work in the same branch until the requirement is done


Ethan progress report:
Fixed parser error and added a new error message, then did more testing for that error
Created a new test and tested the new parser code with a pirouette if statements, correct errors were generated
New message- "Check syntax and verify all elements are present"
Must go based on the grammar when parsing, 'if' is a function application so 'then' would not be valid to follow, this means the error message should appear at the 'then' since this is where incorrect code begins
Now moving forward to writing NetIR parser:
-want to write NetIRs as text files and parse them in
-this will be helpful for testing and research in the future
-write in the same files as the current code but add a new lever and parser declaration in those files


Going forward:
This coming week is break 
Take rest and don't burnout
Don't plan to work over break, but do plan to complete assigned work before the Friday meeting (2 weeks from today)

Alex: Testing
Claire and Julia: Testing ast utils
Ethan: Write a Parser for NetIR

## March 28, 2025

### Progress:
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

### Scrum discussion:
#17 needs to have its description and its tests updated, then we can close it.

### Tasks:
Ethan: Continue to work on the previous tasks

Claire and Julia: Continue to work on the previous tasks

Alex: Add a variant type into Pirouette, to eventually replace TProd and TSum. Hint: start with the AST. 
Suggested order of implementation: Put it in AST, then type check it, then compile it, then put it in the parser.

## April 4, 2025

### Scrum Board
* andrew assigns requirements, we break down into task cards
* break up variants task card into multiple #109
* make requirement card titles be more descriptive, put why in description

process polymorphism: generalize functions, parameterize
to add syntax, change grammar, then change parser, change ast, change corresponding thing in net ir, change epp, type checker should be correct

* add process polymorphism task cards eventually

* add a comment to cards as to why they are continuing to next sprint


### Money!
* research experience over the summer if wanted

### Tasks

#### Claire and Julia
* start unit test for floats


#### Alex
* split up variant card
* add testing strategies to planned cards

#### Ethan
* comment on cards for why continuing into next sprint
* continue tests

## April 11th, 2025

### Alex
- Added Variant types
- Started updating `AST_utils`
- Currently updating DOT
- Create code generation card

### Ethan
- Covered Grammar
- Every token gets tested in parser
- Used parser to check pretty print for `net`
- After testing parser, will help Alex with Variant

### Julia and Claire
- Placement on the page doesn't matter, only edges in relation to AST
- Found bug with dot (`neg` op)
- Should change `not` (from `!` to `not`)
- Should change unit type `()` to `unit`
- Change dot symbols to match language syntax
- `FunDef` is an expression
- `Sum` uses `left` and `right`
- `Prod` uses `fst` and `snd`
- Choose one of: testing dot vs. testing floats



## April 25, 2025

### Alex
- Make a checklist in the Variant Documentation to show the progress of how far into the implementation plan was completed for adding variant type.
- Finished adding variant types into the lexer and parser, and finished testing the DOT generator (for adding variant type into it)


### Ethan 
- Finished implementing to make the dune to be automatically generated for HTTP.  
- Finished fixing the http backend, and is now able to send and receive in 2 separate processes. 
- Finished the net parser and the net pretty printer testing.


### Claire
- Currently still working on the test cases for `dot_ast`. 
- Added pattern matching test cases for the `dot_ast`, and made several examples to be added to the repository. 
- Bisect currently at 65% for `dot_ast` testing.
- Was unsure about how to specify local or choreo for some of the types. 

### Julia
- Added the `ast_core` tests for floats, and it all passed.
- Had an issue: type checker currently only works for integer, had syntax design questions about float operators in the type checker.
- Solution: Add the float operators into the type checker.

