- Linux normally hides names that begin with a dot. The `-a` option means “all” and includes those entries
![](images/Pasted%20image%2020261115040017.png)

- The `-l` option produces a **long listing** with permissions, owner, size, time, and name
![](images/Pasted%20image%2020261115040046.png)

- `-la` combines `-l` and `-a` 
![](images/Pasted%20image%2020261115040122.png)

- `-A` omits the special `.` and `..` entries while retaining other hidden names
![](images/Pasted%20image%2020261115040230.png)

`..`:
- means to move back one directory
![](images/Pasted%20image%2020261115040657.png)

`mkdir`
- creates a directory(folder)
- adding the flag `-p` creates a directory inside that directory. Basically `mkdir -p folder1/folder2` means create a folder called folder1 with a folder inside it called folder2
![](images/Pasted%20image%2020261115042006.png)

`touch`
- creates an empty file
![](images/Pasted%20image%2020261115042148.png)

`>>`
- adds a second line to a file
![](images/Pasted%20image%2020261115042321.png)

- Brace expansion generates several literal names before the command runs. 
![](images/Pasted%20image%2020261115042634.png)

- The shell expands {1..3} into 1 2 3, so app{1..3}.log becomes three arguments.

- A wildcard is different: it matches names that already exist. `*` matches any sequence of characters.
![](images/Pasted%20image%2020261115042723.png)
- The output includes every name ending in `.log`, but not `notes.txt`.

- The `?` wildcard matches exactly one character. List only the numbered `app` logs.
![](images/Pasted%20image%2020261115042810.png)

- The shell expands filename patterns in alphabetical order. `printf` prints each expanded name on its own line, and `>` saves those lines

![](images/Pasted%20image%2020261115042950.png)

`cp`
- means copy
- creates another file while leaving the source in place.
![](images/Pasted%20image%2020261115043210.png)

`cmp`
- compares two files byte for byte. It prints nothing when they match; an error message would mean they differ.
![](images/Pasted%20image%2020261115043329.png)

`mv`
- means move
- moves or relocates a file
- can also rename a file

`rm`
- means remove
- permanently removes a file

`up arrow`
- up arrow on keyboard shows the last command used

`tab`
- tab button