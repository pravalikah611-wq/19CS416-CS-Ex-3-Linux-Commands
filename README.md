# 19CS416-CS-Ex-3-Linux-Commands

**Linux** is an open-source operating system, and its kernel is the heart of the OS, facilitating communication between hardware and software. One of the key advantages of Linux is its customizability; developers can modify the Linux kernel to create their own tailored operating systems.

## Linux Commands

Linux commands are executed in the terminal, which is case-sensitive. This guide covers some basic and advanced commands used in Linux.

### 1. `ls` Command

The `ls` command is used to display a list of contents in a directory.

**Syntax:** 
```bash
ls
```

**Output:**
<img width="438" height="82" alt="image" src="https://github.com/user-attachments/assets/e40df611-8866-4a09-8500-aba2b2a5bc9f" />


### 2. `pwd` Command

The `pwd` command displays the location of the current working directory.

**Syntax:**
```bash
pwd
```

**Output:**
<img width="637" height="75" alt="image" src="https://github.com/user-attachments/assets/ac7b1cec-d0c4-405d-85e2-a5631994ccb5" />


### 3. `mkdir` Command

The `mkdir` command is used to create a new directory.

**Syntax:**
```bash
mkdir <directory_name>
```

**Output:**



### 4. `rmdir` Command

The `rmdir` command is used to delete a directory.

**Syntax:**
```bash
rmdir <directory_name>
```

**Output:**

<img width="601" height="61" alt="image" src="https://github.com/user-attachments/assets/c6338c32-29cd-4d9a-95c0-1fa50ae907b9" />


### 5. `cd` Command

The `cd` command is used to change the current directory.

**Syntax:**
```bash
cd <directory_name>
```

**Output:**

<img width="598" height="88" alt="image" src="https://github.com/user-attachments/assets/fcd6fde0-243c-48ec-9c65-4b335784bd0b" />


### 6. `cat` Command

The `cat` command is used to create, display, and concatenate files.

**Syntax:**
```bash
cat [OPTION]... [FILE]...
```

**Output:**

<img width="607" height="165" alt="image" src="https://github.com/user-attachments/assets/717df356-80e4-4ae8-a4a8-2c5fcbbf3833" />


### 7. `cp` Command

The `cp` command is used to copy files or directories.

**Syntax:**
```bash
cp <source_file> <destination_file>
```

**Output:**

<img width="628" height="160" alt="image" src="https://github.com/user-attachments/assets/796b59b3-1fa0-4ae9-b7c2-9233438ad3b0" />


### 8. `gedit` Command

`gedit` is a general-purpose text editor used to create and edit text files.

**Syntax:**
```bash
gedit <file_name>
```

**Output:**

<img width="240" height="42" alt="image" src="https://github.com/user-attachments/assets/47116ff9-5f08-45d4-a8eb-68e17ef45506" />


### 9. `su` Command

The `su` command provides administrative access to another user.

**Syntax:**
```bash
su <username>
```

**Output:**

<img width="302" height="148" alt="image" src="https://github.com/user-attachments/assets/ff162301-8227-499b-88a5-21b3bb643098" />


### 10. `mv` Command

The `mv` command is used to move a file or directory from one location to another.

**Syntax:**
```bash
mv <file_name> <directory_path>
```

**Output:**

<img width="377" height="322" alt="image" src="https://github.com/user-attachments/assets/5624fda7-9eae-4c14-b8b8-9cc42123ca40" />


### 11. `rename` Command

The `rename` command is used to rename files.

**Syntax:**
```bash
rename 's/old-name/new-name/' <files>
```

**Output:**

<img width="316" height="58" alt="image" src="https://github.com/user-attachments/assets/778f9c96-81e6-43e9-a30d-7c2c8a05768e" />


### 12. `head` Command

The `head` command displays the first 10 lines of a file.

**Syntax:**
```bash
head <file_name>
```

**Output:**

<img width="426" height="202" alt="image" src="https://github.com/user-attachments/assets/73177b89-500c-4fe2-8e73-8ce71385edc2" />


### 13. `tail` Command

The `tail` command displays the last 10 lines of a file.

**Syntax:**
```bash
tail <file_name>
```

**Output:**

<img width="425" height="185" alt="image" src="https://github.com/user-attachments/assets/fc49e7e7-08a2-4dd6-af6a-71ee36a9b98a" />


### 14. `id` Command

The `id` command displays the user ID (UID) and group ID (GID).

**Syntax:**
```bash
id
```

**Output:**

<img width="1116" height="80" alt="image" src="https://github.com/user-attachments/assets/dab25e0d-0337-4236-a996-1634eece6045" />


### 15. `grep` Command

The `grep` command is used to search for a pattern within files.

**Syntax:**
```bash
command | grep <search_word>
```

**Output:**

<img width="416" height="78" alt="image" src="https://github.com/user-attachments/assets/dcc1efb4-6da1-4459-bfdd-703930033735" />


### 16. `tr` Command

The `tr` command is used to translate or delete characters.

**Syntax:**
```bash
command | tr <old> <new>
```

**Output:**

<img width="442" height="223" alt="image" src="https://github.com/user-attachments/assets/59033115-a6fe-4109-a539-1fe7a22c17cc" />


### 17. `chmod` Command

The `chmod` command is used to change the access mode (permissions) of a file.

**Syntax:**
```bash
chmod <options> <permissions> <file_name>
```

**Output:**

<img width="242" height="52" alt="image" src="https://github.com/user-attachments/assets/142e1acd-219a-49f1-bdaa-d7793a6655fd" />


### 18. `tar` Command

The `tar` command is used to create or extract archive files.

**Syntax:**
```bash
tar [options] [archive-file] [files_to_archive]
```

**Output:**
<img width="343" height="78" alt="image" src="https://github.com/user-attachments/assets/492e65c4-d562-4731-9e5c-143a846b846b" />


### 19. `chown` Command

The `chown` command is used to change the ownership of a file.

**Syntax:**
```bash
chown <owner_name> <file_name>
```

**Output:**
<img width="306" height="50" alt="image" src="https://github.com/user-attachments/assets/12c82b5b-0465-45fb-a115-df8a7b537391" />


### 20. `make` Command

The `make` command is used to build and maintain groups of programs.

**Syntax:**
```bash
make [-f makefile] [options] [targets]
```

**Output:**
<img width="382" height="176" alt="image" src="https://github.com/user-attachments/assets/1e36250a-f864-42f2-8474-1edc12d17c16" />


### 21. `ifconfig` Command

The `ifconfig` command is used to configure network interfaces.

**Syntax:**
```bash
ifconfig [options] [interface]
```

**Output:**



### 22. `chmod 777` Command

The `chmod 777` command gives read, write, and execute permissions to the owner, group, and others.

**Syntax:**
```bash
chmod 777 <file_name>
chmod -R 777 /path/to/file/or/folder
```

**Output:**




### 23. `host` Command

The `host` command is used to display the IP address for a given domain name.

**Syntax:**
```bash
host <domain_name> or <ip_address>
```

**Output:**

<img width="707" height="415" alt="image" src="https://github.com/user-attachments/assets/f13b597d-9d26-43c0-b3eb-883754514d61" />


### 24. `gzip` Command

The `gzip` command is used to compress files, replacing the original file with a compressed one with a `.gz` extension.

**Syntax:**
```bash
gzip <file1> <file2> <file3>...
```

**Output:**

<img width="237" height="55" alt="image" src="https://github.com/user-attachments/assets/daeeff7d-7c6f-40ee-af3c-c069cab4294c" />


### 25. `sort` Command

The `sort` command is used to sort the contents of a file alphabetically.

**Syntax:**
```bash
sort <file_name>
```

**Output:**
<img width="536" height="227" alt="image" src="https://github.com/user-attachments/assets/5ba308f8-0da6-42e2-bebb-6ba97c59e19e" />


### 26. `cal` Command

The `cal` command displays the current month's calendar with the current date highlighted.

**Syntax:**
```bash
cal
```

**Output:**
<img width="457" height="332" alt="image" src="https://github.com/user-attachments/assets/e6372748-dc8d-4a02-9612-bf34c44d59aa" />


### 27. `clear` Command

The `clear` command clears the terminal screen.

**Syntax:**
```bash
clear
```

**Output:**



### 28. `mail` Command

The `mail` command is used to send emails from the command line.

**Syntax:**
```bash
mail
```

**Output:**
<img width="562" height="182" alt="image" src="https://github.com/user-attachments/assets/dc12d2f6-8de4-47ff-a823-97a1c4327b57" />


### 29. `df` Command

The `df` command displays the disk space usage of file systems.

**Syntax:**
```bash
df
```

**Output:**
<img width="606" height="116" alt="image" src="https://github.com/user-attachments/assets/2b3b5c58-9115-4a07-9751-1dac7f6af685" />


### 30. `find` Command

The `find` command is used to search for files in a directory hierarchy.

**Syntax:**
```bash


find <directory> -name <file_name>
```




**Output:**
<img width="435" height="206" alt="image" src="https://github.com/user-attachments/assets/013f45ff-45ae-4d4e-890c-52f7e5c48e6d" />

Result:

Linux commands are executed in the linux terminal successfully.



## Result
