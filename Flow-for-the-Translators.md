The following instructions describe how to set up an environment on a Windows platform in order to translate Companion.

Note: You might want to also refer to the more general git usage guide: https://github.com/opentx/opentx/wiki/OpenTX-Git-Development-Workflow
And the build instructions to test your changes: https://github.com/opentx/opentx/wiki/Compiling-OpenTx

# How to setup a Git flow

## Installation of Git tools.
If you already know Git and all its related actions, you may skip this section.

The first step is to install SourceTree in order to _clone/branch/commit/etc..._ your modifications.
This Git GUI is available for MAC and WINDOWS users: [Download SourceTree](https://www.sourcetreeapp.com/)

You must be register on GitHub to be able to commit your work: https://github.com

## Cloning OpenTX
Follow the steps below:
1. Click on the _Clone/New_ button.
1. Select the Git project: https://github.com/opentx/opentx
1. Select the destination folder (about 220MB).
1. Give a bookmark name. In this example **OpenTX**
1. Launch the cloning procedure.

![How to Clone](media/translator/translator02.png)

If everything went fine, you should get this screen.
![Cloning result](media/translator/translator03.png)

## Creating your branch
First step is to ensure that your local copy is up-to-date. Pull all modifications from Git:

![Cloning result](media/translator/translator04.png)

Then, checkout the `next` branch (shortcut `Shift+Ctrl+U`):

![Cloning result](media/translator/translator05.png)

1. Select `origin/next`.
1. Click on the `OK` button.

![Cloning result](media/translator/translator06.png)

Now, the following rules must be observed to commit in the OpenTX project.
1. Create a branch.
1. When the modifications are done, push your _branch_ in GitHub.
1. Create a pull request on GitHub. This last step will run some checkers (in order to verify nothing is broken), then a developer will accept the modifications request.

To create the _branch_, you must click on the `Branch` button (shortcut `Shift+Ctrl+B`):

![Cloning result](media/translator/translator07.png)

The rule is _[Git Name]/[Issue]_.

My registered Git name is **LapinFou** and I'm working on the French translation, so my branch will be:
```
LapinFou/translation_fr
```
![Cloning result](media/translator/translator08.png)

From this point, be sure to work in your local branch. SourceTree will give you the confirmation:

![Cloning result](media/translator/translator09.png)

From now, all the modifications you are doing can be safely `Commit` and `Push` in GitHub.
This can be handy if you are working from 2 places (at work during your break and at home).

# Updating translation

First be sure to have all the steps below checked:

- [ ] Registered on GitHub.
- [ ] Checked out the `next` branch.
- [ ] Created your own branch.

## Installation of Qt Linguist
The most complex part is done.

Before translating, you need to download Qt Linguist.

A standalone 5.7.1 version is available here:
[Qt Linguist tool for translators](http://www.open-tx.org/2017/03/24/QtLinguist-download)

Unzip the archive where you want.

In my case I installed it in the folder _C:\Program Files (x86)\Qt Linguist_ and associated `.ts` files with Qt Linguist.


## Generating an up-to-date **.ts** file

The 1st step is to update the `.ts` file using the **lupdate.exe** command. You must open a Windows command shell (shortcut `Win+R`, then type `cmd`).

The command is:
```bat
</path/to/QtLinguist>lupdate.exe </path/to/code> -no-obsolete -ts </path/to/file.ts>
```

In my case (French translation), it will be:
```bat
"C:\Program Files (x86)\Qt Linguist\lupdate.exe" C:\Users\scharpen\Documents\github\opentx -no-obsolete -ts C:\Users\scharpen\Documents\github\opentx\companion\src\translations\companion_fr.ts
```

**companion_fr.ts** must be replaced with the language you want translate:

File Name | Language
-------------------- |:----------:|
companion_cs.ts | Czech
companion_de.ts | German
companion_es.ts | Spanish
companion_fi.ts | Finnish
companion_fr.ts | French
companion_he.ts | Hebrew
companion_it.ts | Italian
companion_nl.ts | Dutch
companion_pl.ts | Polish
companion_pt.ts | Portuguese
companion_ru.ts | Russian
companion_sv.ts | Swedish
companion_zh_CN.ts | Chinese

In order to automate the translation process, you can create a `.bat` file.

In my case, I created a **UpdateTs.bat** batch file which included the full command:
```bat
"C:\Program Files (x86)\Qt Linguist\lupdate.exe" C:\Users\scharpen\Documents\github\opentx -no-obsolete -ts C:\Users\scharpen\Documents\github\opentx\companion\src\translations\companion_fr.ts
pause
```

Note the `pause` command. If you double-click on the **UpdateTs.bat** file, the Windows command line will open and stay open until you hit a key.
If you don't add the `pause` command, the windows will close right after being executed.

## Using Qt Linguist

The updated `.ts` file can now be modified. Its path is:
```bat
</path/to/opentx/branch>\companion\src\translations
```

![Cloning result](media/translator/translator10.png)

Opened the `.ts` file corresponding to the language you wish to translate.

Here is a quick overview of Qt Linguist:
1. Buttons to navigate through the fields which must be translated.
1. The current string to translate.
1. The source string (always in English).
1. Sometimes, the developers can add a comment to warn the translator. It can be for special string which are used in Companion and the radio firmware itself. It can also be used to explain the context where this string is used.
1. Qt Linguist can propose a translation based on the strings already translated.

![Cloning result](media/translator/translator11.png)

The nice thing about Qt Linguist is that it will display the Companion's windows on the top right window. Very useful for the translator to understand the context of the translation.

Basic explanation how Qt Linguist does work:

![Cloning result](media/translator/translator12.png)

Red → Used to move to the previous/next item.

Green → Used to move to the previous/next **unfinished** item. "_Unfinished_" means "_not translated_" or "_translated_, but not _validated_".

Blue → **Validate** the translation, then move to the next **unfinished** item.


When the translation job is done, then you should get something like that:

![Cloning result](media/translator/translator13.png)

**Note:** the item can be sometimes highlighted in orange. This is probably because the translated string doesn't have the same end punctuation. Check if it is correct or not.

# Pushing your modifications

## Commit and Push

With _SourceTree_, you must **commit** yours modifications in your local branch, then **push** your _branch_ in GitHub.
1. Be sure to select the right project.
1. Click on _File Status_. 
1. The list of the modified files will be displayed.

![Cloning result](media/translator/translator14.png)

1. Selected the modified files you want to _commit_, then click on `Stage Selected`. At this point you are creating a list of files you want to commit. In the blue rectangle, you can selected the desired filter to help you in this process (useful to display _Untracked_ files). By default, only the _Modified_ filter is active.
1. This is the list of files you want to commit. 
1. Enter a meaningful explanation of the job you have done.
1. Click on this button to `Commit` yours modifications.

![Cloning result](media/translator/translator15.png)

Click on the `Push` button. A windows will show up.

Tick the case shown by the red arrow.

![Cloning result](media/translator/translator16.png)

1. _SourceTree_ will fill-up the required field for you.
1. Click on the `Push` button.

![Cloning result](media/translator/translator17.png)

You should get this result:

![Cloning result](media/translator/translator18.png)

## Create a pull request on GitHub

Now go on the OpenTX GitHub https://github.com/opentx/opentx/

You should see something similar to the image below. Click on the `Compare & pull request` button.

![Cloning result](media/translator/translator19.png)

1. Check the title of your _Pull Request_.
1. Leave a comment.
1. You can check the differences between the original version and your version.
1. Click on the `Create pull request` button.

![Cloning result](media/translator/translator20.png)

Now, your are done. automate checkers will verify than your modifications can be merged with the `next` branch. The final step is done by a developer. Only the developer can accept and merge your modifications.

# Thanks!

The OpenTX team thank you for your translation. 

