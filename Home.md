Welcome to the CodingForLawyers wiki!


###Overview
The motivation of this project has arisen following a series of conferences, meetups, and other personal experiences with the common goals of making both lawyers and the legal system more efficient and more accessible for our community. The project was truly operationalized after [@bryangw1](https://github.com/bryangw1) and [@CSBCounsel](https://github.com/CSBCounsel) met for coffee in late August.

Since that meeting, the group has established course materials, a meeting time, and course goals. Weekly assignments will be updated below:

###Course Materials
For now we are using the content from [Automate the Boring Stuff](https://automatetheboringstuff.com) and the instructional videos from [Udemy](http://udemy.com/automate/). Automate the Boring Stuff is a free resource. The videos from Udemy are written by the same guy who wrote Automate the Boring Stuff, have a list price of $50.00, and can be found at a discount for 25.00 [here](http://inventwithpython.com/blog/2015/09/21/automate-the-boring-stuff-with-python-online-course-now-available/).

###Meeting Time
 6:00 pm on Tuesdays at Think Big *except for election night.

###Course Goals
On an individual level, we hope that each participant comes away from this project with a working knowledge of Python demonstrated through a series of projects. On a group level, we hope this project will be able to serve as a set of guidelines for other [Legal Hackers](http://legalhackers.org) groups seeking to provide a resource for lawyers interested in code.

---
*Below is a log of the assignments covered*
 
9/6/16 - Week 1 - Introduction to the course, introduction to GitHub, scoping phase

9/13/16 - Week 2 - Udemy Videos: Section 1: Python Basics, Section 2: Flow Control

9/20/16 - Week 3 - Udemy Videos: Section 3: Functions, Section 4: Handling Errors with Try/Except, Section 5: Writing a Complete Program: Guess the Number


  * A scope can be thought of as an area of the source code, and as a container of variables.
  * The global scope is code outside of all functions. Variables assigned here are global variables.
  * Each function’s code is in it’s own local scope. Variables assigned here are local variables.
  * Code in the global scope cannot use any local variables.
  * Code in a function’s local scope cannot use variables in any another other function’s local scope.
  * If there’s an assignment statement for a variable in a function, that is a local variable. 
  


9/27/16 - Week 4 - Udemy Videos: Section 6: Lists, Section 7: Dictionaries

  * A list is a value that contains multiple values.
  * The values in a list are also called items.
  * You can access items in a list with its integer index
  * The indexes start at 0, not 1
  * You can also use negative indexes. -1 refers to the last item, -2 refers to the second to last item, and so on.
  * You can get multiple items from the list using a slice
  * The slice has two indexes. The new list’s items start at the first index and go up to, but doesn’t include, the second index.
  * The len() function, concatenation, and replication work the same way with lists that they do with strings.
  * You can convert a value into a list by passing it to the list() function.
  * For loops technically iterate over the values in a list.
  * The range() function returns a list-like value, which can be passed to the list() function if you need an actual list value.
  * Variables can swap their values using multiple assignment
  * Augmented assignment operators like += are used as shortcuts
  * Methods are functions that are “called on” values
  * The index() list method returns the index of an item in the list
  * The append() list method adds a value to the end of a list
  * The insert() list method adds a value anywhere inside a list.
  * The remove() list method removes an item, specified by the value, from a list
  * The sort() methods reverse = True keyword argument can sort in reverse order.
  * Sorting happens in “ASCII-betical” order. To sort normally, pass key=str.lower
  * These list methods operate on the list “in place”, rather than returning a new list value.
  * Strings can do a lot of the same things lists can do, but strings are immutable
  * Immutable values like strings and tuples cannot be modified “in place”
  * Mutable values like lists can be modified in place.
  * Variables don’t contain lists, they contain references to lists.
  * When passing a list argument to a function, you are actually passing a list reference 
  * Changes made to a list in a function will affect the list outside the function
  * the \ line continuation character can be used to stretch Python instructions across multiple lines.

10/3/16 - Week 5 - Udemy Videos: Section 8: More About Strings, Section 9: Running Programs from the Command Line
  * Table 6-1 of the automate the boring stuff book has escape characters
  * Strings can begin and end with double quotes.
  * Escape characters let you put quotes and other characters that are hard to type inside strings
  * Raw strings will literally print any backslashes in the string and ignore escape characters.
  * Multiline strings begin and end with three quotes and can span multiple lines.
  * Indexes, slices, and the in and not in operators all work within strings.
  * upper() and lower() return an uppercase or lowercase string.
  * isupper(), islower(), is alpha(), isalnum(), isdecimal(), isspace(), istitle(), returns True or False if the string is that respective kind of string
  * startswith() and endswith() also return bools.
  * ‘,’.join([‘cat’, ‘dog’]) returns a string that combines the strings in a list.
  * ‘Hello World’.split() returns a list of strings, split from the string its called on.
  * The shebang line tells your computer that you want to run the script using Python 3.
  * On Windows, you can bring up the Run dialog by pressing Win+R
  * A batch file can save you a lot of typing by running multiple commands
  * The batch files you’ll make will look like this:
    * @py C:\Users\Al\MyPythonScripts\hello.py%*
    * @pause
  * You’ll need to add the MyPythonScripts folder to the PATH environment variable first
  * Command-line arguments can be read in the sys.argv list.