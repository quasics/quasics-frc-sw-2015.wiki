**Checking out the code for the robot**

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
