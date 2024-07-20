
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

### What does this colorful screen mean?

This firmware uses 64 probing points in order to compensate uneven print beds. Let's explain this in the context of leveling:
1. Preheat the hot-bed to the temperature for the next filament to be used: 
Step 1: From the main screen go to Temp screen
![1-1](https://github.com/user-attachments/assets/59411bae-6296-4f5f-bb4b-02911fb013e2)

Step 2: Go to Hot-bed screen
![2-15](https://github.com/user-attachments/assets/f90bf98e-203b-45ae-be2a-c9d20d4caa21)

Step 3+4: Enter the temperature for the next filament to be used e.g. 60°C and return to temp screen
![3-18](https://github.com/user-attachments/assets/819aa3bc-cd0a-47c8-96f8-e50fe87fb8d3)

Step 5: Return to main screen
![4-15](https://github.com/user-attachments/assets/3cbaa456-6bbb-4c70-97b9-3bed61646304)

Step 6: Go to Settings screen
![5-1](https://github.com/user-attachments/assets/7915e4b5-c11d-4d43-96fb-83cac521767a)

Step 7: Go to Leveling screen
![6-21](https://github.com/user-attachments/assets/1a1e0875-2d85-43e6-aaa0-8dfdc72605db)

Step 8: Go to Tramming. The printer will measure the center point and all four corners of the hot-bed. 
![7-22](https://github.com/user-attachments/assets/74d36e3e-183c-4b17-a3b3-b2295dc32d7b)

Step 9: The display will inform you on how to turn the respective height adjustment wheels below the hot-bed in order to get it adjusted horizontally. 1 min means 60 secs, which is a full turn. CW means clockwise. CCW means counter-clockwise. Repeat tramming until all corners are plain.
![8-57](https://github.com/user-attachments/assets/b71d71d8-f2ba-4362-bdcb-f468212f067a)

Step 10: Return to Leveling screen
![9-57](https://github.com/user-attachments/assets/680c7ff8-6430-47c2-953b-93737550a3ae)



### More documentation to be added later...

![21_preview](https://github.com/Bjoern70/SV04-IDEX-3D-Printer-Mainboard-Source-code/assets/72707632/052723af-5c5a-456a-9000-86e02c8a674a)
![58_preview](https://github.com/Bjoern70/SV04-IDEX-3D-Printer-Mainboard-Source-code/assets/72707632/41bd9087-fee1-4ee1-9e8c-a4bbd0b02cad)
