# Installing PhotonVision on a Romi

Base directions are available [on the PhotonVision site](https://docs.photonvision.org/en/latest/docs/getting-started/installation/install/romi.html)

Based on Mr. Healy's experiments with the process outlined above, there appear to be some additional "tweaks" that are needed on the Romi.

* The Romi currently needs to be in "read/write" mode _whenever_ PhotonVision is running (including when auto-started).
   * The PhotonVision docs suggest that this is only needed when trying to save logs and configurations; however, the program appears to fail on launch if the Romi is in read-only mode.

* The memory being allocated for the JVM when running PhotonVision appears to be too low.
   * The file at `/lib/systemd/system/photonvision.service` should be updated to change the `-Xmx512m` parameter (.5GB) to `-Xmx1024m` (1GB).

* The installer provided for "Other Debian-Based Co-Processor Installation" appears to install the generic JAR file (for use on Windows, Linux, etc.).
   * There is a separate JAR file in the PhotonVision download set that is apparently specific to the Raspberry Pi; this file needs to be downloaded to the Pi, moved into the correct directory, and reconfigured for appropriate use.
   * For example:
```
% sudo wget "https://github.com/PhotonVision/photonvision/releases/download/v2023.1.1-beta-6/photonvision-v2023.1.1-beta-6-raspi.jar" -O /opt/photonvision/photonvision.jar
% sudo chown root.root /opt/photonvision/photonvision.jar
% sudo chmod a+x /opt/photonvision/photonvision.jar
```