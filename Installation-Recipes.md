# 1. Installation of the VStar program and plug-ins
* [How to install VStar under Windows](#how-to-install-vstar-under-windows)
* [Next recipe](#next-recipe)

[Back to table of contents](https://github.com/AAVSO/VStar/wiki/VStar-Recipes)

***
## How to install VStar under Windows

Prerequisites: VStar is a Java-based application. It requires Java Runtime Environment (JRE) version 1.8 or later. You can download JRE installer for free from the official site: https://www.java.com/en/download/

Vstar for Windows is distributed in a form of a ZIP-package (requires manual installation) and as an executable installer. Both packages can be downloaded from the GitHub repository. 

Go to https://github.com/AAVSO/VStar/releases. Select the newest release available. You will see a list of installation packages. For Windows, as mentioned before, two types of packages are available: ZIP-package (**vstar-(version)-win.zip**) and executable installer (also zipped: **VStarWinSetup-(version).zip**).

### Manual installation from ZIP-package

Download **vstar-(version)-win.zip**. Unpack it into the desired location (for example, to the Documents folder or to your home folder). Inside the _vstar_ folder, find the _VStar.exe_ executable file and launch it like any other application.
You can also create desktop and user menu shortcuts to VStar.exe launching _CreateVStarShortcuts.vbs_ script.

It is also recommended to update memory-related parameters in VStar.ini file. You can do it automatically by launching VStar.exe with the //restore parameter from the command line:

`VStar.exe //restore`

### Using the executable installer

Download and unpack **VStarWinSetup-(version).zip**. Launch unpacked **VStarWinSetup-(version).exe**. In most cases, you can simply follow the installation wizard. In the beginning, the installer checks if JRE is installed (trying to execute _javaw.exe_) and prompts you to download JRE if an attempt to launch _javaw.exe_ fails.

Along with the VStar core, the installer writes a default set of JAR plugin files into the 'vstar_plugins' folder located in your home folder. Any existing plugin JAR files will be overwritten.
If you uncheck the appropriate flag during the installation, the plugins will not be installed. You can always install the most recent versions of the plugins from within VStar, see the documentation.

![Plugin installation](https://github.com/AAVSO/VStar/blob/master/doc/wiki/images/recipe_install_win.inst-screenshot002.png)

The installer creates a desktop shortcut (labeled “AAVSO VStar”) and VStar program group in the Windows Start menu. 

![Plugin installation](https://github.com/AAVSO/VStar/blob/master/doc/wiki/images/recipe_install_win.003.png)

This program group contains a shortcut to VStar, a shortcut to _VStar.ini_ ("VStar launcher configuration"), and “VStar Debug Mode” to diagnose possible startup errors (see also “Troubleshooting memory problems”). "Restore Default Memory Options" writes JVM memory configuration parameters into _VStar.ini_ that corresponds to the PC's installed memory size.

#### Troubleshooting memory problems

Sometimes VStar may not start because of memory allocation errors. If you encountered this, please use the “Debug Mode VStar” shortcut from VStar program group in the Windows Start menu. If you see a message like this:

![Java VM initialization error](https://github.com/AAVSO/VStar/blob/master/doc/wiki/images/recipe_install_win.002.png)

please open _VStar.ini_ (using a shortcut from VStar program group) and comment out the “Parameters=” line:

![Java VM initialization error](https://github.com/AAVSO/VStar/blob/master/doc/wiki/images/recipe_install_win.001.png)

Save _VStar.ini_ and try to launch VStar again using the “AAVSO VStar” shortcut. If VStar runs normally, you can try to uncomment the “Parameters=” line and decrease the value of -Xmx parameter.

Sometimes, the system restricts Java VM memory usage via environment variable _JAVA_OPTIONS. You can inspect it running VStar in a debug mode using the “Debug Mode VStar” shortcut from the VStar program group as described above. If _JAVA_OPTIONS environment variable exists, you will see something like this:

![Java VM _VSTAR_OPTIONS](https://github.com/AAVSO/VStar/blob/master/doc/wiki/images/VStar_JAVA_OPTIONS.png)

In this example, _VSTAR_OPTIONS restricts Java VM memory so it will not use more than 1Gb memory regardless of actual available memory size and VStar.ini settings. It is recommended to remove such a limitation:

Press Win+R. This will launch the 'Run' applet. Insert the following command line into it and click OK:

`rundll32.exe" sysdm.cpl,EditEnvironmentVariables`

![Java VM _VSTAR_OPTIONS](https://github.com/AAVSO/VStar/blob/master/doc/wiki/images/Run_WinEnvApplet.PNG)

This will launch Windows Environment Variables applet. Find _VSTAR_OPTIONS variable and edit or delete it. The system must be restarted to activate changes.

### Plug-ins

The functionality of VStar is extendable with plug-ins. There are plenty of plug-ins available, you can find an instruction on how to use and install plugins here: https://aavso.org/vstar-plugin-library

Warning! After installing the new version of VStar, check "Plug-in location base URL" in Preferences. The remote plug-in directory version should be the same as the VStar version. For example, if you use VStar 2.21.3, the URL should point to vstar-plugins-2.21.3.

![Preferences Plug-in URL](https://github.com/AAVSO/VStar/blob/master/doc/wiki/images/recipe_install_plugin_001.png)

[Back to top](https://github.com/AAVSO/VStar/wiki/Installation-Recipes)
## Next recipe
_Write the content for the next recipe here_

[Back to top](https://github.com/AAVSO/VStar/wiki/Installation-Recipes)