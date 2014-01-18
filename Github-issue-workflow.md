OpenTX is an open source project with many contributors. By using a common and understandable workflow, we can work together without getting in the way of each other. Luckily GitHub provides us with good tools that makes this easy and enjoyable.

## Workflow

As the name implies, GitHub uses the git revision control system. Git is a more advanced system than e.g. SourceSafe or Subversion and is well suited to distributed collaborations like OpenTX. Git can be used to support many different models for working together. The model used by OpenTX is to have a remote master repository, which is hosted on GitHub, and do the work in local repositories.

The next branch in the master repository holds the unstable development versions of both OpenTX and OpenTX Companion. The software in next should always build and run, but may be more or less functional.
 
**DO NOT push code directly to next**  
**DO NOT work in the next branch.**  
  
It is a very bad idea to use development versions of OpenTX software for real life use. Your plane will crash and burn. Your pet will get hurt. You have been warned.

* Each committer starts by creating a local version of the master repository.
* New ideas as well as bug reports are called **issues**. Before any work is started there must be an issue in the **issue list** of OpenTX. The issue list is hosted on the web by GitHub. The issue is used to discuss the problem/idea with others and report back progress. Easch issue has a unique OpenTX **issue number**.
* When a commiter decides to start work on resolving an issue in the project, he first assigns himself to the issue.
* He then creates an issue branch in the remote master repository by branching the branch called **next**. The new branch should be called something like **committergitname/name_of_the_isue_123** (if 123 is the issue number)
* The next step is to fetch the new branch to the local repository.
* Changes are made and tested within the branch in the local repository.
* When the changes are done, the next brach is pulled down from the remote repository and if there are any conflicts these are resolved.
* The last commit message should read **Fixed #123** (if 123 is the issue number).
* The branch is pushed back up to the remote repository.
* The committer creates a "pull request" on the branch. The easiest way of doing this is to use the GitHub web interface. The request must be made towards **next**, not **master**, which is the default.
* When the change is accepted by one of the administrators, it is merged into the next branch. 
* The administrator removes the issue branch from the remote repository.
* The administrator closes the issue in the issue list. 

The git command line interface is a complete mess. Using a graphical client is a must.  
Good client alternatives are smartgit/hg on Linux/Windows and [SourceTree](www.sourcetreeapp.com) on Windows/OSX.