Sometimes you'll have files that are generated on the RoboRio, which need to be transferred over to a team laptop.  (Examples include things like ".wpilog" log files that are generated when trying to profile/characterize the robot's performance.)

This generally means that you'll need to use "secure file transfer" (or "SFTP") tools to connect to the robot over a network and then pull copies over to your machine.

Examples of SFTP tools include:
* Command-line "sftp" tools (commonly used on Mac or Linux)
* [PSFTP (PuTTY Secure File Transfer Protocol)](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html), which is an interactive Windows command-line tool
* [FileZilla](https://filezilla-project.org/), which is a cross-platform (GUI) program

# Connection information
* **Host/machine name:** roboRIO-**TEAM**-FRC.local, where **TEAM** is your specific FRC team number (e.g., "2656"). 
* **User name:** lvuser
* **Password:** (None: the RoboRio software image comes without a password set for this account)

Log files are stored in the "logs" subdirectory for the `lvuser` account.
