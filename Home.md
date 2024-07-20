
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

### So what does this colorful screen mean?

This firmware uses 64 probing points in order to compensate uneven print beds. But let's start with the process of leveling:
1. Preheat the print bed to the bed temperature for the next filament to be used: 

![Doku_1](https://github.com/user-attachments/assets/8bdc3171-4ba3-4d4f-836a-d753568f2611)

2. Adjust the corners using tramming: After measuring the center and all four corners of the print bed the display will inform on how to turn the respective height adjustment wheels below the print bed in order to get a plain print bed. Repeat tramming until all corners are plain.
1 min = 60 sec = one full turn 
CW = clockwise , CCW = leftwise) 

![Doku_57](https://github.com/user-attachments/assets/c87fb433-0dc0-4548-b5fa-c9824ea09ef9)


### More documentation to be added later...

![21_preview](https://github.com/Bjoern70/SV04-IDEX-3D-Printer-Mainboard-Source-code/assets/72707632/052723af-5c5a-456a-9000-86e02c8a674a)
![58_preview](https://github.com/Bjoern70/SV04-IDEX-3D-Printer-Mainboard-Source-code/assets/72707632/41bd9087-fee1-4ee1-9e8c-a4bbd0b02cad)
