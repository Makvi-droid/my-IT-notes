![](images/Pasted%20image%2020261115015601.png)

- I immediately went to burp suite and find the check stock button in the proxy browser. 
- I then sent the captured traffic to repeater and observed how the web app reacts when I change the stockapi.
- Since the challenge looked like we had to guess which correct host in the IP address has access, I sent the traffic to intruder and selected the payload type to numbers.
![](images/Pasted%20image%2020261115022436.png)

- I waited for the attack to process then saw status code 200 on one of the numbers which is 110
![](images/Pasted%20image%2020261115024722.png)

- I then went to repeater and changed the last number to 110, the render section then showed the admin panel.
![](images/Pasted%20image%2020261115024824.png)

- 