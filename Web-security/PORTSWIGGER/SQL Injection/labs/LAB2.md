![](images/Pasted%20image%2020261209012116.png)

- After opening the lab, I used the gifts category then sent it to repeater.
![](images/Pasted%20image%2020261209012317.png)

- I then tried to investigate 1st how many columns is the query sending by using the order by query until it results an error.
![](images/Pasted%20image%2020261209012623.png)

- After several tests, it showed an error at 4 so we can be sure that the columns being sent are 3.
- From there, we can start to test each column what there data types are.
- After testing each null with `'a'`, I found out that the 2nd column is the only column that is compatible with a string.
- In burp suite, this is the payload I used to complete the challenge. Take note that the string to be used to finish the lab is provided by the challenge(`Gifts' UNION SELECT NULL,'nYKcPo',NULL--`).
![](images/Pasted%20image%2020261209014257.png)



