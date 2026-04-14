# Odoc Configuration Guide for Pirouette

## **How to Enable Odoc Generation in Dune Files**

Odoc documentation is generated automatically when you have libraries defined in your dune files. The basic library structure looks like: 
(library 
 (name my_library) 
 (public_name pirouette.my_library)) 
 
To build documentation, run the command: 
**dune build @doc**

## **How to Make Internal Libraries Visible in Generated Documentation**

By default, only libraries with a (public_name ...) field appear in the generated documentation. Internal libraries (without public_name) are excluded. 
To make internal libraries visible: 
Add a (package ...) field to the library definition:

(library
 
 (name ast_core) 

 (package pirc))  ; This makes it visible in docs

Example - Before (Not visible)

<img width="277" height="113" alt="image" src="https://github.com/user-attachments/assets/8338afbe-ada5-46fc-b9c8-fbe782733d2c" />

After - (Visible in docs)

<img width="297" height="132" alt="Screenshot 2026-02-26 231534" src="https://github.com/user-attachments/assets/3e7e98cb-2819-4f63-8a05-43ce632526cd" />

**Notice:** We didn't add a separate (package ...) field. By formatting the public_name as pirc.ast_core, we're indicating that ast_core is an internal library belonging to the pirc package. The dotted notation tells odoc "this is a sub-library of pirc" and makes it appear in the documentation hierarchy under the pirc package while maintaining its internal status.

## **Multi-Library Project Configuration**

**Note:** Our dune-project file already exists at the root of the project. This project has one package defined: pirc. 
For libraries to appear in documentation, they need to reference one of this package using the dotted notation in their public_name field: 

scheme
 
(library

 (name ast_core)
 
 (public_name pirc.ast_core)
 
 (libraries ...))

\
\
(library
 
 (name parsing)
 
 (public_name pirc.parsing)
 
 (libraries ...))
 
All libraries with public_name starting with pirc. will appear under the pirc package documentation

## **Commands to Build and View Documentation** 

**make pirc_docs**

More on these commands:
* Build documentation:
  * dune build @doc   
* View documentation:
  * open _build/default/_doc/_html/index.html   
  * Or on Linux: 
    * xdg-open _build/default/_doc/_html/index.html   
* Clean and rebuild documentation:
  * dune clean 
  * dune build @doc 
* View specific library documentation:
  * open _build/default/_doc/_html/pirouette/Ast_core/index.html 
  
### **Typical Library Dune File Structure**
(library
 
 (name ast_core) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ; Internal name
 
 (package pirouette) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ; Makes it visible in docs
 
 (modules ast_types ast_transforms)
 
 (libraries other_lib)) 


### **Libraries**
Currently, the documentation is supported by odoc version 3.1.0 and dune version 3.14.
-Odoc is determined by your opam switch. You can use command: 
opam pin add odoc <version>
 which will prevent odoc from automatically updating. We largely use basic odoc features so I imagine deprecation would be unlikely.

Here is the odoc documentation: https://ocaml.github.io/odoc/odoc/odoc_for_authors.html

-Dune version is declared in the dune-project file. Specifically, the (lang dune <version>) stanza

Here is the Dune documentation: https://dune.readthedocs.io/en/stable/
And you’ll likely find this page particularly useful: https://dune.readthedocs.io/en/stable/documentation.html

  
### **Important Notes:** 
(package pirouette) - Required to make internal libraries appear in odoc
 
(public_name ...) - Makes library installable AND visible in docs
 
No package field - Library won't appear in documentation at all
 
All libraries in the same package appear together in the generated docs 

