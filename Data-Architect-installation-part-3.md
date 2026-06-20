# INSTALLATION OF ORACLE DATABASE SOFTWARE 19C
### After the complete installation of OEL (Oracle Enterprise Linux) 7.9
### Log in to root user
#### * click on not listed
#### * enter username "root" and give password
<img width="907" height="637" alt="image" src="https://github.com/user-attachments/assets/de27ea4c-bf25-4d92-9a39-0a55567b8c96" />
<img width="1072" height="696" alt="image" src="https://github.com/user-attachments/assets/2241e343-6972-479d-8b3b-a88f7114d819" />
<img width="1087" height="715" alt="image" src="https://github.com/user-attachments/assets/7f6008e5-6ba4-496c-b904-c16f0c0baadf" />
***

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

### Run yum installer step by step.
#### 1. check the connection by using ‘ping google.com’
#### 2. Open the link given below and find the command as shown below
#### https://oracle-base.com/articles/19c/oracle-db-19c-installation-on-oracle-linux-7
<img width="875" height="661" alt="image" src="https://github.com/user-attachments/assets/4811a609-507a-4095-a9f7-feeb77bee083" />
<img width="967" height="682" alt="image" src="https://github.com/user-attachments/assets/8ffa2af6-c03d-4ba8-afc8-45896ea7df21" />
***

### 3. Set the password for oracle.
<img width="881" height="647" alt="image" src="https://github.com/user-attachments/assets/08d25679-2ac4-4e1e-947a-ea5df05a1ea4" />
***

### 4. Set secure Linux to “permissive” by editing the "/etc/selinux/config " file, making sure the SELINUX flag isset as follows.
<img width="890" height="647" alt="image" src="https://github.com/user-attachments/assets/9fe0658a-2342-4915-809d-472db74944aa" />
<img width="1045" height="676" alt="image" src="https://github.com/user-attachments/assets/8097aa30-4fd0-4ac6-9d4f-dba47c177765" />
<img width="952" height="647" alt="image" src="https://github.com/user-attachments/assets/464722b1-60e1-459d-a730-da26523862fa" />
***

### 5. Stop firewalled and disable it
#### * # systemctl stop firewalld
#### * # systemctl disable firewalld
<img width="942" height="716" alt="image" src="https://github.com/user-attachments/assets/a2f119bf-836e-4601-ab11-bb81dafba6d6" />
***

### 6. Make directory "/u01/app/oracle/product/19.0.0/dbhome_1"
<img width="997" height="672" alt="image" src="https://github.com/user-attachments/assets/a3a603bd-d843-47ac-96fe-bf51dd7ef8be" />
***

### 7. Now enter "df -h" 
### 8. Run "/media/sf_Downloads"
<img width="907" height="657" alt="image" src="https://github.com/user-attachments/assets/1b08452a-f884-4d0a-b697-99f4a64567a8" />
<img width="945" height="652" alt="image" src="https://github.com/user-attachments/assets/5089b12b-9ae9-4b5d-b493-461d8e89f6a0" />
***

### 9. unzip "LINUX.X64_193000_db_home.zip" file inside "/u01/app/oracle/product/19.0.0/dbhome_1" directory
<img width="920" height="612" alt="image" src="https://github.com/user-attachments/assets/1a61dfe3-db52-4616-a412-d1f5c2e04cb9" />
<img width="875" height="632" alt="image" src="https://github.com/user-attachments/assets/c4428574-517e-4b28-9c52-ec5485da2552" />
***

### 10. Give permission
#### * chown -R oracle:oinstall /u01
#### * chmod -R 775 /u01
<img width="996" height="660" alt="image" src="https://github.com/user-attachments/assets/08e0fecb-5f28-44e8-81ea-f539d478c212" />
***

### 11. Restart and login with "oracle" user
<img width="862" height="632" alt="image" src="https://github.com/user-attachments/assets/9f84c1d3-0b86-403e-a48b-540a1b8c039a" />
<img width="962" height="682" alt="image" src="https://github.com/user-attachments/assets/fe6ce532-3809-4e76-b185-573f62936870" />
<img width="867" height="657" alt="image" src="https://github.com/user-attachments/assets/b79e76d2-c97a-4f9a-a5fd-ca885a91ad65" />
***

### 12. Now open terminal and open "/u01/app/oracle/product/19.0.0/dbhome_1" directory
<img width="890" height="650" alt="image" src="https://github.com/user-attachments/assets/5aa17958-deeb-4749-b9fd-9bf785be24ed" />
***

### 13. Run "runInstaller" file
<img width="862" height="632" alt="image" src="https://github.com/user-attachments/assets/440b895a-1d0e-4615-a578-6f8be73aa2ab" />
***

### 14. setup oracle database 
#### step 1
<img width="852" height="635" alt="image" src="https://github.com/user-attachments/assets/88c01ded-ff74-44b4-bd05-225ab4b2399d" />
***

#### step 2
<img width="905" height="666" alt="image" src="https://github.com/user-attachments/assets/a8dfd02a-a340-4b97-bc6a-d4b5dfd7b0bd" />
***

#### step 3
<img width="866" height="632" alt="image" src="https://github.com/user-attachments/assets/60c8b74c-4383-45f6-b487-3cde5114b8ee" />
***

#### step 4
<img width="852" height="637" alt="image" src="https://github.com/user-attachments/assets/d3c3edc1-2df5-4eba-8df9-974cc2eda4c5" />
***

#### step 5
<img width="947" height="645" alt="image" src="https://github.com/user-attachments/assets/8d362c62-3e4a-4a4d-b10c-0eb9883b5e06" />
***

#### step 6
<img width="857" height="690" alt="image" src="https://github.com/user-attachments/assets/50ea82b3-0daf-4527-9048-6b3662cc6986" />
***

#### step 7
<img width="901" height="667" alt="image" src="https://github.com/user-attachments/assets/696e6fdd-0ec2-4cad-b74a-14b1eb26c6cd" />
***

#### step 8
<img width="970" height="672" alt="image" src="https://github.com/user-attachments/assets/3f870fc4-ac45-49b0-bed4-7f07e55fa7ba" />
<img width="872" height="640" alt="image" src="https://github.com/user-attachments/assets/dd8cbde7-6dcf-4a5c-9fe6-dfb8432c2c7f" />
***

#### step 9 click install
<img width="747" height="560" alt="image" src="https://github.com/user-attachments/assets/6dbd299b-ce44-4644-ba9a-9065e9165117" />
<img width="961" height="701" alt="image" src="https://github.com/user-attachments/assets/760af8fa-4a74-471c-bc38-909d6f53e024" />


















