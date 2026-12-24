![](images/Pasted%20image%2020261209005158.png)

![](images/Pasted%20image%2020261209005304.png)

- Since the challenge is about a union based sqli attack, I 1st clicked on of the categories whihc is accessories.
![](images/Pasted%20image%2020261209005546.png)

- I then sent that traffic to portswigger.
![](images/Pasted%20image%2020261209005623.png)

- 1st I tested how many columns does the query have thats being sent to the server by using order by `' ORDER BY 1--` .
![](images/Pasted%20image%2020261209005935.png)

- after reaching `' ORDER BY 4--`, it then showed a server error to which we can hypothesize that the query being sent has 3 columns. Note that the union query requires it to have the same amount of columns as the 1st query since you are combining columns. Imagine that every column has to have a partner that's why important to know how many queries are being sent 1st before doing a union based attack.
- after knowing, how many columns are being sent, I then used a union select query and solved that lab. `'+UNION+SELECT+NULL,NULL--`

**NOTE:**
- remember to use the plus sign on burp suite, otherwise it wont work.