# permissions commands 

1.ls -l
 
Description : Displays file permissions,owner,group and file details 

Syntax : ls -l

Example 

ls -l file.txt

-----------------------------

2.chmod 

Description : Change file or directory permissions (chmode - change mode)

syntax : chmod permissions filename 

Example 

chmod 755 files.sh

------------------------------

3.chmod 

Description : change permissions using symbols 

syntax : chmod [who][+/-/=][permission] file

Example 

chmod u+x script.sh

-------------------------------

4.chown 

Description : changes file owner 

syntax : chown owner filename 

Example 

chown user1 file.txt

--------------------------------

5.chgrp 

Description : Changes group ownership of a file 

syntax : chgrp groupname filename 

Example 

chgrp developers file.txt

-----------------------------------
6.umask 

Description : set default permissions for newely created files

syntax : umask

Example 

umask 022

------------------------------------

7.getfacl

Description : Display Access control List(ACL)permissions

syntax : getfacl filename 

Example 

getfacl file.txt

--------------------------------------

8.setfacl

Description : sets ACL permissions for files 

syntax : setfacl -m user:username:permissions file

Example 

setfacl -m u:user1:rwx file.txt

------------------------------------------
9.stat

Description : Displays detailed file information including permissions.

syntax : stat filename

Example 

stat file.txt

----------------------------------------

10.id

Description: Shows user ID, group ID, and group memberships.

syntax : id 

Example 

id username 

-----------------------------------------

11.groups

Description: Displays groups a user belongs to.

syntax : groups

Example 

groups user1

---------------------------------------------

12.su

Description: Switch user account.

syntax : su username

Example 

su root

----------------------------------------------

13.sudo

Description: Executes commands with superuser privileges.

syntax : sudo command

Example 

sudo chmod 777 file.txt

-------------------------------------------------

14.passwd

Description: Changes user password.

syntax : passwd username

Example 

passwd user1

------------------------------------------------

15.useradd

Description: Creates a new user account.

syntax : useradd username

Example 

useradd devuser

-------------------------------------------------
16.userdel

Description: Deletes a user account.

syntax : userdel username

Example 

userdel devuser

--------------------------------------------------

17.usermod

Description: Modifies a user account.

syntax : usermod options username

Example 

usermod -aG developers user1

----------------------------------------------------

18.groupadd

Description: Creates a new group.

Syntax : groupadd groupname

Example 

groupadd developers

----------------------------------------------------

19.groupdel

Description : deletes a group

syntax : groupdel groupname

Example 

groupdel developers

---------------------------------------------------

20.groupmod

Description: Modifies a group.

syntax : groupmod options groupname

Example 

groupmod -n devteam developers

---------------------------------------------------
