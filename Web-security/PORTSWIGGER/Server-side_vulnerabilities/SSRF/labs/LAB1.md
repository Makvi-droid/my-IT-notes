![](images/Pasted%20image%2020261115012321.png)

- I 1st opened up burp suite and pasted the labs link to the proxy browser to detect traffic.
- Since the lab is about ssrf, I interacted every button to see if the request showed an api. And after a while, the `check stock` button had a stock api that fetches the stocks left for a certain item.
![](images/Pasted%20image%2020261115012735.png)

- I then sent it to the repeater to test it.
- I 1st modified the api to have the url of `http://localhost/` and the response showed a different dashboard where it had an admin panel.
![](images/Pasted%20image%2020261115012952.png)

- when I added `/admin`, it then changed to the admin panel
![](images/Pasted%20image%2020261115013257.png)

- The render can not be interacted so I had to find a way to delete carlos to finish the challenge. When I checked the pretty tab, it then showed me a syntax to delete users.
![](images/Pasted%20image%2020261115013503.png)

- I copied the href value then pasted it to the stockapi and click send then carlos was now deleted.
![](images/Pasted%20image%2020261115013606.png)

![](images/Pasted%20image%2020261115013633.png)

