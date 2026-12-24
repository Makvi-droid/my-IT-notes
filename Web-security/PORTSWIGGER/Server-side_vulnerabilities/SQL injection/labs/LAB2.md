![](images/Pasted%20image%2020261127061403.png)

- Based on the description of the challenge, we have to be able to unlock or gain access to the admin page.
- Using the burp suite proxy browser, I navigated to the my account page and turn on the intercept to send that traffic to repeater
![](images/Pasted%20image%2020261127062147.png)

![](images/Pasted%20image%2020261127062207.png)

![](images/Pasted%20image%2020261127062229.png)

- As we can see, the credentials we 1st used is invalid. 
- Since the challenge mentioned that the admin is known as administrator. I hypothesized that the instead of using `admin` for the username, we should `administrator` then just add `'--` after.
![](images/Pasted%20image%2020261127062447.png)

- Using that payload, we successfully gain access to the administrator page since the request section showed a 302 status code which means we have been redirected to a valid webpage.
- To test it, we can do it in the website using the same credentials.
![](images/Pasted%20image%2020261127062633.png)

![](images/Pasted%20image%2020261127062718.png)