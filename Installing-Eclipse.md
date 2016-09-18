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
Open Eclipse
Choose Your Workbench
Under the Help tab, click Install new software
Click the "Add..." button
Enter the following
Under Name, put "Subclipse 1.10.x"
Under URL, put "http://subclipse.tigris.org/update_1.10.x/"
Download and install the following from the dropdown menus
All but Mylyn Integration from Subclipse dropdown
Only the SVNKit Library from the SVNKit Tab
Mac Only get the svn adapter to use the pure Java adapter
After restarting, open the Window tab, go to the other option under showview, and select SVN Repositories under SVN
Right Click the new space
select new repository location under new
Open browser and log into gmail/google
Go to code.google.com
Search for your file and go through to it (For example, go to quasics 2015 code after searching for quasics)
Copy first URL from source tab
Paste into bar
Follow instructions to download correct project.
