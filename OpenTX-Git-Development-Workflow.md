**OpenTX Git development workflow guide**

## Working with Git
When you want to help out with coding for the OpenTX project you will
have to deal with the git source control system. If you are not familiar with programming, you can see git as a kind of
database for source code. Each time a source file is changed, it is entered into the database and
used to build the programs. The old versions of the file are however kept intact and can be
retrieved again. Git is the mechanism that makes it possible to work together on the projects
without risking the integrity of the project each time a member changes a file.  

### Git forks
In Git lingo, a **fork** is simply a duplicate copy of a repository (project). When you create a fork you're making 
your very own copy of the entire project, to which you can do anything you want, unlike the main repository 
to which you would not have write access. Github makes it very easy to create a fork, 
and keep a link to the original repository it was created from to allow submitting work to it easily.  
On OpenTX we recommend new and/or inexperienced developers to initially create their own fork to work in. 
Eventually once they get used to the process and our coding conventions we will give them write access 
to the main repository.

### Git Branches  
It is possible to have many parallel development activities going on in the same project by using
git branches. You can see the branches as separate copies of all the documents in the project.  
When you work on a change, you should do so in a private branch which you create before you start
changing things. A document may be changed at the same time in two branches and at a later point be
combined again.   
Combining branches is called **merging** and is a very common git procedure.  
When you work with git, you change your files on your local machine and store them in your local git
repository. Saving a file to your local repository is called **committing**.  
When you are done you can upload your committed files to the common git server. This is done by
**pushing** the files to the server. You keep committing and pushing until all the work is completed.
You then make a request for your working branch to be merged into the next branch. This is called making 
a **pull request**.

The two most important branches in OpenTX are the `master` branch and the `next` branch.  
The `master` branch holds the current major release version, and will typically only receive bugfixes 
and minor changes. The `next` branch is the work in progress for the next upcoming major release, and 
is the "bleeding edge" of the development tree.  
After a new major release the focus is initially on the `master` branch to fix bugs and finish implementing
new features that had been planned for that release. When that gets sufficiently "stable" i.e. there is not 
much more to do the `next` branch will be split from the current status, the `master` branch will be switched to 
"maintenance" status i.e. no more features, only bugfixes, and development focus will move onto `next`.  
When you want to do changes it is important to talk with the developers first and describe your intentions to 
know which of the branches they should target.  
After the split any changes made in `master` that are to live on in future versions need to also be manually 
applied to `next`. This may be a straightforward process of doing the exact same changes in case the affected 
functionality is still identical in both branches, referred to as a **cherry-pick** in git, or involve major recoding 
work in case there have already been changes in the underlying functions.  
In a similar way, some work done in `next` may be **back-ported** into `master` if it is deemed to be important.  

## Summary:

- You will start by creating your own **fork** of OpenTX on Github
- You will **clone** that fork into a local repository on your own computer using a Git client
- You will add the main OpenTX repository as a second **remote** for your local repository

When you want to work on a particular thing:
- You will **checkout** either the `master` or `next` branch depending on what your work should be based on 
following discussion with the OpenTX developers
- You will **pull** the current status of OpenTX's branch into yours to start from where things are standing in the main project
- You will create a **branch** in your local repository, based on the checked out branch
- You will code your feature/change, possibly in several steps, **committing** your work to your branch regularly
- You will **push** the new commits from your local repository to your Github fork online regularly
- Once you are finished with your work, you will open a **pull request** between your branch and the branch it was 
based on in the main OpenTX repo
- You will get comments, advice, requests about your work, which may require you to code/commit/push changes, which will 
automatically update the existing pull request
- When the OpenTX developers are happy with your work they will **merge** the pull request, thereby including your work 
into the main codebase
- Time to party!

__________________ **TODO**  _____________________________

##Step by step
*  Create directory when you are planning to keep your files from git : 
name it as you want I named it:opentx_git

 `mkdir opentx_git`

*  Change to that directory

 `cd opentx_git`

* Now making our private copy of program :

 `git clone https://driver33@github.com/opentx/opentx.git`

Now we have copy of Master branch.

* But we need to get NEXT branch as well.
In my opinion the easiest way to do this is following command :

 `cd opentx ; git checkout -b next origin/next`

This command creates branch NEXT in our computer and “connect” it to ORIGIN/NEXT from github, gets all files and switch(_checkout_) to it. Now our active local branch is _NEXT_

_Always_ use command : `git branch` to check in which branch you are working on at the moment.

For now its all in console, leave it for a moment


***


Now we have to create our own translation branch in github OpenTX TREE :
firs open https://github.com/opentx/opentx
This will show you MASTER branch.
![](http://www.open-tx.org/assets/images/master_branch.png)


We must change it to NEXT branch then create our own branch for translation
![](http://www.open-tx.org/assets/images/master_branch.png)

For this tutorial I will create testing branch : driver33/PL_Transaltion_wiki
You shall create branch : YOUR_NICKNAME/(LANGNAME_Translation)
I think its good idea to keep easy to recognize branch name.
![](http://www.open-tx.org/assets/images/master_branch.png)


Check screens :
(no screen for now will add later)
![](http://www.open-tx.org/assets/images/master_branch.png)
Now get back to the console.

* We do as we did for next branch, create local branch, pull data and checkout for it. 

 `git checkout -b driver33/PL_Translation_Wiki origin/driver33/PL_Translation_Wiki`
 
 of course you use your own branch name.

And now we are ready to make necessary changes in file to create/fix our translations.

***
**Preparation for the translation : **

There are 3 files you in your concern : 
For Firware 
* radio/src/translations/XX.h.txt
 this file consists all texts shown on radio screen 
* radio/src/translations/tts_XX.cpp
 this file is for grammar for system voices for example for telemetry. You have to know how to make program in C to change this file. 
For Companion:
* companion/src/translations/comapnion_XX.ts
 this file contains all texts used in OpenTx Companion
XX- is your language 2 letters shortage.

I personally make another copy of the whole git directory to other place to make necessary changes, compilations, tests and so on.

For _radio/src/translations/XX.h.txt_ you don’t need to do any action just get any editor you want then translate. The only you must be careful of is line looks like this : 
_#define LEN_XXXXXXX               "\006"_
This means that text below :
_#define XXXXXX               "123456"_
must be exact 6 character no less no more, if your translation is shorter add SPACEs.
When you make your translation to test it compile SIMU as is described in _How to compile opentx_ 


For companion/src/translations/comapnion_XX.ts you have to recreate your translation file - just 4 easy steps (I assume you are in in your copy of git directory):

`cd companion`

`mkdir build`

`cd build`

`cmake ../src`

`make translations`

This will rebuild translation based on the current source files. After this operation just open file : 
_companion/src/translation/comapnion_XX.ts_ with program named *QTLinguist* - it will help you to make translation very much.


***
 
**After translation **

When you think your translation is ready to work and to be added to the branch you have to do a few steps to add this to the sources in the github :

* Copy your translated files to the directory when your main copy of git is.
* Change to your git directory
* Check if you are in the correct branch : 

`git branch` - active branch is marked by *.
you have to be in your translation branch - remember about that !

add changed files to git : 

 `git add comapnion/src/translation/comapnion_XX.ts`

 `git add radio/src/translations/comapnion_XX.ts`


commit changes :

 `git commit -m "Comment to translation"`

push changes to server:

 `git push`

That is the and of console work - now go to https://github.com/opentx/opentx,
select your branch the press _compare & pull request_.
Then system is trying to make merge to _MASTER_  - **NEVER DO THIS**.
Press `EDIT` then select _NEXT_ branch
Write comment and press _Pull Request_ in comment leave one of the two words:
_Delete_ or _Don't DELETE_ - in my opinion DELETE gives you a little more work when you want to translate changes however creates much less trouble - no problems with conflicts and so on.

After you choose delete wail till you receive information that your branch is merged to the next.
use :

 `git checkout next`

 `git branch -d driver33/PL_Translation_Wiki`

 `git pull`

and that's the end of the story.















 


