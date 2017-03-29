**/\_\\ WORK IN PROGRESS /\_\\**

The following instructions describe how to set up an environment in order to translate Companion.

# How to setup a Git flow

## On Mac & Windows
### Installation of Git tools.
If you already know Git and all its related actions, you may skip this section.

The first step is to install SourceTree in order to clone/branch/commit/etc... your modifications.
This Git GUI is available for MAC et WINDOWS users: [Download SourceTree](https://www.sourcetreeapp.com/)

https://github.com/opentx/opentx.git

You must be register on GitHub to be able to commit your work: https://github.com

### Cloning OpenTX
Follow the steps below:
1. Clic on the _Clone/New_ button.
2. Select the Git project: https://github.com/opentx/opentx
3. Select the destination folder (about 220Mo).
4. Give a bookmark name. In this example **OpenTX**
5. Launch the clongin procedure.

![How to Clone](media/translator/translator02.png)

If everthing went fine, you should get this screen.
![Cloning result](media/translator/translator03.png)

### Creating your branch
First step is to ensure that your local copy is up-to-date. Pull all modifcations from Git:

![Cloning result](media/translator/translator04.png)

Then, checkout the _next_ branch (shortcut _Shift+Ctrl+U_):

![Cloning result](media/translator/translator05.png)

![Cloning result](media/translator/translator06.png)

Now, the following rules must be observed to commit in the OpenTX project.
1. Create a branch.
2. When the modifications are done, push your _branch_ in GitHub.
3. Create a pull request on GitHub. This last step will run some checkers (in order to verify nothing is broken), then a developer will accept the modifications request.

To create the _branch_, you must click on the _Branch_ button (shortcut _Shift+Ctrl+B_):

![Cloning result](media/translator/translator07.png)

The rule is _[Git Name]/[Issue]_.

My registered Git name is **LapinFou** and I'm working on the French translation, so my branch will be:
```
LapinFou\translation_fr
```
![Cloning result](media/translator/translator08.png)

From this point, be sure to work in your local branch. SourceTree will give you the confirmation:

![Cloning result](media/translator/translator09.png)

From now, all the modifications you are doing can be safely _Commit_ and _Push_ in GitHub.
This can be handy if you are working from 2 places (at work during your break and at home).

### Updating translation with Qt Linguist
The most complex part is done.

Here is the checklist:
- [x] Registered on GitHub.
- [x] Checked out the _next_ branch.
- [x] Created your own branch.

Before translating, you need to download Qt Linguist.
A standalone 5.7.1 version is avlaible here:
[Qt Linguist tool for translators](http://www.open-tx.org/2017/03/24/QtLinguist-download)

Unzip the archive where you want.

In my case I installed it in the folder _C:\Program Files (x86)\Qt Linguist_ and associated _.ts_ files with Qt Linguist.

The 1st step is to updated the _.ts_ file using the **lupdate.exe** command. You must open a Windows command shell (shortcut _Win+R_, then type _cmd_).

The command is:
```
</path/to/QtLinguist>lupdate.exe </path/to/code> -no-obsolete -ts </path/to/file.ts>
```

In my case (French translation), it will be:
```
"C:\Program Files (x86)\Qt Linguist\lupdate.exe" C:\Users\scharpen\Documents\github\opentx -no-obsolete -ts C:\Users\scharpen\Documents\github\opentx\companion\src\translations\companion_fr.ts
```

**companion_fr.ts** must replaced with the language you want translate:

File Name | Language
-------------------- |:------------:|
companion_cs.ts | Czech
companion_de.ts | German
companion_es.ts | Spanish
companion_fi.ts | Finnish
companion_fr.ts | French
companion_he.ts | Hebrew
companion_it.ts | Italian
companion_nl.ts | Netherland
companion_pl.ts | Polish
companion_pt.ts | Portuguese
companion_ru.ts | Russian
companion_sv.ts | Swedish
companion_zh_CN.ts | Chinese


pause







## On Linux
TBD

# Generate the **.ts** file
