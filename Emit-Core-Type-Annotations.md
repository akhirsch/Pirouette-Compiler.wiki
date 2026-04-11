## **Owen Cavanaugh & Sean Gaygen**
## **Emit Core Research & Design**

# Emit Core Introduction
Emit Core (emit_core.ml) is in the code generation part of the compiler pipeline. Emit Core takes
in a Pirouette AST Nodes and returns OCaml Parsetree Nodes, which can be compiled into
OCaml programs

**Parsetree** is OCaml's internal representation of source code after parsing but before type
checking. When the OCaml compiler reads source code, it produces a Parsetree. We use Ppxlib
to construct these same Parsetree nodes directly from Pirouette IR.
One type of AST Node that is parsed in Emit Core is a Foreign Declaration, a part of the Foreign
Function Interface, which in Pirouette allows us to bind native OCaml functions to a Pirouette
function

# Emit Core’s Original Design

The way that we were generating Parsetree Nodes for foreign declarations was incorrect. Our
current tests expect a minimal implementation of this feature.

Ex: Binding Lib.simple_function to my_func yields:
fun arg -> Lib.simple_function arg
The implementation in Emit Core included a type annotation when generating this output. So the
actual output would be:
fun:(unit) arg -> Lib.simple_function arg

While this wasn’t what we were expecting, this is actually ok since we are giving OCaml extra
type information for compiling this Parsetree, increasing our type security.
The next section will detail how these type signatures were poorly implemented. In the end, we
decided that for the current state of the project, we should maintain the minimal approach and
leave out type signatures (as OCaml can still infer the type of these expressions) and change the
implementation to match the tests. However, we started by trying to improve how the type
signatures were implemented

# Initial Approach

The issue is in the function find_type_sig, which takes in a net type and converts it into a
string via pattern matching. With this implementation, the type isn’t known until runtime,
whereas if we represented these type signatures with actual types, we would still have compile
time type security

Our initial goal is to change the return value of the pattern matching from strings to actual types.
These will be represented as Ppxlib core types
Ppxlib is a metaprogramming library which can generate AST nodes and parsetree expressions,
with the types of their expressions known at compile time.
We can use metaquotations such as [%expr some expression] which will generate an OCaml
expression, which will be interpreted as literal OCaml, not a value. Inside of an expression, we
can use [%e some expression], an antiquotation which will evaluate to a value that goes inside of
the expression

For typing, we used [%type: type] and [%t expression that evaluates to a type]
We had converted almost every type string to Ppxlib core types before we realized what our final
design should be

# Our Final Design

What we realized is that code emission comes after type checking in the compiler pipeline. We
were under the impression that we needed these type signatures for Pirouette, when in reality,
these were optional type signatures for the OCaml compiler.
Therefore, our solution was to remove the type annotations from foreign declarations in emit
core. This stays true to the initial, minimal design that was outlined in our tests, and code
emission remains functional. All failing foreign function interface tests now pass

# Future Implementations

While this was our solution which works for the current needs of the project, eventually as the
compiler becomes more robust, we will want real type annotations for our foreign declarations.
When this is the case, the design described in our initial approach will be the correct one, and our
testing suite will have to be updated to reflect the inclusion of type signatures