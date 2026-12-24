![](images/Pasted%20image%2020261209200217.png)

- After sending it to repeater, I then started to check how many columns it has and confirmed it had 2.
- I then also confirmed that both columns data type is a text/varchar/string.
- Since it had 2 columns in the 1st select query, the payload I used was similar to the solution: `Gifts' UNION SELECT table_name, null from information_schema.tables--`
![](images/Pasted%20image%2020261209201615.png)

- 