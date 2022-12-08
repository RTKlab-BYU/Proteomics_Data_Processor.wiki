



# Restore or migrate data
## System/Supplements files
### What are system files:
System files are supporting files outside the docker image, including backup schedule, all processing, and visualization app installation & presets & icons, etc. 
These files are stored inside the "systemfiles" folder in primary_storage.

### How it is backed up:
On the system setting page (inside settings), the user determines which storage device is used to back up the system files as shown below. System file backup was performed daily in a weekly replaced fashion, e.g., everyday system will create a new 7z file called "backup_Dayname.7z" (Dayname would be Monday, Tuesday, etc) and replace the one with the same name created a week ago.
![image](https://user-images.githubusercontent.com/77813931/206517821-aa2459ba-8a80-4cab-b0c2-87fd68e51254.png)

### How it is restored:
In the event of needing to restore the systemfiles (device failed, device migration, user errors, etc.), go to he system setting page (inside settings), choose the source device (where the backup is stored), Action type "Restore system file from backup" and how many days prior in the parameters ("-1" would mean the previous day. e.g., a "-1" setting on a Tuesday would mean restoring backup_Monday.7z. "0" is tricky as it depends on where the restoration happened after or before the backup so that it can be restoring today's backup or last week's backup).
![image](https://user-images.githubusercontent.com/77813931/206526828-fcbadb57-0214-4251-be8b-90b7be84826d.png)
Once you click to start the process, it will pop up the result (Everything is ok) or error. This message is also recorded in the log.







