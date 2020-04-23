# Source Code Comments Documentation Generator
# Project functionality
This program handles the source file and compiles documentation on existing comments.

How this program works?

Path folder contains path.txt file 
You should write path to your source file in it
After running program will notify you if .html file will be generated in "docs" folder


Supported languages:
1. C/С++
In future versions of the program, the addition of other programming languages ​​is possible.

The documentation text according to generally accepted standards is created in the form of an html document.

If there are multi-line comments, a note is added to the documentation that this documentation is officially confirmed by the application developer.

If there are only one-line comments, a note is added that the documentation is not official.

If there are no comments at all or when trying to compose documentation based on a file with an unsupported format, an html page will not created, the program terminates with an error message.

The program checks correct use of multiline comments(error, when there are code in one line with multiline comment) , (error, when multiline is opened but not closed)

If there are useless comments like //========================== , they will not be written in html file

If there are line with code and comment after it , program will separate them

If there no comments in source file documentation will not be created

The program checks for nested comments. When they are present, the application terminates with an error message.

The program mis developed on C (std 99).

# Input format
A text file containing one or more strings indicating the path to the file.
Maximum count of lines in source file is 50000
Maximum lengh of line in source file is 500

For path.txt file : 
Maximum count of paths is 10 (11'th path won't be read)
Maximum lengh of line is 500


