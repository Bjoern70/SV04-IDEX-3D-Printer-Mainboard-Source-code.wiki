
Welcome to the SV04-IDEX-3D-Printer-Mainboard-Source-code wiki!

> [!NOTE]
> You'll need a working SD-card in order to install the firmware successfully. 
> Detailed instructions can be found in the manufacturer documentation [available here](https://drive.google.com/drive/folders/1tc0MqXnaSEeSl_beIjjDwn_DYMQ2D-7F).

> [!IMPORTANT]
> Before updating the firmware: Ensure that your wrote down your current offset data.

### After the update: 

1. Clear EEPROM data: Settings -> Set hotend offset -> Initialize EEPROM
1. Enter documented X & Y offset data -> Save
1. Enter Z-Offset: Settings -> Leveling -> Enter documented Z offset -> Save
1. Run Auto-Leveling -> Save

> [!IMPORTANT]
> Ensure that you have installed the matching [display software](https://github.com/Bjoern70/SV04-Touchscreen/releases)!

### Leveling procedure: What is this colorful Mesh View screen?

This firmware uses 64 probing points in order to compensate uneven print beds. Let's explain this in the context of the leveling procedure:

| Step&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Instruction / Information | Display&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|
:----- | :--- | :--------------------------
Step 1 | First of all preheat the hot-bed to the temperature for the next filament to be used: <br> From the Main screen go to the Temp screen | ![1-1](https://github.com/user-attachments/assets/59411bae-6296-4f5f-bb4b-02911fb013e2) 
Step 2 | Go to Hot-bed screen | ![2-15](https://github.com/user-attachments/assets/f90bf98e-203b-45ae-be2a-c9d20d4caa21)
Step 3<br><br>Step 4 | Enter the temperature for the next filament to be used e.g. 60°C. <br><br> Return to temp screen | ![3-18](https://github.com/user-attachments/assets/819aa3bc-cd0a-47c8-96f8-e50fe87fb8d3)
Step 5 | Return to main screen | ![4-15](https://github.com/user-attachments/assets/3cbaa456-6bbb-4c70-97b9-3bed61646304)
Step 6 | Go to Settings screen | ![5-1](https://github.com/user-attachments/assets/7915e4b5-c11d-4d43-96fb-83cac521767a)
Step 7 | Go to Leveling screen | ![6-21](https://github.com/user-attachments/assets/1a1e0875-2d85-43e6-aaa0-8dfdc72605db)
Step 8 | Go to Tramming. <br>The printer will measure the center point and all four corners of the hot-bed. | ![7-22](https://github.com/user-attachments/assets/74d36e3e-183c-4b17-a3b3-b2295dc32d7b)
Step 9 | The display will inform you on how to turn the respective height adjustment wheels <br> below the hot-bed in order to get it adjusted horizontally. <br> 1 min means 60 secs, which is a full turn. <br>CW means clockwise, CCW means counter-clockwise. <br> Repeat tramming until all corners are plain. | ![8-57](https://github.com/user-attachments/assets/b71d71d8-f2ba-4362-bdcb-f468212f067a)
Step 10 | Return to Leveling screen | ![9-57](https://github.com/user-attachments/assets/b534f032-af1f-4bfd-8618-9e7c4b014ef2)
Step 11 | Go to Auto-Leveling | ![10-22](https://github.com/user-attachments/assets/12922a67-a6c4-4cff-abb3-6e5f6d9e5737)
Step 12 | The printer will probe all 64 measuring points. This will take a while. | ![11-38](https://github.com/user-attachments/assets/402cb70f-1bc1-403e-9ff0-ecd5afd421e9)
Step 13 | Finally the probing results are displayed. The image shows my hot-bed: <br> Each colored rectangle corresponds to a probe point on the hot-bed. <br> The numerical value is the measured height deviation to the center of the hot-bed. <br> Red colors indicate positive deviations, i.e. points that are higher than the center. <br> Green colors indicate negative deviations, i.e. points below the center. <br> The brighter a color is displayed, the greater the amount of height deviation. <br> The geometry of the print bed could be optimized by using a different print plate, <br> but this is not necessary, because the Marlin firmware will compensate measured <br> deviations within the first 2mm of printing.  <br>  <br> Continue to Leveling screen| ![12-81](https://github.com/user-attachments/assets/5bd5c06f-bc1b-4e9a-ab86-9b673db146dc)
Step 14 | One important thing left to do is to store the measured values into the EEPROM so that they can be retained after switching off the printer. | ![13-22](https://github.com/user-attachments/assets/6037889c-37c7-4fb2-9cf5-fcadeedd7cf8)



 ### Move menu: Why does my printer issue warnings?
| &nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| 
|:----- | :-----|
After a power-on the extruder positions are unknown to the firmware. The positions have to be obtained by homing. However, there might be situations where homing has to be avoided, e.g. in order not to damage the print-out still residing on the hot-bed. Additionally, in previous firmware versions it occasionally happened that extruders were moving unintended (other than ordered by the user in the move menu) and caused damage to the printer. <br> Therefore a warning sign will show up in the move menu in order to remind you to be careful when the axes have not been homed. <br> Pressing the home button willm initiate homing and remove the warning sign. | ![Sign_58](https://github.com/user-attachments/assets/c2658dcf-004b-4d95-a6be-412df7f00137)
The warning sign will disappear once all axes have been homed. | ![Homed_58](https://github.com/user-attachments/assets/5d8a9ae5-2131-4759-a221-069c705414ed)

