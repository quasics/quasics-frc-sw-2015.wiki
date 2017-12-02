There's four core things that you'll need to do in order to be able to get, modify, and build the code for the team's robot:
   * Get an account set up on GitHub (this site)
   * Install Eclipse and the FRC development tools
   * Install Subclipse, which is used to access the team's source code repository
   * Check out an initial copy of the code for the project.

# Getting a GitHub account set up

Chances are good that if you're reading this, you already have an account.  But in case you don't, follow these instructions:

   1. Go to <https://github.com>.
   2. Click on the "Sign up" option.
   3. Follow the instructions to create a personal account.
   4. When asked to select your personal plan, choose "Unlimited public repositories for free."
   5. In the "Tailor your experience" step, answer the questions as you feel appropriate (or click on the link to skip this step).
   6. Once you've created your account, send your user name to Mr. Healy, so that he can add you as a contributor to the team's repository.
   7. Watch your inbox at the email address you used to create the account for a note from GitHub, inviting you to be a contributor, and follow the directions to accept the invitation.

# Installing Eclipse and the FRC development tools

To install Eclipse, you'll need to follow a subset of the instructions from [FIRST's documentation](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java), with the changes outlined below:

   1. [Getting Java](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java#getting_java)
      * Despite the FRC instructions saying that you need to have the JDK installed, that's really only if you're just going to write Java code for the robot.  We don't, and only the JRE is needed, which can be downloaded from a separate link on the same area of Oracle's web site.  However, you **must** install the [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) version of the tools, as Java 9 does not (yet) work in the FRC environment.
      * **Note:** There are several different versions of Java 8 available for download; make sure that you get the *latest* version -- the one with the highest number -- and just get the regular JRE, not the "Server JRE".
   2. [Installing the C++ Toolchains](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java#installing_the_c_toolchains_c_teams_only)
      * **DO NOT INSTALL THE 2018 BETA TOOLS!!!**
      * Until we determine otherwise, you want to install the "2017 (GCC 4.9.3)" version of the toolchain.
   3. To get Eclipse, use this process:
      1. [Eclipse IDE for C/C++ Developers](https://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/oxygen1)" package
      2. Download the archive package that's appropriate for your computer (e.g., 64-bit Windows in the lab).
      3. Open the downloaded archive (e.g., by double-clicking on the downloaded file) and copy the "Eclipse" folder inside it to someplace reasonable on your machine (e.g., your desktop).  Do **not** copy it to the "Program Files" directory.
   4. [Starting Eclipse for the first time](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java#starting_eclipse_for_the_first_time)
   5. [Configuring Eclipse](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java#Configuring-eclipse)
   6. [Installing the development plugins - Option 1: Online Install](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java#Installing-the-development-plugins---Option-1:-Onl)

<!--
      * Before starting Eclipse for the first time, you'll need to modify a file named "Eclipse.ini" (a.k.a. the "Eclipse configuration settings" file) inside the extracted folder.<p /> This is because Oracle has updated Java in a way that causes the current Eclipse build to crash on launch.  There is a work-around (documented [here](https://wiki.eclipse.org/Configure_Eclipse_for_Java_9#Configure_Eclipse_for_Java_9_modules)) until the Eclipse group updates their app.
         1. Open up the extracted folder.
         2. Right-click on the configuration settings file.
         3. Select "Open with | Wordpad" from the menu that appears.
         4. Scroll to the bottom of the file in Wordpad, and type "--add-modules=ALL-SYSTEM" (without quotes) on a line by itself at the end.
         5. Save the file and close Wordpad.  (You should now be able to run Eclipse.)
      * You do **not** need to follow the steps in "Adding Java to C++ Eclipse" or "Setting up the JDK in eclipse".
      * Make sure that you follow the "Option 1: Online Install" for installing the development plugins for Eclipse.
-->

# Installing Subclipse

To install Subclipse for version control: <!-- (https://github.com/subclipse/subclipse/wiki) -->
   1. Open Eclipse
   2. Select "Help | Install new software"
   3. Click on the "Add..." button, then fill in the "Add Repository" dialog with:
      * Name: Subclipse
      * Location: https://dl.bintray.com/subclipse/releases/subclipse/latest/
   4. Click "OK" to add the new software repository.
   5. Eclipse will scan the repository, and then present a list of components to be installed.  Select:
      * Core SVNKit Library
      * Under Subclipse, everything except Subclipse intergration for Mylyn
   6. Click "Next".
   7. Click "Next" again.
   8. Click on the radio button to accept the licensing terms, then click "Finish".
   9. After a bit, Eclipse will display a prompt to ask if you're willing to install unsigned software.  Tell it to continue.
   10. After installing the software, Eclipse will ask permission to restart.  Tell it to do so.
   11. Once Eclipse has restarted, select "Windows | Preferences".
   12. Click on the triangle next to "Team" in the list to the left of the preferences dialog.
   13. Click on the entry for "Eclipse" in the list.
   14. In the "SVN Interface" section, select the "SVNKit (Pure Java) SVNKit <version number>" option for the client.
   15. Click "OK" to save the change.

# Checking out the code for the robot

<b style="color: red;">TODO: Matt needs to fill this in, but the following is an old version of the instructions.</b>

Note: The following steps assume that you've installed both Eclipse and the Subclipse plugins, and that you've set up a free personal account on GitHub (this site).

   1. Start up Eclipse.
   2. Right-click on an empty space in the "Project Explorer" pane (often shown on the left by default).
   3. Select "Import..." from the menu that appears.
   4. Select "SVN > Checkout Projects from SVN" as your import wizard, and click on "Next".
   5. If the "Select/Create Location" window has "https://github.com/quasics/quasics-frc-sw-2015.git" listed as an option, click on the "Use existing repository location" radio button, select the Quasics entry in the list below, and click "Next".<br />If it's **not** listed as an option:
      1. Select "Create a new repository location" and click "Next".
      2. Enter "https://github.com/quasics/quasics-frc-sw-2015.git" as the URL, and click "Next".
   6. In the "Select Folder" window, navigate to the folder containing the project you want to work with, and click "Next". <br />For example:
      * The code for our 2017 robot (Nike) is in "trunk > Quasics2017Code > Nike".
      * The code for our training program in the 2018 pre-season is in "trunk > Experimental > SimplifiedGrace".
   7. In the "Check Out As" window, make sure that the following options are set:
      * "Check out as a project in the workspace" should be selected.
      * "Check out HEAD revision" should be selected.
      * Depth should be "Fully recursive" (to get *all* of the code).
      * "Allow unversioned obstructions" should be selected.
   8. Click "Finish".

