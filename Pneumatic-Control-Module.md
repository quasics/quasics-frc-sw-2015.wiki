![](https://lh3.googleusercontent.com/5uypBN4I0R5y-WHtdC_B3ZIxSiB5Ay2gVS3z5X0oMhoM_krN1hYxz-PIzn3YKlpIb_41Bw2mazbyHE_07CSArgpFwSTBUs5WqsxIy6_mNf3P--Zic4QV-mybWaE4-5jcox-DAjLnAO7vMOklcNPEiZ146881duMfmDl5VDm6VurTlQXQUPr_j2MDvk82cOW-XeuqnhLsPEY88VehIC0p8feJ1q21JFrlovQ2bKQHpu3ly8bbbchi5TCvLLbpUGzp3_RoK4CosijfsUiw2nkQ9TE8khnWbsOlKPFAok41bsJioP8WOGnzryQg5pf2TWw3jFaqLkCKUPqwicHA5AsbKnkzQbR8z255zZANBtY1s0TAgBRdZL9bGTHBF5l9MxMaHECZaNfkUM3_vRmhjfywgpEnyhLbeyv_rSKeDDUfJiRI_3gLKCH0YEO6TLYAaVJL1vE3FiBfhZ3p-H-EQCaWaJDEoYrDRPC1YQoOZ92s_eA8MnyG0LNkj230_eo_XAxIM2Pc8mta86rURGU7c4OT8GiIaNVUYnDDmCKZHKPJAQ8UnUqj6yQk2cixTh5LNMiXEkdn5augkvQ1SyC7VqkL0B03sx1UJoR2vCsUMyhV7Ug6F6whltt7=w1006-h566-no)

**The Cross The Roads Electronics Pneumatics Control Module (PCM)** is the centerpiece of the FRC pneumatics system. It communicates with the [[RoboRio]] over the [CAN Bus (Wikipedia)](https://en.wikipedia.org/wiki/CAN_bus), and is powered through the [[Power Distribution Panel]] ports from the same fuse as the [[Voltage Regulator Module]]: leads go into the power and ground leads labeled "Vin" (at the left of the photo).

The PCM must be used to power the [[Air Compressor]], and the same PCM must have the mandatory Pressure Switch Plugged into it, for safety purposes. Both devices must be plugged into the adjacent ports on the PCM, at the bottom left of the image. The compressor wires and their leads must match color, but the pressure switch can be wired in either configuration.

In the middle of the device is a jumper which can be used to choose [[Solenoid | Solenoids]] voltage (12 or 24 volts). The solenoids themselves connect to the output pairs labeled 0-7 on the right half of the PCM, as seen in the image.

The PCM requires no special programming, but one should go to the web dashboard at "roboRIO-2656-FRC.local" to check what CAN ID it is assigned. 

## External Links
 *  [CTR Buy Link](http://www.ctr-electronics.com/control-system/pcm.html)
 *  [2017 pneumatics manual](https://firstfrc.blob.core.windows.net/frc2017/pneumatics-manual.pdf)