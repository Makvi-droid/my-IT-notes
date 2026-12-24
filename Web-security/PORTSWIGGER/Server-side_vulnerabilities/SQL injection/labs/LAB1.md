![](images/Pasted%20image%2020261127054726.png)

- Using the clue on the description, I then clicked any of the products listed in the website.
![](images/Pasted%20image%2020261127055326.png)

![](images/Pasted%20image%2020261127055334.png)

- Since the description says that the category is in gifts. I clicked the `Gifts` button on the upper filter part of the website and selected one product.
![](images/Pasted%20image%2020261127055453.png)

![](images/Pasted%20image%2020261127055508.png)

- I then sent the traffic to the repeater in burp suite 
![](images/Pasted%20image%2020261127055700.png)

- After that, I tried to manipulate the GET request by changing the category parameter.
![](images/Pasted%20image%2020261127055806.png)

- It did not work so I change the payload in the request parameter in the inspector to include the OR statement. The payload looked like this after 
![](images/Pasted%20image%2020261127060326.png)

![](images/Pasted%20image%2020261127060348.png)

- After that, the challenge has now been solved.
![](images/Pasted%20image%2020261127060414.png)

