## What is Typechecking?

Typechecking is how a compiler verifies that a program meets the rules of its type system. For example, if you tried to do division with 2 strings, the type checker would look at your division operation and see that the inputs you've given it don't meet the specifications of the division operation. This is analogous to calling a function with the wrong type, but this is also the mechanism by which we know that the input to the function is of the incorrect type.

Type systems are composed of type rules, which define what makes the types in your program correct. For Pirouette we are implementing a bidirectional type system

## Bidirectional Type Systems

### Context

### Synthesis/Inference
In a type rule, represented by the double right arrow. Tells us that we are trying to determine or "synthesize" what the type of an expression is.

### Checking
In a type rule, represented by the double left arrow. Tells us that we are trying to verify that an expression has a given type.

### Substitution

### Rules
Variable Rule
<img width="148" height="41" alt="image" src="https://github.com/user-attachments/assets/0472bf41-952a-479c-9346-55fb59c969cc" />
This means that given a variable x of type A, x synthesizes A

Application Rule
<img width="233" height="45" alt="image" src="https://github.com/user-attachments/assets/28625b35-d92b-4a0e-b988-fd90f96b5726" />
This means that if e1 synthesizes type A->B, and e2 checks against A, then e1 applied to e2 synthesizes type B

Lambda Abstraction Rule
<img width="175" height="41" alt="image" src="https://github.com/user-attachments/assets/0f4ee109-532f-4967-9297-3b4a1db5b43f" />
This means that if x has type A and e checks against B, then anonymous function fun x -> e checks against A->B.



## Implementation Details