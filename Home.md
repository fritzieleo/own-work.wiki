* Creating .tar file: Zipping file / directory
> tar -czvf name-of-archive.tar.gz /path/to/directory-or-file
> Here’s what those switches actually mean:

-c: Create an archive.
-z: Compress the archive with gzip.
-v: Display progress in the terminal while creating the archive, also known as “verbose” mode. The v is always optional in these commands, but it’s helpful.
-f: Allows you to specify the filename of the archive.
Let’s say you have a directory named “stuff” in the current directory and you want to save it to a file named archive.tar.gz. You’d run the following command:

> tar -czvf archive.tar.gz stuff
Or, let’s say there’s a directory at /usr/local/something on the current system and you want to compress it to a file named archive.tar.gz. You’d run the following command:

tar -czvf archive.tar.gz /usr/local/something

* Unzipping file/directory:
> tar -xzvf archive.tar.gz
It’s the same as the archive creation command we used above, except the -x switch replaces the -c switch. This specifies you want to extract an archive instead of creating one.

You may want to extract the contents of the archive to a specific directory. You can do so by appending the -C switch to the end of the command. For example, the following command will extract the contents of the archive.tar.gz file to the /tmp directory.

> tar -xzvf archive.tar.gz -C /tmp
If the file is a bzip2-compressed file, replace the “z” in the above commands with a “j”.

* Opening a text file in terminal:
For short files:

> cat <path/your_file>
directly shows a text file in the terminal.

For longer files:

> less <path/your_file>
lets you scroll and search (/ text to search Enter) in the file; press q to exit.

* Open & edit text file in terminal:
> vi text_file_name.txt
To insert press 'Insert' or 'i' 
To append press 'a'


* To copy files to server
> scp path/to/source test@2.2.2.2:~/path/to/destination

* To remove a directory that contains other files or directories, use the following command.
> rm -r mydir

In the example above, you would replace "mydir" with the name of the directory you want to delete. For example, if the directory was named "files", you would type rm -r files at the prompt.
Executing the above command would delete all files and directories within the directory named in the command. However, it would also present a prompt for approval to delete each of the files. If you don't want to receive a prompt for each file, use the following command instead.
> rm -rf mydir

In the above example, the "mydir" directory, along with all files and directories within that directory, would be deleted with no prompt or message.