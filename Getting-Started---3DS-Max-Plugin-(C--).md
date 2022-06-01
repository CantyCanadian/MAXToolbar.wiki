So, you've decided to dabble in the arcane arts of plugin programming for 3DS Max. Well, make sure to keep this page handy, because it contains what we know about starting and maintaining a plugin.

# Step 0 - Required Softwares

Here are a list of required software you'd want to get before starting plugin development :

* Visual Studio 2012 (to edit plugin UI)
* Visual Studio 2015 (to properly compile plugin)
* Visual Studio 2017 (to compile QT)
* 3DS Max 2017 to 2021 (whichever version you plan to use)
**Note :** To save yourself a lot of headache and troubleshooting, ALWAYS open Visual Studio in administrator mode.

# Step 1 - Installation

In order to get started in developing a plugin, you will require the 3DS Max SDK. Every version of 3DS Max comes with its own version, each having updates that makes it possible, albeit difficult, to make legacy-compatible plugins. The catch is that usually, the SDK is part of the installer for your version. If you are in a position where you don't have access to the installer, you need to get it from an external source.

Once the SDK is downloaded, as well as the associated 3DS Max version, you can finally follow the tutorial. It is heavily recommended to **read the troubleshooting section** before starting the tutorial to dodge some of the common pitfalls of plugin project creation.

# Step 2 - Tutorial Troubleshooting

The tutorial might be great, but every step seems to include obstacles and errors that aren't acknowledged by it. Thus, here are a list of common starting errors you might get and how to fix them :

* I created a project and got a popup with "Unable to read project file" and "Name cannot begin with the '3' character".
  * Close Visual Studio, delete your project and try again. This time, when it asks you paths to 3DS Max Plugins, the SDK and the exe, go get the actual paths rather than use the default given paths. Should be something like :
    * SDK - C:\Program Files\Autodesk\3ds Max [year] SDK\maxsdk
    * Plugins - C:\Program Files\Autodesk\3ds Max [year]\Plugins
    * Exe - C:\Program Files\Autodesk\3ds Max [year]

* When building, there was an error saying "The imported project 'somepath\3dsmax.general.project.settings.props' was not found".
  * Close Visual Studio, open your project's folder and open the .vcxproj file in a text editor. Fix the value named <MaxSDK> by changing it to </MaxSDK>.

* When building, there was an error saying "LINK : fatal error LNK1104: cannot open file 'bmm.lib'".
  * Make sure you're building in Release mode.

* When rebuilding, it says I don't have the permissions to create a folder in the SDK directory.
  * Make sure to start Visual Studio in Administrator mode.

* When building, there was an error saying "cannot open file '[path]\[project name].dlu'".
  * Make sure to start Visual Studio in Administrator mode and that you're building in Release mode.

# Step 3 - Download, Install and Compile QT

QT is an open source UI library that is used to make the plugins. However, it has to be downloaded separately from the SDK. Two things must be downloaded for this to work :

* [Perl](https://www.perl.org/) - A coding language used in the compilation of QT. Get the latest version through their website and install it first.
* [QT.zip](https://www.autodesk.com/company/legal-notices-trademarks/open-source-distribution) - The QT code itself. This link leads you to Autodesk's list of extra downloadable content, which has all the QT versions. To get the right version for your SDK, click the QT link above.
* Visual Studio 2017 - In order to compile the code for QT, you need the command prompt and compiler that is installed with VS17.

Place the content of QT.zip in your "3ds Max 2017 SDK" folder under a handmade 'qt' folder, followed by a folder with the version number. The hierarchy should go as follows : "[Max SDK path]/qt/4.8.5/zip folder content". Right click on the qt folder and disable "Read Only" in order to remove the check from all the files within. Finally, shift right click inside the version folder to open a powershell prompt and type to remove all the temp files :

`get-childitem .\ -include *.moc -recurse | foreach ($_) {remove-item $_.fullname}`

Once this is all done, open "x64 Native Tools Command Prompt for VS2017" which is a software that is installed alongside Visual Studio 2017. Use the following commands in order :

* Change the active directory to the "qt/4.8.5/" location.

`cd [place the path leading to the qt zip content folder]`

* Call this ridiculously long command in order to prepare the compilation.

`configure -no-qt3support -platform win32-msvc2015 -plugin-sql-sqlite -qmake -qtlibinfix _Ad_ -qt-libjpeg -qt-libmng -qt-libtiff -qt-sql-sqlite -qt-zlib -vcproj -developer-build -no-openssl -nomake docs -nomake examples -nomake demos -nomake tests -opensource`

* Start the compilation (can take about 30 min).

`nmake`

You can now close the command prompt. The last step is to copy the newly created "lib" folder inside the qt directory and move it to a new manually created folder hierarchy which goes like this "[SDK]/qt/4.8.5/binary/win_vc14/x64/".