### Firmware update process:

Detailed instructions can be found in [Sovol's How-To documentation](https://drive.google.com/drive/folders/1tc0MqXnaSEeSl_beIjjDwn_DYMQ2D-7F). <BR>
[This video shows the firmware update process](https://www.youtube.com/watch?v=yQpjAJxdW_s&t=105s). 

> [!NOTE]
> You'll need a working SD-card in order to install the firmware successfully. 
> ### Best practices for SD-cards:
> * Maximum capacity 8GB
> * FAT32, 4096 sector size
> * One partition only
> <br>
> In case of problems using a Linux Live Distro might help to get your card formatted properly.

> [!NOTE]
> Several users have reported update issues related to the filename “firmware.bin,” which were resolved by renaming the firmware file to three-digit names such as “aaa.bin,” “aab.bin,” “aac.bin,” and so on. It’s worth trying this before buying a new SD card.

> [!IMPORTANT]
> Before updating the firmware: Ensure that you wrote down your current offset data.

### After the update: 

1. Clear EEPROM data: Settings -> Set hotend offset -> Initialize EEPROM
1. Enter documented X & Y offset data -> Save
1. Enter Z-Offset: Settings -> Leveling -> Enter documented Z offset -> Save
1. Run Auto-Leveling -> Save

> [!IMPORTANT]
> Ensure that you have installed the matching [display software!](https://github.com/Bjoern70/SV04-Touchscreen/releases)