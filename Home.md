# Source Code Comment Documentation Generator
# Project functionality
This program handles the source file and compiles documentation on existing comments.

Supported languages:
1. C/С++
In future versions of the program, the addition of other programming languages ​​is possible.

The documentation text according to generally accepted standards is created in the form of an html document.

If there are multi-line comments, a note is added to the documentation that this documentation is officially confirmed by the application developer.

If there are only one-line comments, a note is added that the documentation is not official.

If there are no comments at all or when trying to compose documentation based on a file with an unsupported format, an html page is not created, the program terminates with an error message.

The application remembers the text of the comment and the block when it comes after the comment, or is on the same line as the comment **(for single-line comments)**, after which it is written to the html document. The same blocks when grouped, after which we get information about which ones are used in the document:
1. Libraries
2. Constants, global variables
3. Functions and Procedures
4. Classes and Structures
5. Variables, loops, conditions, and etc

The program checks for nested comments. When they are present, the application terminates with an error message.

The program is developed on C (std 99).

# Input format
A text file containing one or more strings indicating the path to the file.

