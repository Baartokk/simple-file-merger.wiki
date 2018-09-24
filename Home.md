Welcome to the simple-file-merger wiki!

# What it does
Mergers multiple files of the same type into one.

# How to use
Values of these variables should be edited:

**path** - path to the directory with files to merge

**file_format** - files of what file type to merge (this is also an output file type)

**header** - to determine whether the merged files do or don't have header (True/False)

# Example (header=False)
**file_01.txt**
>this is

>first file

>

**file_02.txt**
>merged with

>second file

**merge.txt**
>this is

>first file

>merged with

>second file

(note the empty line at the end of file_01.txt - script **does not** break lines automatically an the end of each read file)

# Example (header=True)
**file_01.txt**
>this is

>first file

>

**file_02.txt**
>merged with

>second file

**merge.txt**
>this is

>first file

>second file

(Note: When the header is set to True script ignores the first line on all input files except first one)