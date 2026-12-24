`cd`:
- means 'change directory'
- A directory is Linux's name for a folder
![](images/Pasted%20image%2020261115033450.png)

`pwd`:
- means 'print working directory'
- shows the user what directory they currently are
![](images/Pasted%20image%2020261115033516.png)

`echo`:
- tells the terminal/shell to print a text.
- The quotation marks keep the words together as one text value.
![](images/Pasted%20image%2020261115033643.png)

`>`:
- symbol is called output redirection
- creates a file named on the symbols right side and sends the command's normal output there instead of displaying it.
![](images/Pasted%20image%2020261115034021.png)
- it usually does not print anything.

`cat`:
- means concatenate.
- used to read files.
![](images/Pasted%20image%2020261115034201.png)

`date`:
- prints the current weekday, date, time, time zone, and year.
![](images/Pasted%20image%2020261115034325.png)

A `date` format beginning with `+` lets you choose stable fields. `%F` means the ISO date format `YYYY-MM-DD`

![](images/Pasted%20image%2020261115034440.png)

combining it with `>` saves the date in a file
![](images/Pasted%20image%2020261115034547.png)

`cal`:
- displays the current month as a calendar
![](images/Pasted%20image%2020261115034718.png)

`expr`:
- used for for integer arithmetic
![](images/Pasted%20image%2020261115034813.png)

![](images/Pasted%20image%2020261115034848.png)

Multiplication needs one extra detail. The shell treats `*` as a filename wildcard, so escape it with a backslash `\` to pass a literal multiplication operator to `expr`:

![](images/Pasted%20image%2020261115034936.png)

`figlet`:
- builds large letters from ordinary terminal characters.
![](images/Pasted%20image%2020261115035052.png)

- `-f` selects a font, and `slant` is the font name.
![](images/Pasted%20image%2020261115035136.png)

`clear`:
- moves the old terminal output out of view. It does not remove commands, files, or directories.

`ls`:
- means list
- lists down the files inside a directory
![](images/Pasted%20image%2020261115035359.png)


