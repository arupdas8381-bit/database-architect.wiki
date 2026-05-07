# INSTALLATION OF ORACLE DATABASE SOFTWARE 19C
### After the complete installation of OEL (Oracle Enterprise Linux) 7.9
### Go to ‘Devices’ and select ‘Insert Guest Additions CD images’
<img width="1366" height="679" alt="image" src="https://github.com/user-attachments/assets/bfb0ee70-4b1e-45bb-bc97-b509fa074cb9" />
***

### Click on ‘Run’
<img width="536" height="347" alt="image" src="https://github.com/user-attachments/assets/c7ef3c59-23bf-40b4-a6f2-4b9adb89e6b1" />
***

### Wait for the process to end and hit Enter
<img width="502" height="416" alt="image" src="https://github.com/user-attachments/assets/16b7b9aa-6a0d-4f53-b244-d579e3b35320" />
***

### Again, go to the ‘Devices’ menu and:
#### • Choose ‘bidirectional’ option in ‘drag and drop’ segment.
#### • Choose ‘bidirectional’ option in ‘shared clipboard’ segment.
<img width="1366" height="687" alt="image" src="https://github.com/user-attachments/assets/6971117d-8176-4c94-ba0c-117529b2a044" />
<img width="1366" height="704" alt="image" src="https://github.com/user-attachments/assets/0f68fef6-8e7c-4636-89c6-cc28b514458e" />
***

### Now open a terminal and restart your machine.
#### * init 6 – For rebooting your VM
#### * init 0 – For Shutting down your VM
<img width="941" height="638" alt="image" src="https://github.com/user-attachments/assets/5c4ae2d6-b00c-49b9-aa77-6ef2cca5111b" />
<img width="603" height="337" alt="image" src="https://github.com/user-attachments/assets/21d52c44-beae-4efe-8acc-99467f86fcf9" />
***

### Now login to your machine and: Get to the ‘Devices’ menu again 
#### • Choose ‘Shared folders settings’ in the ‘Shared Folders’ option
<img width="1366" height="697" alt="image" src="https://github.com/user-attachments/assets/48f3d4c6-503c-4316-8d43-67d31a946537" />
***

### Now click on ‘+folder’ Icon
#### Select the software from the location and check on AUTOMOUNT & MAKE PERMANENT
<img width="896" height="629" alt="image" src="https://github.com/user-attachments/assets/dbeeeaa6-a3b1-402d-80f3-a89624848092" />
***

### Enable the wired for internet connectivity.
<img width="854" height="636" alt="image" src="https://github.com/user-attachments/assets/8ee12dc8-5ec0-46ae-aca9-7f9de9f70d57" />
***

### Login with “root” user.
#### Now check the connection by using ‘ping google.com’
#### Open the link given below and find the command as shown below
#### https://oracle-base.com/articles/19c/oracle-db-19c-installation-on-oracle-linux-7
<img width="875" height="661" alt="image" src="https://github.com/user-attachments/assets/4811a609-507a-4095-a9f7-feeb77bee083" />
<img width="943" height="643" alt="image" src="https://github.com/user-attachments/assets/5db5e8c4-84d2-4405-b4da-22538996b77f" />
***

### Set the password for the user.
#### Set secure Linux to “permissive” by editing the "/etc/selinux/config " file, making sure the SELINUX flag isset as follows.
<img width="972" height="645" alt="image" src="https://github.com/user-attachments/assets/68686172-6090-41ae-a275-e85ee51447e4" />
<img width="868" height="619" alt="image" src="https://github.com/user-attachments/assets/0468c37f-9bf1-453c-b607-7ed794781002" />
<img width="844" height="648" alt="image" src="https://github.com/user-attachments/assets/921af71b-f929-4134-92af-20630d2792e6" />
***

### Find the commands from the above link and execute them as follows:
<img width="835" height="637" alt="image" src="https://github.com/user-attachments/assets/f8b6f8ac-7ed9-43d5-86a2-74bef8479acc" />
***

### Use command to select the location of the software: ‘ df -h ’
<img width="882" height="653" alt="image" src="https://github.com/user-attachments/assets/962971c6-e3b5-4f7c-9994-ee0101c81f80" />
***

#### • Copy the LINUX.X64_193999_db_home.zip file to the destined location as given below.
####   • As well as change the ownership and mod for directory ‘/u01’ and ‘/u02’
<img width="854" height="637" alt="image" src="https://github.com/user-attachments/assets/6417bf32-821e-4352-81de-aef2652e08e0" />
<img width="875" height="639" alt="image" src="https://github.com/user-attachments/assets/daf0fc32-245b-413d-aa63-1dbb1bd1636c" />
<img width="868" height="637" alt="image" src="https://github.com/user-attachments/assets/6a27ce98-f679-43ec-89c2-6739545b20f7" />
<img width="897" height="651" alt="image" src="https://github.com/user-attachments/assets/961d49b4-e35a-4608-8b93-f4e2b866f2f9" />
<img width="848" height="628" alt="image" src="https://github.com/user-attachments/assets/b929c62f-b5fc-4d31-a0c9-21ebb8d76235" />
