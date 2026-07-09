# Step 1: Specify an Instance Identifier (SID)
<img width="1207" height="710" alt="image" src="https://github.com/user-attachments/assets/6d810743-a999-411e-a70a-df639d9b91d8" />
<img width="1227" height="840" alt="image" src="https://github.com/user-attachments/assets/3fd11857-8393-4454-bb82-135534659443" />
<img width="1127" height="635" alt="image" src="https://github.com/user-attachments/assets/74a22283-1f9d-4fcc-a308-5aa22efd4a6a" />
***

# Step 2: Ensure That the Required Environment Variables Are Set
<img width="1367" height="480" alt="image" src="https://github.com/user-attachments/assets/de313631-57e7-4af7-81f4-1ddd0926a2c1" />
<img width="1147" height="252" alt="image" src="https://github.com/user-attachments/assets/3708064f-29dd-45a7-9c9b-cb049fd7709a" />
<img width="1221" height="446" alt="image" src="https://github.com/user-attachments/assets/db263d46-2f99-4434-bde7-d5a1c8cca812" />
<img width="952" height="112" alt="image" src="https://github.com/user-attachments/assets/d9166b04-1cc7-4f78-a262-e6cf1cdebecb" />
<img width="1582" height="842" alt="image" src="https://github.com/user-attachments/assets/1ff5bc6a-3711-4b2b-bf8f-09f50b100511" />
***

# Step 3: make directory
<img width="1586" height="562" alt="image" src="https://github.com/user-attachments/assets/eb84687b-d30d-40eb-8696-6335f46f1f90" />
***

# Step 4: create password file
<img width="1002" height="286" alt="image" src="https://github.com/user-attachments/assets/e46fd819-3211-40b6-848b-9343d7e9dace" />
***

# Step 5: startup with nomount
<img width="1182" height="452" alt="image" src="https://github.com/user-attachments/assets/4eb57ed5-737f-43a2-be93-014293e8f47d" />
***

# Step 6: cat initprodm.ora file
<img width="1540" height="767" alt="image" src="https://github.com/user-attachments/assets/ac3a6e35-8883-4575-bfdc-c7880ee735d5" />
***

# Step 7: create database
   #### CREATE DATABASE orclm
   #### USER SYS IDENTIFIED BY sys_password
   #### USER SYSTEM IDENTIFIED BY system_password
   #### LOGFILE GROUP 1 ('/u01/app/oracle/oradata/ORCLM/redo01.log') SIZE 100M,
         ####   GROUP 2 ('/u01/app/oracle/oradata/ORCLM/redo02.log') SIZE 100M,
         ####   GROUP 3 ('/u01/app/oracle/oradata/ORCLM/redo03.log') SIZE 100M
   #### MAXLOGFILES 5
   #### MAXLOGMEMBERS 5
   #### MAXLOGHISTORY 1
   #### MAXDATAFILES 100
   #### CHARACTER SET US7ASCII
   #### NATIONAL CHARACTER SET AL16UTF16
   #### EXTENT MANAGEMENT LOCAL
   #### DATAFILE '/u01/app/oracle/oradata/ORCLM/system01.dbf' SIZE 325M REUSE
   #### SYSAUX DATAFILE '/u01/app/oracle/oradata/ORCLM/sysaux01.dbf' SIZE 325M REUSE
   #### DEFAULT TABLESPACE users
   ####    DATAFILE '/u01/app/oracle/oradata/ORCLM/users01.dbf'
   ####    SIZE 500M REUSE AUTOEXTEND ON MAXSIZE UNLIMITED
   #### DEFAULT TEMPORARY TABLESPACE tempts1
   ####    TEMPFILE '/u01/app/oracle/oradata/ORCLM/temp01.dbf'
   ####    SIZE 20M REUSE
   #### UNDO TABLESPACE UNDOTBS1
   ####    DATAFILE '/u01/app/oracle/oradata/ORCLM/undotbs01.dbf'
   ####    SIZE 200M REUSE AUTOEXTEND ON MAXSIZE UNLIMITED;
<img width="1510" height="570" alt="image" src="https://github.com/user-attachments/assets/9825414a-6675-4638-9b0f-08111d747d10" />
<img width="1422" height="770" alt="image" src="https://github.com/user-attachments/assets/106539c9-60a3-413c-8f5d-dda4dd2a1203" />
***

# Step 8: Give permission
<img width="971" height="360" alt="image" src="https://github.com/user-attachments/assets/85bba8d1-f869-4d38-9d85-71772627b3fb" />
***

# Step 9: Execute
<img width="1232" height="457" alt="image" src="https://github.com/user-attachments/assets/b289ad7a-e48b-45b9-9bbd-8e59fc27a8c0" />
<img width="1087" height="477" alt="image" src="https://github.com/user-attachments/assets/fb4ca1cd-04a2-48d3-961e-c256bbfb1027" />
***

# Step 10: Run script in sql promt
#### @?/rdbms/admin/catalog.sql
#### @?/rdbms/admin/catproc.sql
<img width="947" height="142" alt="image" src="https://github.com/user-attachments/assets/d178326e-dd6b-40c9-b81a-a7e607bbd1bb" />
<img width="1482" height="777" alt="image" src="https://github.com/user-attachments/assets/881345b5-d65f-4acc-92d4-9e9523f66740" />
<img width="631" height="152" alt="image" src="https://github.com/user-attachments/assets/e71fe2bb-b8dc-44b5-ae13-c8ba7e29ada7" />
<img width="1382" height="757" alt="image" src="https://github.com/user-attachments/assets/e8501a0f-65ca-424d-a463-c795053b08a8" />