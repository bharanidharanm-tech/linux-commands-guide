# networking commands 


1.ping 

Description : Tests Connectivity between two network devices 

syntax : ping hostname_or_ip

example 

ping google.com

---------------------

2.ifconfig

Description : Displays or configures network interfaces 

syntax : ifconfig

example 

ifconfig

----------------------

3.ip 

Description : shows or manages network interfaces and routing  ( ip - Internet Protocol)

syntax : ip [options] 

example 

ip addr

----------------------

4.netstat 

Description : Displays network connections, routing tables and statistics 

syntax : netstat[options]

example 

netstat -tuln

------------------------

5.ss 

Description : Display (ss - socket statistics )( it is modern replacment for netstat)

syntax : ss[options]

example 

ss -tuln 

------------------------

6.traceroute

Description : Shows the path packets take to reach a host.

syntax : traceroute hostname

example 

traceroute google.com 

--------------------------

7.tracepath 

Description : Traces the route to a network host 

syntax : tracepath hostname 

example 

tracepath google.com 

----------------------------

8.nslookup 

Description : Queries DNS to particular domain name or IP Address mapping 

syntax : nslookup domain_name 

example 

nslookup google.com 

-----------------------------

9.dig 

Description : Performs DNS lookups and shows detailed DNS information

syntax : dig domain_name 

example 

dig google.com 

-------------------------------

10.host 

Description : Finds the IP Address of a domain 

syntax : host domain_name 

example 

host google.com 

--------------------------------

11.hostname 

Description : Displays or sets the system hostname 

syntax: hostname 

example 

hostname 

----------------------------------

12.route 

Description : Displays or modifies the routing table 

syntax : route 

example 

route -n

-------------------------------------

13.arp 

Description : displays and modifies the ARP table (ARP - address resoultion protocol)

syntax : arp 

example 

arp -a 

--------------------------------------

14.curl 

Description : Transfers data from or to a server using URLs.

syntax : curl url 

example 

curl https://google.com 

----------------------------------------

15.wget 

Description : Downloads files from internet ( wget - world wide web GET)

syntax : wget url 

example 

wget https://bharanidharanm.com/file.zip

-----------------------------------------

16.ftp 

Description : Transfers files between computers using FTP Protocol (ftp - file transfers protocol)

syntax : ftp hostname 

example 

ftp ftp.example.com 

---------------------------------------------------

17.ssh

Description : Connects securely to a remote system ( Secure shell ) - Remote login

syntax : username@hostname 

example 

ssh user@192.168.1.0

-------------------------------------------------

18.scp 

Description : Securely copies files between systems ( secure copy protocol)

syntax : scp source destination 

example 

scp file.txt user@192.168.1.0:/home/user

---------------------------------------------------

19.telnet 

Description : Connects to a remote host using telnet protocol 

syntax : telnet hostname port 

example 

telnet google.com 80 

-------------------------------------------------

20.nmap 

Description : scans networks to discover hosts and services 

syntax : nmap target 

example 

nmap 192.168.1.0/24

--------------------------------------------------




