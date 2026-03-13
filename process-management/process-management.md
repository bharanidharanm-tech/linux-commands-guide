# process-management commands 

-----------------------------

1.ps

Description : Displays current running processes 

syntax : ps[options]

Example 

ps -ef

------------------------------

2.top 

Description : Displays real-time system processes and resource usage.

syntax : top

Example 

top 

--------------------------------

3.htop 

Description: Interactive process viewer (enhanced version of top).

syntax : htop 

Example 

htop 

-------------------------------

4.kill 

Description : Terminates a process using its Process ID (PID).

syntax : kill PID

Example 

kill 1234 

---------------------------------

5.killall

Description : Terminates processes by name.

syntax : killall process_name 

Example 

killall firefox

-----------------------------------

6.pkill

Description : Kills processes based on name or attributes.

syntax : pkill process_name

Example 

pkill chrome

-------------------------------------

7.pgrep 

Description: Finds process IDs based on process name.

syntax : pgrep process_name

Example 

pgrep nginx

----------------------------------------

8.nice

Description: Starts a process with a specified priority.

syntax : nice -n priority command

Example 

nice -n 10 ./script.sh

-----------------------------------------

9.renice

Description: Changes priority of a running process.

syntax : renice priority PID

Example 

renice 5 1234

-------------------------------------------

10.bg

Description: Resumes a suspended job in the background.

syntax : bg job_id

Example 

bg %1

---------------------------------------------

11.fg

Description: Brings a background job to the foreground.

Syntax : fg job_id

Example 

fg %1

----------------------------------------------

12.jobs

Description: Displays active jobs in the current shell.

syntax : jobs

Example 

jobs

-------------------------------------------------

13.nohup

Description: Runs a command immune to hangups (continues after logout).

syntax : nohup command &

Example 

nohup python app.py &

---------------------------------------------------
14.watch

Description: Executes a command repeatedly and shows output.

syntax : watch command

Example 

watch ls

----------------------------------------------------

15.uptime

Description: Shows how long the system has been running and load average.

syntax : uptime 

Example 

uptime

--------------------------------------------------------

16.free

Description : Displays memory usage.

syntax : free[options]

Example 

free -m

-----------------------------------------------------------
17.vmstat

Description : Displays system performance statistics

syntax : vmstat

Example 

vmstat 2

-----------------------------------------------------------

18.iostat

Description: Reports CPU and disk I/O statistics.

syntax : iostat

Example 

iostat

------------------------------------------------------------

19.pidof

Description: Finds the PID of a running program.

syntax : pidof process_name

Example  

pidof nginx

---------------------------------------------------------

20.time

Description: Measures how long a command takes to execute.

Syntax : time command

Example 

time ls

----------------------------------------------------------

