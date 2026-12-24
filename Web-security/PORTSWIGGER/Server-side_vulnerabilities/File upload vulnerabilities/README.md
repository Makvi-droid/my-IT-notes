## **What are file upload vulnerabilities?**
- **What it is:** A vulnerability where a web server lets users upload files without properly validating their **name, file type, actual contents, or size**.
    
- **Why it's dangerous (Impact):** Even a simple profile picture uploader can be abused to upload malicious files—most critically **server-side scripts** (like `.php` or `.jsp` web shells) that grant **Remote Code Execution (RCE)** on the server.
    
- **How exploitation happens:**
    1. **Immediate damage:** Just uploading the file causes harm on its own (e.g., overwriting critical system/config files via filename manipulation or exhausting disk space with huge files).
    2. **Upload + Trigger:** The attacker uploads a malicious script, then sends a follow-up HTTP request to that uploaded file's URL to force the server to execute the code.

---
## **How do file upload vulnerabilities arise?**
- **The Core Problem:** Modern sites rarely have _zero_ upload restrictions; instead, they use **flawed validation** that attackers can bypass.
- **4 Common Reasons Validation Fails:**
    1. **Flawed Blacklists:** Blocking specific extensions (like `.php`) fails when attackers use obscure, executable alternatives (e.g., `.php5`, `.phtml`) or exploit parsing discrepancies (like case sensitivity `.PhP` or double extensions).
        
    2. **Trusting Manipulable Properties:** Validating file types using headers or metadata (like the `Content-Type` header) that attackers can easily spoof in Burp Proxy/Repeater.
        
    3. **Parsing Discrepancies:** The validation filter and the web server interpret the filename or file structure differently.
        
    4. **Inconsistent Enforcement:** Upload rules are enforced properly on one endpoint or server, but forgotten on another host or directory within the same application.

---
## **Exploiting unrestricted file uploads to deploy a web shell**
- **Worst-Case Scenario:** The server lets you upload executable server-side scripts (`.php`, `.jsp`, `.py`) **and** is configured to execute them when requested.
- **What is a Web Shell?** A malicious script uploaded to a server that lets an attacker run arbitrary OS commands remotely just by sending standard HTTP requests to that file's URL.
- **Impact:** Full server compromise—attackers can read/modify files, steal sensitive data, and pivot deeper into the internal network.
- **Classic PHP Examples:**
    - **File Reader:** `<?php echo file_get_contents('/path/to/target/file'); ?>` (dumps a specific file when visited).
    - **Command Execution (RCE):** `<?php echo system($_GET['command']); ?>` (runs any OS command passed via the URL, e.g., `GET /uploads/exploit.php?command=id`).

---
## **Flawed file type validation**
- **Standard Form Submissions (`application/x-www-form-urlencoded`):** Used by browsers for simple text inputs (names, addresses). Not suitable for large binary files.
- **File Upload Submissions (`multipart/form-data`):** Used when uploading binary data (images, PDFs). It splits the HTTP request body into separate sections ("parts"), where each uploaded file gets its own headers—including a `Content-Type` header (e.g., `image/jpeg`).
- **Why This Matters for Security:** Developers often validate uploaded file types by trusting the `Content-Type` header inside that multipart section, which attackers can easily intercept and spoof (e.g., changing `application/x-php` to `image/jpeg` in Burp Suite).
- **Security Tie-In:** Because the browser sets that `Content-Type` header, attackers can easily modify it in a proxy to trick weak server-side file type checks.

