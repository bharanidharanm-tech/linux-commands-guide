# File Management Commands 

1.touch 

Description : Creats an empty file 

syntax : touch filename 

example 

touch file.txt

--------------------

2.mkdir

Description : Creates a new Directory 

syntax : mkdir directory_name 

example 

mkdir projects 

-----------------------

3.rmdir

Description : removes and empty directory 

syntax : rmdir directory_name 

example 

rmdir oldfolder 

------------------------

4.cp 

Description : copies files or directories 

syntax : cp source destination 

example 

cp file.txt backup.txt

-------------------------

5.mv 

Description : Moves or renames files or directories 

syntax : mv source destination 

example 

mv file.txt newfile.txt

-----------------------------
6.rm 

Description : Remove files or directories 

syntax : rm filename 

example 

rm file.txt

------------------------------

7.cat

Description : displays the contents of a file 

syntax : cat filename 

example cat file.txt

-------------------------------

8.less

Description : Displays file contents page by page 

syntax : less filename

example

less largefile.txt

--------------------------------

9.more 

Description : Display file contents one screen at a time 

syntax : more filename 

example 

more file.txt

-------------------------------

10.head 

Description :Displays the first few lines of a file 

syntax : head filename 

example 

head file.txt

-------------------------------

11.tail

Description : Display the last few lines of a file 

syntax : tail filename 

example 

tail file.txt 

-------------------------------

12.wc

Description : Counts lines, words, character in a file 

syntax : wc filename 

example 

wc file.txt

---------------------------------

13.sort 

Description : Sorts line in a file 

syntax : sort filename 

example 

sort names.txt

----------------------------------

14.uniq

Description: Removes duplicates lines from a file 

syntax : uniq filename 

example 

uniq names.txt 

-----------------------------

15.cut 

Description : Extracts specific columns from a file 

syntax : cut [options] filename

example 

cut -d "," -f1 data.csv

------------------------------

16.stat

Description : Displays detailed information about a file 

syntax : stat filename 

example 

stat file.txt

--------------------------------
17.file 

Description : Determines the type of a file 

syntax : file filename 

example 

file document.txt 

--------------------------------
18.ln 

Description : Creates links between files 

syntax : ln source link_name 

example 

ln file_txt link.txt

-------------------------------------

19.basename 

Description : Extracts the filename from a path 

syntax : basename path 

example 

basename/home/user/file.txt

-------------------------------------

20.dirname 

Description : Extracts the directory path from a file path 

syntax : dirname path 

example 

dirname /home/user/file.txt

-------------------------------------------