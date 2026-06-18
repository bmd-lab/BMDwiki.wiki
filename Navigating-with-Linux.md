# 🧭 Navigating with Linux

## 🖥️ What is the Shell?

The **shell** is a program that takes commands from your keyboard and gives them to the operating system to perform. In the early days of computing, it was the only way to interact with Linux systems.

Today, while most systems offer **graphical user interfaces (GUIs)**, Linux still relies heavily on the **command line interface (CLI)** — especially for programming, automation, and science.

On most Linux systems, the shell program is called **Bash**, which stands for **Bourne Again SHell** 🐚. It’s an improved version of the original Unix shell (`sh`), and it’s the most common shell used today.

> ⚠️ **Pro tip:** If you run a command by mistake or it’s taking too long, press `Ctrl + C` to cancel it. This works in most terminal environments.

---

## 🛠️ Important Commands

Commands are typed into the terminal and executed by pressing `Enter`.  
In these tutorials, we’ll use a `$` symbol to indicate a command you should type — **but don’t include the `$` when you copy-paste!**

💡 If you installed Ubuntu from [**Tutorial 1**](https://github.com/bmd-lab/tutorials/wiki/Installing-Linux-on-Windows), your prompt will look like:

```bash
$ 
```

---

### 📍 `pwd` – Print Working Directory

Shows your current location in the filesystem.

```bash
$ pwd  
/User/home/
```

---

### 📂 `ls` – List

Lists all files and folders in the current directory.

```bash
$ ls  
FolderA/ FolderB/ FolderC/ DocumentA
```

---

### 🗂️ `mkdir` – Make Directory

Creates a new folder.

```bash
$ mkdir EXAMPLE  
$ ls
EXAMPLE/
```

---

### 🔄 `cd` – Change Directory

Changes your current working directory.

```bash
$ pwd  
/User/home/  
$ cd /User/home/EXAMPLE  
$ pwd
/User/home/EXAMPLE  
$ cd ../ 
$ pwd
/User/home/   
```

📌 Common `cd` shortcuts:
- `..` = go up one directory
- `-` = go back to previous directory
- `~` = go to home directory
- `/` = root directory

---

### 🗑️ `rm` – Remove

Deletes files and directories.

- Remove a file:

```bash
$ rm filename
```

- Remove a folder and everything in it:

```bash
$ rm -r directoryname
```

⚠️ Be careful — there's no undo!

---

### 📋 `cp` – Copy

Copies files or directories.

- Copy a file:

```bash
$ cp filename targetdirectory
```

- Copy a directory and its contents:

```bash
$ cp -r directory targetdirectory
```

---

### 🚚 `mv` – Move / Rename

Moves or renames files and directories.

- Move a file or folder:

```bash
$ mv filenameOrDirectory targetdirectory
```

- Rename a file:

```bash
$ mv filename newfilename
```

- Rename a directory:

```bash
$ mv directoryname newdirectoryname
```

---

## 🔎 Useful Command: `find`

Searches your system for files or folders.

Syntax:
```bash
find [where_to_start] [options] [what_to_find]
```

Example — to search for the `EXAMPLE` folder starting from the current directory:

```bash
$ find . -name "EXAMPLE"
```

📌 `.` means "start searching in the current directory".

---

## 🎉 Congratulations!

You’ve now learned the **basic commands** used to navigate a computer using **Bash**! 🐧  
This skill forms the foundation for scripting, automation, and working with remote servers.

➡️ Move on to [**Tutorial 3**](https://github.com/bmd-lab/tutorials/wiki/Reading-&-Editing-Files) to keep learning!
```
