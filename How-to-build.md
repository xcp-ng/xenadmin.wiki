**The information presented here may be incorrect, so handle with care** :policeman: 

Developer Build
==================================

You need:

* source of this repository
* source of dotnet-packages (https://github.com/borzel/dotnet-packages)


***
 [work in progress]
***

* Visual Studio 2017 Community (C++, C#, NuGet)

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


