# Branch Naming

Each task card should correspond to a branch.
The branch should be named `#<task-card-number> <title>`, where `<title>` is a title describing the work to be done on that branch. 
Ideally, this should be no more than 2-3 words.

Most tasks will require two branches: one branched from `dev`, containing the code, and one branched from `zola-site`, containing the documentation. 
Both should have the same name, except the one branched from `zola-site` should have the suffix `-doc`.

# Pull Requests

Before every sprint, _every_ active branch must have a pull request to `dev`. This pull request must have a comment on top linking to the `-doc` (resp., the code) version of the branch. 
If there is no such paired branch, the comment must say so and describe why.

Before every sprint in which a branch has been active _and_ before a branch can be pulled into `dev`, there must be two additional comments: one containing a [code review](Code-Review-Template), and one containing a [code review response](Code-Review-Response-Template).
Other comments (for instance, back-and-forth on how to change the code in order to be pulled into `dev`) are acceptable. 
