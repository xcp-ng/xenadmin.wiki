**The information presented here may be incorrect, so handle with care** :policeman: 

Developer Build
==================================

You need:

* Source of this repository
* Source of dotnet-packages (https://github.com/borzel/dotnet-packages)
* Visual Studio Community 2017
* Cygwin
* Add MSBuild-Path from Visual Community Studio 2017 `C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\15.0\Bin` to PATH-Variable

Build .Net Packages
===================

1.) do some changes in `build.sh`

* Line 187: add /property:SignAssembly=false
* Line 190: change to VS2013="/toolsversion:14.0"
* Line 192: change to VS2013_CPP="/property:PlatformToolset=v141"
* Line 194 and 195: add /t:xmlrpc
* Line 209: remove pdb
* Line 221: remove pdb

2.) Open cygwin-Konsole

3.) `cd dotnet-packages` (root folder)

4.) `./build.sh`

5.) The libraries should now be in `_build\output`


Build "XenCenter"
=================

1.) Copy content of `dotnet-packages\_build\output\dotnet46` to `xenadmin\packages`

2.) Open `XenAdmin.sln`

***
 [work in progress]
***

3.) 



(Only for testing purposes) you also need NUnit libraries which can be obtained from http://www.nunit.org:

* nunit.framework.dll
* Moq.dll

Build with CI (Jenkins) [work in progress]
==========================================

You need:
* Jenkins with some plugins: Pipline,...
* Buildnode (Windows) with installed Cygwin (https://cygwin.com/install.html)
* Brandig git repo (like https://github.com/borzel/branding)

Build with buildscripts [work in progress]
==========================================

### You need
* Windows
* wix 3.10.4-debug (https://github.com/wixtoolset/wix3/releases/download/wix3104rtm/wix310-debug.zip), put in folder ..\scratch
* wix 3.10.4-binaries (https://github.com/wixtoolset/wix3/releases/download/wix3104rtm/wix310-binaries.zip), put in folder ..\scratch
* Brandig git repo (like https://github.com/borzel/branding)

### Prepare build environment
* start configure.cmd from root folder
* add cygwin path (C:\cygwin64\bin) to windows PATH variable

### Startscript
Execute in cygwin terminal from workspace
`BUILD_NUMBER=1 mk/xenadmin-build.sh`

### Internal structure
1. clean build folder
2. branding (Branding/branding.sh, mk/re-branding.sh) - sets version numbers, product name and company name from branding repo
3. build
4. WIX (https://de.wikipedia.org/wiki/Windows_Installer_XML)
5. build/sign installers (mk/build-installers.sh)
6. ...do some ressource and validators stuff...
7. prepare stuff for iso


