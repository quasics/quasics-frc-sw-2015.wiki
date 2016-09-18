# Introduction

How to set up Eclipse for Quasics code development 

# Requirements

* Eclipse [Download Here](http://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/mars2)
* A Github account (you're already on the site)
* To be added by an admin (Mr. Healy or Raymond) for access to team code
* An Internet Connection

# How To Set Up
## Eclipse Setup
[(original instructions here)](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java)

1. Download and install Java 8 JDK for your operating system [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. Download Eclipse [here](http://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/mars2)
3. Run Installer _Is there an installer? please confirm_

## FRC Toolkit Setup
[(original instructions here)](https://wpilib.screenstepslive.com/s/4485/m/13810/l/145002-installing-eclipse-c-java)

1. Download and install Roborio toolchains [here](http://first.wpi.edu/FRC/roborio/toolchains/)
2. Open Eclipse and open the "Install New Software" option under the "Help" menu
3. Click the "Add..." button
4. Under "Name" type "FRC Toolkits", and under URL type "http://first.wpi.edu/FRC/roborio/release/eclipse/"
5. Choose the C++ tool kits and agree to the EULA _More than one? Please confirm_ 
6. Restart eclipse when prompted

## Subclipse Setup

1. Open Eclipse
1. Choose Your Workbench
1. Under the Help tab, click Install new software
1. Click the "Add..." button
1. Enter the following
   * Under Name, put "Subclipse 1.10.x"
   * Under URL, put "http://subclipse.tigris.org/update_1.10.x/"
1. Download and install the following from the dropdown menus
   * All but Mylyn Integration from Subclipse dropdown
   * Only the SVNKit Library from the SVNKit Tab
   * Mac Only get the svn adapter to use the pure Java adapter
1. When you're done installing the above, restart Eclipse.

## Accessing the team's repositories

*Note:* The following steps assume that you've installed both Eclipse and the Subclipse plugins, and that you've set up a free [personal account on GitHub](https://github.com/join?source=header-home) (this site).

1. After restarting, open the Window tab, go to the other option under showview, and select SVN Repositories under SVN
1. Right Click the new space
1. Select "New repository location" under new
1. Open browser and log into gmail/google
1. Go to code.google.com
1. Search for your file and go through to it (For example, go to quasics 2015 code after searching for quasics)
1. Copy first URL from source tab
1. Paste into bar
1. Follow instructions to download correct project.
