The project has two main branches:

* the *main* branch that contains publishable versions of the app
* the *dev* branch that is the working branch to add features in code

As a contributor, the recommended way to add code in project is to create a branch on the latest commit of the *dev* branch with a name that begins with "*feature/*". When the feature is fully developped, a merge (after a Pull Request ideally) can be done into the *dev* branch.

Ex :

```mermaid
 gitGraph
       commit
       commit
       branch dev
       commit
       commit
       commit
       branch feature/idea1
       commit
       
       checkout dev
       commit
       merge feature/idea1 tag: "PR"

```
