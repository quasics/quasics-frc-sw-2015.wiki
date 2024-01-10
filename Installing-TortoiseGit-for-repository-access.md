***THESE INSTRUCTIONS ARE CURRENTLY BEING WRITTEN, AND ARE BEING PREPARED ON A NON-WINDOWS MACHINE (MEANING THAT THEY CAN'T BE TESTED AS THE WRITEUP IS PREPARED).  AS A RESULT, IT IS LIKELY THAT THEY WILL UNDERGO SOME CHANGES, SO PLEASE TAKE THEM AS ONLY INITIAL GUIDANCE, AND NOT "THE DEFINITE THING TO DO"!***


TortoiseGit is a tool that integrates directly with the Microsoft Windows File Explorer, allowing you to work with a repository via context menus (e.g., the menus that show up when you right-click on things) and affecting the icons that are shown for files/directories in Windows.  It's one of the most commonly-used (GUI) Git tools in the Windows world.

However, it depends on some additional pieces of software that need to be installed separately, so the process isn't *quite* click-and-go.


# Step 1: Install Notepad++
1. Go to https://notepad-plus-plus.org/downloads/.
2. Click on the link shown in the menu on the left-hand side for "Current Version X.Y.Z".
3. Click on the link to download the installer for your machine.
4. Run the installer, and accept all of the default settings along the way.

# Step 2: Install GitForWindows
1. Go to https://gitforwindows.org/.
2. Click on the link at the top to download the installer for your machine.
3. When the download completes, run the installer.
4. Accept all of the default settings, with the following exceptions:
   * When prompted to choose an editor, select "Notepad++".

# Step 3: Install TortoiseGit
1. Go to https://tortoisegit.org/download/.
2. Click on the link to download the installer for your version of Windows (e.g., 32-bit, 64-bit, etc.).
   * The download should begin automatically.
3. Run the downloaded installer.
4. Accept all of the default settings, with the following exceptions:
   * When prompted to select an SSH client, pick the radio button for "TortoiseGitPlink".<br/>![tortoisegit-ssh](https://github.com/quasics/quasics-frc-sw-2015/assets/5693091/e9cccb77-5ea3-4cc7-9d7e-8bd0a41f1f95)
5. When the installer completes, it will then kick off a "First Start Wizard".
   * It may also prompt you to reboot; hold off on doing this.
6. Within the "First Start Wizard":
   * When prompted to "Configure git.exe", the wizard should be able to find the executable that was installed from GitForWindows.  Click on the "Check now" button to confirm, and it should update the window to show a version number.<br/>![tortoisegit-firststart-config](https://github.com/quasics/quasics-frc-sw-2015/assets/5693091/f565ee6f-0a75-4bb8-b0ca-4cabb69d9f5c)
   * When prompted to configure user information, fill in your name and email address.  (On team laptops, we're using "Quasics FRC" as the user name, and "quasics_driverStation@mersgroup.com" as the email address.)<br/>![tortoisegit-firststart-email](https://github.com/quasics/quasics-frc-sw-2015/assets/5693091/1fe97cbf-c53c-42f7-a00d-467e5c67f2ae)


# Follow-on, to be added to general config
## Set up Git user information
1. In VSCode, select "Windows | New Terminal"
2. In the terminal window, type: `git config --global user.email "your_email@provider.com"` and hit &lt;Return&gt;.
3. In the terminal window, type: `git config --global user.name "Your Name"` and hit &lt;Return&gt;.

## Update the set of ignored files/directories

There are a number of files/folders created by VSCode when working with FRC programs that should *not* be added to version control, but which can be easily added by mistake and subsequently cause problems for other folks.  As a result, we also want to make sure that we ensure that the list of files that will be *ignored* by default includes those that we worry about when working in FRC.

**TODO: Add instructions for editing the file specified by the core.excludesFile setting in the user’s `~/.gitconfig` (`%HOME%/.gitconfig` under Windows). Format of the file is covered at https://git-scm.com/docs/gitignore.**
```
git config --get core.excludesfile
git config --global core.excludesfile ~/.gitignore_global

# Files/directories used with FRC tools
build
.gradle
.tracecompass
imgui.ini
simgui-ds.json
simgui-window.json
simgui.json
networktables.ini
networktables.json
```

<!--
`vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv`

***IGNORE THE FOLLOWING (taken from TortoiseSVN, and likely no longer applicable with the switch to Git)***

**THIS IS VERY IMPORTANT: PLEASE READ AND FOLLOW THE FOLLOWING INSTRUCTIONS _CAREFULLY_.**

**IF YOU DO WHAT "JUST SEEMS OBVIOUS", THE INSTALL WILL COMPLETE, BUT YOU WILL WIND UP WITH SOMETHING THAT EITHER (A) WON'T WORK WITH GITHUB, OR (B) WON'T WORK WITH VISUAL STUDIO CODE, OR (MORE LIKELY) (C) BOTH.**

`^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^`

To install TortoiseGit for version control:
   1. Go to the "[Downloads](https://tortoisegit.org/download/)" page for TortoiseGit.
   1. Click on the link for the current version of the tools that are right for your machine (e.g., win32 for 32-bit machines, x64 for 64-bit machines).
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
      * This is telling TortoiseGit that the folders/files named ".gradle", "build", etc. aren't part of what should be stored in the repository.  This is OK (and in fact is _required_), since these are created uniquely on each machine, and **MUST NOT** be checked into the repository.
   1. Click on the "OK" button to save the changes.
-->
