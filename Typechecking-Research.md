## What is Typechecking?

Typechecking is how a compiler verifies that a program meets the rules of its type system. For example, if you tried to do division with 2 strings, the type checker would look at your division operation and see that the inputs you've given it don't meet the specifications of the division operation. This is analogous to calling a function with the wrong type, but this is also the mechanism by which we know that the input to the function is of the incorrect type.

Type systems are composed of type rules, which define what makes the types in your program correct. For Pirouette we are implementing a bidirectional type system

Sources:

https://www.cl.cam.ac.uk/~nk480/bidir-survey.pdf 

https://sdiehl.github.io/typechecker-zoo/introduction.html

## Bidirectional Type Systems

### Synthesis/Inference
In a type rule, represented by the double right arrow. Tells us that we are trying to determine or "synthesize" what the type of an expression is.

### Checking
In a type rule, represented by the double left arrow. Tells us that we are trying to verify that an expression has a given type.

## Rules
Variable Rule
<img width="148" height="41" alt="image" src="https://github.com/user-attachments/assets/0472bf41-952a-479c-9346-55fb59c969cc" />
This means that given a variable x of type A, x synthesizes A

Application Rule
<img width="233" height="45" alt="image" src="https://github.com/user-attachments/assets/28625b35-d92b-4a0e-b988-fd90f96b5726" />
This means that if e1 synthesizes type A->B, and e2 checks against A, then e1 applied to e2 synthesizes type B

Lambda Abstraction Rule
<img width="175" height="41" alt="image" src="https://github.com/user-attachments/assets/0f4ee109-532f-4967-9297-3b4a1db5b43f" />
This means that if x has type A and e checks against B, then anonymous function fun x -> e checks against A->B.

Universal Introduction Rule
<img width="127" height="30" alt="image" src="https://github.com/user-attachments/assets/ed820ce9-4554-4274-aede-a6ee52d20de5" />
If we have an expression that checks against A, then e checks against universally quantified alpha, where for any type alpha we have type A


Universal Elimination Rule
<img width="136" height="31" alt="image" src="https://github.com/user-attachments/assets/85314d26-6153-4002-8608-bab057629167" />
If we have an expression e that synthesizes universally quantified alpha, then e can synthesize a type A, where alpha is replaced with type B

Type Annotation Rule
<img width="135" height="40" alt="image" src="https://github.com/user-attachments/assets/77f44901-5b70-4c25-837e-38211644b7d7" />
If we have e which checks against A, then (e:A) synthesizes A


### Primitive Types

Int literals
<img width="133" height="29" alt="image" src="https://github.com/user-attachments/assets/b79acc15-4936-4637-893e-c0c28a33601e" />
If we see an int like 3, we just know that it's an int

Boolean literals
<img width="137" height="45" alt="image" src="https://github.com/user-attachments/assets/6d60e14c-dd26-4875-81c9-f9e88e71e3ca" />
If we see a boolean like true, we just know that its a boolean

### Control Flow
Let Bindings
<img width="146" height="34" alt="image" src="https://github.com/user-attachments/assets/66887df7-e8ed-4928-b1fa-06e8debaddb0" />
If we have e1 which synthesizes A, variable x which has type a, and e2 which synthesizes B, then let x = e1 in e2 synthesizes B

Conditional Expressions
<img width="245" height="33" alt="image" src="https://github.com/user-attachments/assets/1c78ed38-08de-4219-b31d-9fba4c10d9de" />
If we have e1 which checks against bool, e2 which synthesizes A, and e3 which checks against A, then 'if e1 then e2 else e3' synthesizes A, meaning e2 and e3, the branches of the conditional have to be the same. Since we synthesize e2 to be type A, we only have to check e3 against A because we know it must be A for the branch to be valid

### Binary Operations

Arithmetic operations
<img width="136" height="33" alt="image" src="https://github.com/user-attachments/assets/39aad0a1-a559-4b36-a9f3-5906830c77cc" />
Given you have e1 and e2 which both check against int (or any other number representing type), e1 operation e2 synthesizes int (or another number representing type)

Boolean Operations
<img width="145" height="34" alt="image" src="https://github.com/user-attachments/assets/9d6c7c19-7c81-48b0-8bd6-db29712bc32d" />
If you have e1 and e2 with both check against bool, then e1 operation e2 synthesizes bool. (operation in this case would be and/or)

Comparison Operations
<img width="125" height="32" alt="image" src="https://github.com/user-attachments/assets/6d188bdd-8f5b-4314-91ee-3008afdd4029" />
If you have e1 and e2 which check against int (or any other number representing type), e1 operation e2 synthesizes bool. (Operation in this case would be less than, greater than, etc.).

Equality Operator
<img width="116" height="33" alt="image" src="https://github.com/user-attachments/assets/f1d11351-7431-407d-859a-258581dc846f" />
If you have e1 which synthesizes A, and e2 which checks against A, then e1 = e2 synthesizes a bool. We check e2 because we already know the type of e1 and want to verify that they are the same

### Other Rules

Mode Switch
<img width="105" height="29" alt="image" src="https://github.com/user-attachments/assets/a6de573f-459c-4fec-a51d-22631551a14a" />
If we have e which synthesizes A, then e checks against A. This highlights that while checking and synthesizing both tell you that an expression has a type, what direction we choose depends on the information we know. If we want e to be a specific type, we check that e is that type. If we need to know what type e is, then we infer.

Application with arrow types
<img width="177" height="32" alt="image" src="https://github.com/user-attachments/assets/ae45de47-9b72-4fa7-ae2d-31ad450f14eb" />
If we have e2 which checks against A, then A->B applied to e2 synthesizes B.

Pattern Matching
<img width="225" height="38" alt="image" src="https://github.com/user-attachments/assets/ca6dbd0c-85d2-4ea4-bf0b-42636d9f9889" />
If we have expression e which synthesizes type T, each pattern checks against T and outputs delta i, ei synthesizes A and each A = Ai, then each pattern pi which synthesizes expression ei synthesizes A.
