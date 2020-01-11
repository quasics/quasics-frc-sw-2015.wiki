
   1. Open the Windows File Explorer (e.g., via <Windows+E>), and browse to a folder where you want to check out the code (e.g., in your "Documents" folder).
   2. Right-click on an empty area of the folder and select the "SVN Checkout..." option in the menu.
      * This should result in a "Checkout" window being shown.
   3. In the "URL of the repository" field, enter "https://github.com/quasics/quasics-frc-sw-2015.git", then click on the "..." button to the right of the field.
   4. In the "Repository browser" window, navigate to the folder containing the project you want to work with.
      * For example:
         * The code for a simple demo program that Mr. Healy is working on for 2019 is in "trunk > Experimental > Matt's Toy 2019 > SallyRide".
         * Or you can just check out everything underneath the "trunk" (i.e., code for all years, all of the experimental/demo code, etc.)
   5. Click on the "OK" button to return to the "Checkout" window.
   6. Make sure that the "Checkout directory" field shows the directory in which you want the code to appear.
      * This will generally have been updated after the preceding step to include a (new) subdirectory with the same name as the repository folder selected in that step.
   7. Verify the following settings:
      * "Checkout Depth" should be set to "Fully Recursive".
      * "Revision" should be set to "HEAD Revision".
   8. Click on the "OK" button to begin checking out a copy of the code.
      * The "Checkout" window should close, and a progress window should appear.
   9. When the progress window indicates that the checkout has completed, click on the "OK" button to close the window.
