##user management commands 
----------------------------------

1.useradd

Description: Creates a new user account.

syntax : useradd username

Example 

useradd devuser

--------------------------------------

2.userdel

Description: Deletes a user account.

syntax : userdel username

Example 

userdel devuser

-----------------------------------------

3.usermod

Description: Modifies a user account.

syntax : usermod options username

Example 

usermod -aG developers user1

--------------------------------------------

4.passwd

Description: Sets or changes a user password.

syntax : passwd username

Example 

passwd user1

----------------------------------------------

5.id

Description: Displays user ID (UID) and group ID (GID).

syntax : id username

Example 

id user1

---------------------------------------------------

6.groups

Description: Shows groups a user belongs to.

syntax : groups username

Example 

groups user1

-----------------------------------------------------

7.whoami

Description: Displays the current logged-in user.

syntax : whoami

Example 

whoami

------------------------------------------------------

8.who

Description: Shows who is currently logged into the system.

syntax : who 

Example 

who

-------------------------------------------------------

9.w

Description: Displays logged-in users and their activities.

syntax : w

Example 

w

----------------------------------------------------------

10.last

Description: Shows the login history of users.

syntax : last

Example 

last

----------------------------------------------------------

11.su

Description: Switches to another user account.

syntax : 

su username

Example 

su root

------------------------------------------------------------

12.sudo

Description: Executes commands with superuser privileges.

syntax : sudo command 

Example 

sudo useradd testuser

------------------------------------------------------------

13.groupadd

Description: Creates a new group.

syntax : groupadd groupname

Example 

groupadd developers

------------------------------------------------------------

14.groupdel

Description: Deletes a group.

syntax : groupdel groupname

Example 

groupdel developers

-----------------------------------------------------------

15.groupmod

Description: Modifies a group.

syntax : groupmod options groupname

Example 

groupmod -n devteam developers

--------------------------------------------------------------

16.newgrp

Description: Changes the current group.

syntax : newgrp groupname

Example 

newgrp developers

--------------------------------------------------------------

17. chage

Description: Changes user password expiry information.

syntax : chage username

Example 

chage user1

--------------------------------------------------------------

18.login

Description: Logs into the system.

syntax : login username

Example 

login user1

-------------------------------------------------------------

19.logout

Description: Logs out of the current session.

syntax : logout

Example 

logout

-------------------------------------------------------------

20.passwd -l / passwd -u

Description: Locks or unlocks a user account.

syntax : passwd -l username

Example 

passwd -l username

passwd -u user1

---------------------------------------------------------------
