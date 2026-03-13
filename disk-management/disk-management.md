##disk management 

------------------

1. df

Description: Displays disk space usage of mounted filesystems. df = Disk Free

syntax : df[options]

Example 

df  -h 

--------------------------------------

2.du

Description: Shows disk usage of files and directories. du = Disk Usage, sh - summary, h - human readable 

syntax : du [options] directory

Example 

du -sh foldername 

---------------------------------------

3.lsblk

Description: Lists information about all block devices (disks and partitions).

syntax : lsblk

Example 

lsblk

---------------------------------------

4.mount

Description: Mounts a filesystem to a directory.

syntax : mount device mount_point

Example 

sudo mount /dev/sdb1 /mnt

---------------------------------------------

5.umount

Description: Unmounts a mounted filesystem.

syntax : umount mount_point

Example 

sudo umount /mnt

----------------------------------------------