**Github Workflows and Actions**

In github, you can set up workflows on your repository. These are scripts that you can set up to run when changes are made to the repository, for the purpose of automating continuous integration. Workflows are composed of individual scripts called actions, specified in yml files.

**Building Zola site when we push to zola-site**




**Bisect:**

The bisect report will be generated when we run tests when we commit to dev or main. So, we need to generate the report, and then commit it to the zola-site branch. For Zola to display the page correctly, we have to rename it to a markdown file and add some formatting text at the top:
+++
title = "Bisect Report"
weight = 1
+++

I do this using the bash 'cat' command.

After the report is generated, we can use the github action 'peaceiris/actions-gh-pages@v4', which commits a specified file from one branch to another. We put the entire _coverage directory into zola-site's ./content/compiler-documentation/coverage

**Test Suite:**

Currently the test suite fails because it expects no output on passing tests. We now output dots, the number of tests run, and OK if they all pass. We can just check the exit code to see if dune test was successful. $? Stores the exit code

opam exec -- dune test
if [[$? == 0]];  
then echo "All tests were passed" 
else echo $TEST_OUTPUT 
        Exit 1
fi
