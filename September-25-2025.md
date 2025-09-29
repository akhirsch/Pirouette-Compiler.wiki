
Task: add the function applications to the net ir parser, find out how the parser works 
* Read on how the parser works  

 

Tasks: create a standard library for coreo 
* One small addition to the complier  
* Choreographic program  
* Need to add a file to every choreographic program  

For now just one  
* stdlib.pir  
* Contain all the standard library code 
* After parsing the standard library file should get added to every single program 

Helps us get away with stuff that is part of the language without it actually being part of the language  

idea: when you are compiling the compiler i would have it parse and type check the standard library so you can add and check the standard library tree with out having to type check every situation 
* add source code directly after parsing  
* v0.0.1 and test to see if you can see the version number in an empty pir file  
* Have a pir file that declares print  
* test print version number without declaring it  
* have it work and print the version number  

Whole point of stdlib is to centralize the implementation in one place to print  

*Version number of type string = 0.0.1 

This is how we are testing adding the standard lib to every file   
* Adding two AST together 

Idea: we want any agent to be able to use print, we have to declare the coreo type what is the coreo type of every agent, we dont have that right now. Think what is the foreign decl for everyone not just one person  

Next: 
* Printing file io -> available at every node if this is possible 
* If not possible add to a particular node and we can further discuss  
* Is this a change we want to make for every foreign function in our code 
* Then we can clean up any other test files that have the foreign function  

 

Update:  

Julia: Made progress on the varient types  
* Fixed the merge conflicts  
* Added variants and constructors to the net part of jasonify  
* When we went to test the test relies on pretty print  
* Now adding variants and constructors on pp 

* Now there is a bug with emit core  

Julia: going through making change to fix bugs  

 

Notes for future: 

* Pptest and jasonify increase together because they interact with each other  
* Dont remove the mult/plus yet until  
* Remove plus 
* We can define plus using varients 
* Add everything and then remove plus/mult 
* removing plus will probably require different tests  

