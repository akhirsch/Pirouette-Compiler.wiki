[STDLIB Testing: Research and Design Doc Link](https://docs.google.com/document/d/13YqMZS1_R8ONhnff1Vv0NNAYAfiQOlX8wiGiRni3Qw8/edit?usp=sharing)

NOTE: This link had editing abilities, anyone can look edit, download the document.


Branch: jackie/stdlib-testing
New task Pirouette: STDLIB Testing 

Task Specs:
Commit with the git command 
Have the dune file take the pir code and then build the ocaml code and have the test suite being run on that Ocaml code

When i run dune test, its going to read those pir file and then give the ocaml files
Add the ml files to the dune build and then an ocaml test suite for those dune files.

____________________________________________________________________________

Task Plan

**Approach 1:**

Dune generates the .ml files from .pir at build time
Those generated .ml files get compiled as a library/module
You write OUnit2 tests that call into that generated OCaml code directly

The generated .domain.ml uses Domainslib and Domain.spawn
it's a concurrent program with Alice and Bob running in separate domains. 
can't just include that as a module in an OUnit2 test suite because it spawns domains and blocks on Domain.join.
Write OUnit2 tests that:
1. Use a dune rule to run pirc on stdlib_test.pir and generate stdlib_test.domain.ml
2. Use another dune rule to compile that .ml into an .exe
3. Use another dune rule to run the .exe and capture output to .res
4. Write an OUnit2 test that reads the .res file and asserts its contents match expected output

**Approach 2:**

​​Use a dune rule to run pirc on stdlib_test.pir and generate stdlib_test.domain.ml
1. Use another dune rule to compile that .ml into an .exe
2. In stdlib_test.ml, use Unix.open_process_in to run the .exe as a subprocess and read its stdout directly into a string
3. Assert that string matches the expected output
So instead of writing to a file and reading it back, you just capture the output in memory inside the test. No .res file needed.

____________________________________________________________________________

**Questions for further understanding:**
1. This approach requires tests to be wired into the test suite via stdlib_test.ml reading the .res file rather than dune doing the diff directly?
2. Where should the dune rules that generate the .ml from .pir live?
in test/dune directly, or in a separate subdirectory like pipeline_src?
3. Should stdlib_test.pir stay in test/import_test_files/ or be moved to its own directory since it serves a different purpose than import testing?
4. Since the generated .domain.ml spawns three domains (Alice, Bob, PIRSTDLIBLOC), is the output order of print_string guaranteed, or could Alice and Bob print in any order?
5. Should stdlib_test.ml clean up the .res file after the test runs, or leave it as a build artifact?
6. How many .pir test files should there be? one per stdlib category (string functions, file functions, random, etc.) or one combined file?
7. Should the dune rules be static (hardcoded for stdlib_test.pir) or dynamic like pipeline_gen.ml which generates rules for every .pir file in a directory?

____________________________________________________________________________

**Incorrect Plan**

Original plan which is NOT CORRECT:
Follow the same pattern as pipeline_gen.ml, a 4-step dune pipeline:


Run pirc on stdlib_test.pir which generates .ml
Compile the .ml -> .exe
Run the .exe, capture stdout -> .res
Diff .res against a hand-written .ans file (expected output)
The existing stdlib_test.pir in test/import_test_files/ calls print_string from Alice and Bob, so the .ans would contain the expected printed output.
