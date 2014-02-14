**##OpenTX and OpenTX Companion gtihub +git using tutorial step by step.**

When you are try to help with translation for both program you are facing into the darkness of git... 
Let me help you a little – I am not guru of git however I I manage to make pl translation without big mistakes and interference of other developers work. Let's start:

***

The things you must **NEVER** do : 

* use **push git command** when you have branch MASTER active
* use **push git command** when you have branch NEXT active

***
The things which are recommended or "must do" :

* use **branch git command** before any push to the server.
* if you are lost in your work save your changed files somewhere away from git tree. Then delete all
 inside your git tree and start from the beginning - this will save your time.
* To change active branch you use: `git checkout BRANCH_NAME`

***


All information in this tutorial are based on Linux ruled Computer which I am using. 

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


 `git checkout -b next origin/next`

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

 'git commit -m "Comment to translation"'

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















 


