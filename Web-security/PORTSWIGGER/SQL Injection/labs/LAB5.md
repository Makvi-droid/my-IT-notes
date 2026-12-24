![](images/Pasted%20image%2020261209191949.png)

- The challenge is quite straightforward which is to find out the databases type and version.
- I selected the lifestyle category then sent it to repeater.
![](images/Pasted%20image%2020261209192426.png)

- After that I tested every union payload to see its version and type
- Knowing that it had 2 columns, I proceeded to test the payloads in the last lesson 
- The payload used to complete the challenge was `Lifestyle' UNION SELECT @@version, NULL#`

---


