![](images/Pasted%20image%2020261209183500.png)

- after accessing the lab, I immediately sent the traffic to portswigger and repeater
- I then selected the gifts category and changed its parameter to a union query to check how many columns are there.
- after several tests, it is confirmed that it has 2 columns since it made an error when I put a 3rd NULL
![](images/Pasted%20image%2020261209190017.png)

![](images/Pasted%20image%2020261209190040.png)

- I then tested which column may be a string/text data type
- after using `'a'`, its confirmed that the 2nd column is a text data type
![](images/Pasted%20image%2020261209190210.png)

![](images/Pasted%20image%2020261209190233.png)

- with that info, I then started to use my payload to check the credentials. Payload used in the decoded from section: `Gifts' UNION SELECT NULL, USERNAME || '~' || PASSWORD FROM USERS--`
![](images/Pasted%20image%2020261209190541.png)

- Right there we can see the credentials of admin thus completing the challengee after logging in.