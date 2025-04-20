> [!NOTE]
> You'll need a working SD-card in order to install the firmware successfully. 
> Detailed instructions can be found in the manufacturer documentation [available here](https://drive.google.com/drive/folders/1tc0MqXnaSEeSl_beIjjDwn_DYMQ2D-7F).
> ### Best practices for working SD-cards:
> * Maximum capacity 8GB
> * FAT32, 4096 sector size
> * One partition only

> [!IMPORTANT]
> Before updating the firmware: Ensure that you wrote down your current offset data.

### After the update: 

1. Clear EEPROM data: Settings -> Set hotend offset -> Initialize EEPROM
1. Enter documented X & Y offset data -> Save
1. Enter Z-Offset: Settings -> Leveling -> Enter documented Z offset -> Save
1. Run Auto-Leveling -> Save

> [!IMPORTANT]
> Ensure that you have installed the matching [display software](https://github.com/Bjoern70/SV04-Touchscreen/releases)!