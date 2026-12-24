## **What is SQL injection (SQLi)?**
- interfere or manipulate a query that an application sends to its database.
- allows a malicious attacker to view data that ordinary people are not able to see or retrieve.

---
## **How to detect SQL injection vulnerabilities**
- Security testers probe every entry point using specific inputs to see how the website reacts:

1. **Breaking the Syntax (`'`):** Submitting a single quote character. If the website crashes or shows a database error, it means the input was improperly mixed into the database command.
    
2. **Logic & Math Manipulation:** Submitting database-specific math or text rules that equal the original value (e.g., `2+3` instead of `5`) versus a different value, checking if the webpage changes predictably.
    
3. **Boolean Conditions (`OR 1=1` vs. `OR 1=2`):** Testing "True" versus "False" statements. If `OR 1=1` (always true) shows hidden data, while `OR 1=2` (always false) shows nothing, the database is obeying your commands.
    
4. **Time Delays:** Sending a command telling the database to "sleep" for 10 seconds. If the webpage takes exactly 10 seconds to load, the injection worked—even if no error shows on screen.
    
5. **OAST (Out-of-Band Application Security Testing):** Forcing the database to send a secret network ping to an external server you control when the webpage gives zero visual or timing clues.
    

**Automated Detection**

- **Burp Scanner:** An automated security tool that rapidly fires thousands of SQLi test payloads at a website's entry points to find vulnerabilities much faster than manual testing.
