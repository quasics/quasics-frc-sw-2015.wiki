**Installing TortoiseSVN**

TortoiseSVN is a tool that integrates directly with the Microsoft Windows File Explorer, allowing you to work with a repository via context menus (e.g., the menus that show up when you right-click on things) and affecting the icons that are shown for files/directories in Windows.  It's one of the most commonly-used Subversion tools in the Windows world.

**Note:** at present, GitHub doesn't work with the very latest version of Subversion tools (1.11.x). <!-- https://groups.google.com/forum/#!searchin/tortoisesvn/github/tortoisesvn/qaJQ_K9Wbb8/lHM3-fE-AAAJ -->  As a result, you'll need to install an older build, based on the Subversion 1.10.x tools.

To install TortoiseSVN for version control: <!-- (https://github.com/subclipse/subclipse/wiki) -->
   1. Go to the "[Downloads](https://tortoisesvn.net/downloads.html)" page for TortoiseSVN.
   2. Scroll down to the "Older Releases" section of the page, and click on the link to get to older versions.
      * Alternatively, just click [here](https://osdn.net/projects/tortoisesvn/storage/).
   3. Click on the folder link for the latest version of the 1.10.x line (e.g., "1.10.2").
   4. Click on the folder link for the "Application".
   5. Click on the link for the version of the TortoiseSVN installer that's right for your machine (win32 for 32-bit machines, x64 for 64-bit machines).
      * The download should begin automatically.
   6. Run the downloaded installer.
   7. When the "Welcome" screen comes up, click the "Next" button.
   8. When the license screen comes up, click the "Next" button.
   9. (**IMPORTANT**) Make sure that the option to install the "Command-line tools" is enabled (along with the other default settings).
   10. When the "Custom setup" screen comes up, click the "Next" button.
   11. When the "Ready to Install" screen comes up, click the "Install" button.
   12. If prompted by Windows/Windows Defender to approve the installation, go ahead and do so.
   13. If a "Files in Use" warning shows up, select the "Do not close applications" option and click the "OK" button.
      * Note that this warning screen may be shown more than once.  If so, just repeat this step.
   14. After the install completes, click on the "Finish" button.
   15. If you were shown the "Files in Use" warning during the install, restart your machine.
   16. Right-click on an empty area of your desktop, and select "TortoiseSVN | Settings" from the menu that pops up.
   17. In the "Settings" dialog, click in the "Global Ignore Settings" field on the right-hand side, and add "`.gradle build`" (without the quotes, but with the space between them) to the list of stuff shown.
      * This is telling TortoiseSVN that the folders named ".gradle" and "build" aren't part of what should be stored in the repository.  This is OK (and in fact is _required_), since these are created uniquely on each machine, and **MUST NOT** be checked into the repository.
   18. Click on the "OK" button to save the changes.
