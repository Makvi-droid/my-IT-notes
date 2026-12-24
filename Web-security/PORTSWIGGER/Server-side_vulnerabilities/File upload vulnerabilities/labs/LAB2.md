![](images/Pasted%20image%2020261126052742.png)

- After logging in, it 1st showed me the exact same UI from the last lab challenge
![](images/Pasted%20image%2020261126055329.png)

- I immediately uploaded a php file and it was immediately blocked 
![](images/Pasted%20image%2020261126055420.png)

- I then opened burpsuite and sent the upload traffic to the repeater 
![](images/Pasted%20image%2020261126060205.png)

![](images/Pasted%20image%2020261126061556.png)

- At 1st I thought I had to add a new value to the accept variable/parameter in the POST request but no matter what combination I did like `application/php`, `text/php` did not work.
- I then targeted the Content-Type and thought that I had to change just it to `application/php` but it still did not work.
- It turns out that the vulnerability is in the Content-type header itself and what we have to do is lie that the file we are uploading is valid.
- We just have to change the Content-type from `application/octet-stream` to `image/png`
![](images/Pasted%20image%2020261126062200.png)

- Now to be able to access the file in burp suite, we just have to change the get request in one of the requests in the http history and send it to repeater.
![](images/Pasted%20image%2020261126062326.png)

- next we have to change the path from the get request to the path to the file directory
![](images/Pasted%20image%2020261126062447.png)

![](images/Pasted%20image%2020261126062839.png)

- after sending it, the secret is now unraveled
![](images/Pasted%20image%2020261126062853.png)
