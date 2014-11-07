##Prerequisites

You will need ...
 * Apple Xcode
 * [Qt] (http://qt.digia.com/) (v4.8.4 or later)
 * PyQt4 Python Qt4 binding
 * [Apache Xerces-C++] (http://xerces.apache.org/) (v2.8.0)
 * [cmake] (http://www.cmake.org)
 * ~~Atmel avr-gcc~~ (this is not needed in my opinion)
 * [Codesynthesis XSD] (http://www.codesynthesis.com/products/xsd/)

###Installing Xcode

Simply get it from the Mac App store, it's free.

After installing Xcode make sure to install the command line tools with 
```
xcode-select --install
```

You can accept the license on the command line with 
```
sudo xcodebuild -license
```
 
###Installing Qt

You can use [MacPorts] (http://www.macports.org/) but in order for Companion to play back sounds then Qt must be configured with "phonon" and "phonon backend" support. By default the MacPorts version does not.

Note: comments in qt4-mac suggest the below is outdated and that sudo port install phonon is the right way.

Edit the "Portfile":
```text
sudo port edit qt4-mac
```

Change the configure options from:

_-no-phonon_
_-no-phonon-backend_

To:

_-phonon_
_-phonon-backend_

Now install your edited version:
```text
sudo port install qt4-mac
```

And the python binding:
```text
sudo port install py-pyqt4
```
Then you need to tell the system to use the Python from the **MacPorts** collection:
```
sudo port select --set python python27
```


###Installing Apache Xerces-C++

MacPorts to the rescue again ...

```text
sudo port install xercesc
```

###Installing Codesynthesis XSD

 * Download [XSD 3.3 for mac] (http://www.codesynthesis.com/download/xsd/3.3/macosx/i686/xsd-3.3.0-i686-macosx.tar.bz2)
 * Extract the downloaded archive
 * Move the extracted folder to /opt/local (you will need to authenticate).

###Installing CMAKE ~~and avr-gcc~~

MacPorts to the rescue yet again ...

```text
sudo port install cmake
```

##Building Companion

Finally, we're ready to grab the source files and build Companion itself.

###Check out the OpenTX source

Install a git client ( [Atlassian SourceTree] (http://www.sourcetreeapp.com/) is a good choice)
Go to the [project's Source page] (https://github.com/opentx/opentx) and clone the repository into a folder on your hard drive.

###Prepare a Makefile using CMAKE

```text
cd opentx/companion/
mkdir build
cd build
cmake -G 'Unix Makefiles' ../src
```

Finally, we're ready to compile ...

```text
make clean
make
```

When the build process completes (with no show-stopping errors!) you will end up with a folder named "companion.app".

You should now be able to run Companion from your terminal, like so ...

```text
./companion.app/Contents/MacOSX/companion
```
or

```text
open companion.app
```

You can also locate 'companion' (of type Application) in Finder and double-click that to launch it -- or copy the application to /Applications, if you like.

At the time of this writing, we do not yet have an icon file to make the application look pretty. I'm sure there will be one soon though.

###IMPORTANT

The above process does _not_ bundle the required Xerces or Qt shared library files into the Companion application. Therefore, this compiled version of Companion *will _only_ run on OS X systems where Xerces-C++ and Qt4 have been installed _using MacPorts_*, as detailed above. (It needs to be MacPorts rather than Fink or the Qt binary install from Nokia, because the libraries need to be located in `/opt/local/lib`.)

We are working on getting Qt bundling to work -- or to at make it an option. For now though, at least not bundling the Xerces-C++ and Qt4 library files does keep Companion's download size much smaller and thus more portable.