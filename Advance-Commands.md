* The following copies the first 1000 files found in the current directory to $destdir. Though the actual files depend on the output returned by find.

> $ find . -maxdepth 1 -type f |head -1000|xargs cp -t "$destdir"    

You'll need the GNU implementation of cp for -t, a GNU-compatible find for -maxdepth. Also note that it assumes that file paths don't contain blanks, newline, quotes or backslashes (or invalid characters or are longer than 255 bytes with some xargs implementations).

* If you want file names of text files,

> ls *.txt > file_name_output.text
If you want to get file contents together,

> cat *.txt > file_content_output.text
https://unix.stackexchange.com/questions/3770/how-to-merge-all-text-files-in-a-directory-into-one

* Check number of filenames containint string 'test-'
> `ls -d *test-* | wc -l`


* To copy files containing certain string in the filename
> $ mkdir NEWDIR

> $ touch foo_file file_foo file_foo_file

$ ls
NEWDIR      file_foo    file_foo_file   foo_file

> $ cp -v *foo NEWDIR/
file_foo -> NEWDIR/file_foo

> $ cp -v foo* NEWDIR/
foo_file -> NEWDIR/foo_file

> $ cp -v *foo* NEWDIR/
file_foo -> NEWDIR/file_foo
file_foo_file -> NEWDIR/file_foo_file
foo_file -> NEWDIR/foo_file

> $ ls NEWDIR/
file_foo    file_foo_file   foo_file

* The syntax is:
> rename 's/old/new/' files
rename [options] 's/old/new/' files

For example, rename all perl files (*.perl) to *.pl, enter:
> rename 's/perl/pl/' *.perl

OR
> rename -v 's/perl/pl/' *.perl