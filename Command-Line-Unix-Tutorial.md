Back in the olden days of computing there were no graphical user interfaces and people had to type commands into a terminal, or "command line" to tell the computer what program to run and what data to operate on. This is still a very useful way to interface with computers and is typically how internet servers are setup and administered. This tutorial introduces some of the basics of navigating your computer from the command line. It assumes you're using a Mac computer, built on an operating system called Unix that has a command line terminal built-in. 

To get started, launch a new terminal window by clicking the "Terminal" app under the "Utilities" application folder. 

It should look something like this, with the name of the computer (e.g., "Nicholass-Macbook-Pro") and the name of the account you used to log into the computer (e.g., "nad").  
<img src="https://github.com/comp-journalism/UMD-J479D-J779D-Fall2015/blob/master/Images/Screenshot%202015-08-06%2016.20.12.png" width="600"></img>

You can navigate between different directories on your computer from the terminal. (Directories contain files and can also hierarchically contain other directories). 

To determine where you currently are in your file system type use the "pwd" command. The terminal will print out the current directory:
```bash
Nicholass-MacBook-Pro:~ nad$ pwd
```

To list the contents of the current directory, use the "ls" command. The terminal will print out any files or directories within the current directory. 
```bash
Nicholass-MacBook-Pro:~ nad$ ls
```

On the command line, you can modify commands by adding "flags" which tweak what the command means. To list the contents of the current directory with all of the details like file size, access permissions, and creation date, use the "-l" flag, so "ls -l"
```bash
Nicholass-MacBook-Pro:~ nad$ ls -l
```

If you ever want to learn about all of the flags that are available for a command, use the "man" command (short for "manual"):
```bash
Nicholass-MacBook-Pro:~ nad$ man ls
```

**Changing Directories**
Let's say there is a directory called "Documents" in my current directory. To move into the Documents directory you can use the "cd" command, short for "change directory".
```bash
Nicholass-MacBook-Pro:~ nad$ cd Documents/
```

Note that the command line reflects your current directory as being "Documents":
```bash
Nicholass-MacBook-Pro:Documents nad$ 
```

To move out of the Documents directory back up to the parent directory, use the "cd .." command. 
```bash
Nicholass-MacBook-Pro:~ nad$ cd ..
```