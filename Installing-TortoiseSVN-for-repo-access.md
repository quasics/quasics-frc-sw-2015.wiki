**Installing TortoiseSVN**

TortoiseSVN is a tool that integrates directly with the Microsoft Windows File Explorer, allowing you to work with a repository via context menus (e.g., the menus that show up when you right-click on things) and affecting the icons that are shown for files/directories in Windows.  It's one of the most commonly-used Subversion tools in the Windows world.

`vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv`

**THIS IS VERY IMPORTANT: PLEASE READ AND FOLLOW THE FOLLOWING INSTRUCTIONS _CAREFULLY_.**

**IF YOU DO WHAT "JUST SEEMS OBVIOUS", THE INSTALL WILL COMPLETE, BUT YOU WILL WIND UP WITH SOMETHING THAT EITHER (A) WON'T WORK WITH GITHUB, OR (B) WON'T WORK WITH VISUAL STUDIO CODE, OR (MORE LIKELY) (C) BOTH.**

`^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^`

<!-- **Note:** at present, GitHub doesn't work with the very latest version of Subversion tools (1.11.x).  As a result, you'll need to install an older build, based on the Subversion 1.10.x tools. -->
<!-- https://groups.google.com/forum/#!searchin/tortoisesvn/github/tortoisesvn/qaJQ_K9Wbb8/lHM3-fE-AAAJ -->

To install TortoiseSVN for version control: <!-- (https://github.com/subclipse/subclipse/wiki) -->
   1. Go to the "[Downloads](https://tortoisesvn.net/downloads.html)" page for TortoiseSVN.
   1. Click on the link for the current version of the tools that are right for your machine (win32 for 32-bit machines, x64 for 64-bit machines).
      * The download should begin automatically.
   1. Run the downloaded installer.
   1. When the "Welcome" screen comes up, click the "Next" button.
   1. When the license screen comes up, click the "Next" button.
   1. (**IMPORTANT**) Make sure that the option to install the "Command-line tools" is enabled (i.e., doesn't have a red "X" next to it), along with the other default settings.
      * This is telling the installer to not just install the GUI/point-and-click tools, but also the ones that Visual Studio Code will be able to use.
   1. When the "Custom setup" screen comes up, click the "Next" button.
   1. When the "Ready to Install" screen comes up, click the "Install" button.
   1. If prompted by Windows/Windows Defender to approve the installation, go ahead and do so.
   1. If a "Files in Use" warning shows up, select the "Do not close applications" option and click the "OK" button.
      * Note that this warning screen may be shown more than once.  If so, just repeat this step.
   1. After the install completes, click on the "Finish" button.
   1. If you were shown the "Files in Use" warning during the install, restart your machine.
   1. Right-click on an empty area of your desktop, and select "TortoiseSVN | Settings" from the menu that pops up.
   1. In the "Settings" dialog, select the "General" category in the list shown on the left-hand side.
   1. In the "General" settings panel shown on the right-hand side, click in the "Global Ignore Pattern" field, and add three more words at the end of the list of values shown: "`.gradle build imgui.ini bin simgui*.json networktables.json`" (without the quotes, but with a space both before and between them).
      * This is telling TortoiseSVN that the folders/files named ".gradle", "build", etc. aren't part of what should be stored in the repository.  This is OK (and in fact is _required_), since these are created uniquely on each machine, and **MUST NOT** be checked into the repository.
   1. Click on the "OK" button to save the changes.


<!--
   1. Scroll down to the "**Older Releases**" section of the page, and click on the link to get to older versions.
      * Alternatively, just click [here](https://osdn.net/projects/tortoisesvn/storage/).
   1. Click on the folder link for the latest version of the 1.10.x line (e.g., "1.10.3").
   1. Click on the folder link for the "Application".
   1. Click on the link for the version of the TortoiseSVN installer that's right for your machine (win32 for 32-bit machines, x64 for 64-bit machines).
      * The download should begin automatically.
-->
