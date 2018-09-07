Note: The following steps assume that you've installed both Eclipse and the Subclipse plugins, and that you've set up a free personal account on GitHub (this site).

   1. Start up Eclipse.
   2. Right-click on an empty space in the "Project Explorer" pane (often shown on the left by default).
   3. Select "Import..." from the menu that appears.
   4. Select "SVN > Checkout Projects from SVN" as your import wizard, and click on "Next".
      * **Note: DO NOT use the "Git > Checkout Projects from Git" option.**  (See discussion below.)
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

<hr>

### So, why are we using _Subversion_ tools instead of _Git_, even though we're using GitHub?

GitHub's servers will allow people to work with a repository via either Git or Subversion tools.  They _mostly_ do the same things, and the choice here is open to "religious debate" among software developers, but here's a really quick-and-dirty breakdown.

   * With Subversion tools, when you check in your changes to the code, it's immediately sent to the repository on GitHub's servers, where they are available to other members of the team.
   * With Git tools, when you check in your changes to the code, they're actually applied to a copy of the repository on your local machine.  You then need to go through some additional steps in order to "push" the changes up to the repository on GitHub's servers, which makes them available to other members of the team (who also need to take additional steps to have the changes show up on their machines).

There are some really strong advantages to either model, depending on the situation.  I won't go into all of them, but consider the following point/counterpoint.

   * The "decentralized" model provided by Git means that it's easier to do offline development.
      * For example, you can have the benefits of checking in your changes (e.g., the ability to undo them if something breaks, look at the differences between versions, etc.) even if you're not connected to the Internet (e.g., at a competition).

   * The "centralized" model provided by Subversion means that any changes that are submitted are automatically published to a central location.  This means that we don't need to worry about some types of problems, such as:
      * Changes being unavailable to other users because they were committed to a local repository but not pushed to the main repository (e.g., you fixed a bug in the workshop the night before a competition, but were using the Git model and didn't push it out to the main repository, and so it's not available on the machines at the event)
      * Changes being lost, due to machine outages (e.g., you had committed some changes locally and were going to push them to the main server at the meeting on Saturday, but the district re-imaged all of the machines in the workshop Friday afternoon, which means that this work is now **gone**).

Bottom line?  Using Subversion is generally "safer" for our purposes, which is why it's the recommended tool set for our work.

That said, if you've got some experience with Git and want to use it, go ahead.  But remember that **you** are responsible for ensuring that your changes are where they need to be (i.e., on the GitHub servers), when we need them there.