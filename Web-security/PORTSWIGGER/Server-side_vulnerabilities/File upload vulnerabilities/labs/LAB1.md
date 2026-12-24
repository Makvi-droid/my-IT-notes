![](images/Pasted%20image%2020261126035752.png)

- After logging in it immediately showed a file upload feature
![](images/Pasted%20image%2020261126035824.png)

- I then made a php file that contained this script inside it to test it out 1st.
```
<?php echo file_get_contents('/home/carlos/secret');
```

- After uploading the file, it directed me to this in the webpage.
![](images/Pasted%20image%2020261126040528.png)

- Based on the UI, it showed a path to where the files are being uploaded.
- I tried to change the url by putting `/avatars/exploit.php` after /my-account but it only showed a not found page.
- I went back and checked the source code and saw this
![](images/Pasted%20image%2020261126043053.png)
- with that I 1st tried to change the url to `/my-account/files/avatars/exploit.php` but it still showed a not found page.
- So I tried it again but this time without the `/my-account` subdomain so the url looked like this 
![](images/Pasted%20image%2020261126043249.png)
- With that it then showed a string of random characters and solved the lab.