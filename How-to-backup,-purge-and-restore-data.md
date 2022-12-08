



# Restore or migrate data
## System/Supplements files
### What are system files:
System files are supporting files outside the docker image, including backup schedule, all processing, and visualization app installation & presets & icons, etc. 
These files are stored inside the "systemfiles" folder in primary_storage.

### How it is backed up:
On the admin page, the user determines which storage device is used to back up the system files as shown below. System file backup was performed daily in a weekly replaced fashion, e.g., everyday system will create a new 7z file called "backup_Dayname.7z" (Dayname would be Monday, Tuesday, etc) and replace the one with the same name created a week ago.
![image](https://user-images.githubusercontent.com/77813931/206517821-aa2459ba-8a80-4cab-b0c2-87fd68e51254.png)
