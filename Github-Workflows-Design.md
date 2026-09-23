**Github Workflows and Actions**

In github, you can set up workflows on your repository. These are scripts that you can set up to run when changes are made to the repository, for the purpose of automating continuous integration. Continuous integration including any task that makes our repository easier to work with. This includes checking pushed code to see if it breaks tests or formatting conventions, and building our documentation.

Workflows are composed of individual scripts called actions, specified in yml files. A workflow is composed of "jobs". Jobs are a collection of "steps". Steps are small bash scripts in a sandbox environment. In our workflows we use ubuntu-latest for the environment. An example of some steps are: checking that the project builds, running the test suite, running bisect.

```Sometimes you will see a job that looks like this:
- name: Deploy to zola-site
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./_coverage
          publish_branch: zola-site
          destination_dir: ./content/compiler-documentation/coverage
```

This is using a github action. These are prewritten jobs which are convenient for handling some larger or more tedious tasks. For example, pushing a file that exists in one branch to another branch, an action we will use twice here.

We can configure when we want these workflows to run with the "pull_request" and "push" tags at the top, and we can specify specifically on what branches we will want to trigger them

**Building Zola site when we push to zola-site**

We want the Zola site to build when a push is made to it so the new changes reflect. This is accomplished using the github action 'shalzz/zola-deploy-action@v0.22.1'. This action allows us to run the workflow in "build only mode", which will check if the site builds correctly on a pull request, but will only push and rebuild the live site on a push

**Bisect:**

The bisect report will be generated when we run tests when we commit to dev or main. So, we need to generate the report, and then commit it to the zola-site branch. For Zola to display the page correctly, we have to rename it to a markdown file and add some formatting text at the top:


```
+++
title = "Bisect Report"
weight = 1
+++
```


I do this using the bash 'cat' command.

After the report is generated, we can use the github action 'peaceiris/actions-gh-pages@v4', which commits a specified file from one branch to another. We put the entire _coverage directory into zola-site's ./content/compiler-documentation/coverage

**Test Suite:**

Currently the test suite fails because it expects no output on passing tests. We now output dots, the number of tests run, and OK if they all pass. We can just check the exit code to see if dune test was successful. $? Stores the exit code

**Odoc documentation**

We generate odoc documentation with dune build @doc, and then move the contents of that directory into zola-site's static directory using the github action 'peaceiris/actions-gh-pages@v4' again, which commits the file to the zola-site branch. The reason we put this in static instead of content is because we want to maintain the relationship between all of the links in the html files. We would have to make modifications to every single file, making them markdown files, adding frontmatter, and updating the links between pages, and developing a way to do that is not a good use of time currently. The static directory serves the html correctly as is
