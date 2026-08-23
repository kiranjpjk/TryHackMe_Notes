**LinuxShell**

```shell-session
user@tryhackme:~$ 
```

Most Linux distributions use Bash (Bourne Again Shell) as their default shell. However, the default shell displayed when you open the terminal depends on your Linux distribution.

**Note:** In the upcoming task, we will discuss different types of shells.

You would have already explored the basic Linux commands in the Linux Fundamentals module mentioned in this room’s prerequisites. Let’s briefly discuss some of the most important ones we use in the shell.

When interacting with a shell, you must be in the directory where you want to perform operations. By default, when you open a shell in most of the Linux distributions, you will be in your home directory. To see your current working directory, you can execute `pwd`, which stands for Print Working Directory, as shown in the terminal below:

**Check Current Working Directory**

```shell-session
user@tryhackme:~$ pwd
/home/user
```

In the results of the above command, you can see that your current working directory is `/home/ubuntu`

However, you can change your directory as well. To do that, you can use `cd` (short for Change Directory), as shown in the terminal below:

**Change Directory**

```shell-session
user@tryhackme:~$ cd Desktop
user@tryhackme:~$/Desktop$
```

While using the GUI of an OS, you can see the contents of a directory on the screen. However, while using the shell, to see the contents of a directory, you must enter the following command:

**List Directory Contents**

```shell-session
user@tryhackme:~$ ls
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos
```

If you want to read the contents of a file, you can type the following command in your shell:

**Displaying File Contents**

```shell-session
user@tryhackme:~$ cat filename.txt
this is a sample file
this is the second line of the file
```

The grep command is a very popular command among Linux users. This powerful command can search for any word or pattern inside a file. Suppose you want to search for specific entries in a huge file. You can use the grep command along with the pattern of those entries, which will extract them for you. It also helps you to search for a specific keyword in a big file.

The following terminal shows us how to use the grep command to search for the word "THM" inside a big text file. The output displays the specific line of that text file containing this word.

**Searching a Word In File**

```shell-session
user@tryhackme:~$ grep THM dictionary.txt
The flag is THM
```

***Answer the questions below***

What is the default shell in most Linux distributions?
	`shell`
Correct Answer

Which command utility is used to list down the contents of a directory?
	`ls`
Correct Answer

Which command utility can help you search for anything in a file?
	`grep`
Correct Answer