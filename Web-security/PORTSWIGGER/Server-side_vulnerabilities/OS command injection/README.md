# OS Command Injection (Shell Injection)

## Overview
**OS Command Injection** is a web security vulnerability that allows an attacker to run arbitrary operating system (OS) commands on the server hosting an application. 

* **Analogy:** Imagine asking a librarian to fetch a specific book by writing the title on a slip of paper, and the librarian blindly obeys *everything* written on that slip—including "Also, hand me the keys to the safe."
* **Technical Reality:** The application passes unsafe, user-supplied data directly into a system shell (like Bash on Linux or `cmd.exe` / PowerShell on Windows) without proper validation or sanitization.

> [!info] Key Terminology
> * **System Shell:** A command-line interpreter (e.g., `/bin/sh`, `bash`, `cmd.exe`) that takes text commands and tells the operating system what to do.
> * **Arbitrary Commands:** Any command of the attacker's choosing, rather than just the specific command the developer intended to run.
> * **Pivoting:** Using a compromised system as a launchpad to attack other internal systems on the same network.

---

## How It Works
Web applications sometimes rely on built-in OS tools to perform tasks instead of writing custom code (e.g., calling `ping` to check network connectivity, or using ImageMagick to resize uploaded photos).

1. The application takes input from a user (via a URL parameter, form field, HTTP header, or cookie).
2. The application concatenates (glues) that input directly into an OS command string.
3. The application executes that string in a system shell.
4. Because the shell interprets special characters (like `;`, `&`, or `|`) as command separators, an attacker can inject additional commands after the expected input.

---

## Why It Matters
OS command injection is typically a **Critical** severity vulnerability because it breaks out of the web application layer and gives the attacker direct access to the underlying server.

* **Full Application Compromise:** The attacker can read, modify, or delete application source code, configuration files, and databases.
* **Privilege Escalation:** Commands run with the privileges of the web server user (e.g., `www-data` or `IIS APPPOOL`). If misconfigured, the attacker can escalate to `root` or `SYSTEM`.
* **Infrastructure Takeover & Pivoting:** Attackers can steal cloud credentials (like AWS IAM keys), read SSH keys, and exploit trust relationships to move laterally into internal corporate networks.

---

# OS Command Injection: Initial Enumeration Commands

## Overview
Once you confirm an OS command injection vulnerability, your immediate goal is **reconnaissance (enumeration)**—gathering basic information about the target system, your current privilege level, and the surrounding network before attempting deeper exploitation.

> [!info] Key Terminology
> * **Enumeration:** Systematically extracting information from a target machine (users, OS version, network interfaces, running services) to map out the environment and find paths for privilege escalation or pivoting.
> * **Context / Privilege Level:** The specific user account executing the web application (e.g., `www-data`, `nginx`, `nt authority\network service`), which determines what files and commands you are allowed to access.

---

## Why It Matters
Blindly running complex exploits or reverse shells often fails because you don't know the target's operating system, architecture, or network restrictions. Running lightweight enumeration commands first tells you:
1. **What OS you are on** (Linux vs. Windows), so you use the right syntax and payloads.
2. **Who you are running as**, which shows if you already have admin/root rights or need to escalate privileges.
3. **What the network looks like**, revealing internal IP addresses, open ports, and other machines you can pivot to.
4. **What defenses or tools are running**, such as antivirus processes, web servers, or databases.

---

## Command Reference: Linux vs. Windows

| Purpose | Linux Command | Windows Command | What to Look For |
| :--- | :--- | :--- | :--- |
| **Current User** | `whoami` | `whoami` | Are you a low-privileged web user (`www-data`, `iis apppool`) or admin (`root`, `nt authority\system`)? |
| **OS & Kernel Version** | `uname -a` | `ver` *(or `systeminfo`)* | OS distro, architecture (`x86_64` vs `x86`), and outdated kernel/build numbers vulnerable to local exploits. |
| **Network Config** | `ifconfig` *(or `ip a`)* | `ipconfig /all` | Internal IP addresses, subnet masks, and multiple network interfaces (a sign of a dual-homed host good for pivoting). |
| **Network Connections** | `netstat -an` *(or `ss -tulnp`)* | `netstat -an` | Services listening locally (`127.0.0.1`) like internal databases or admin panels not exposed to the internet. |
| **Running Processes** | `ps -ef` *(or `ps aux`)* | `tasklist` | Security/EDR software, databases, cron jobs, or other services running with higher privileges. |

---
## **Injecting OS commands**
**Core Concept:** The application glues user input directly into a system shell command (`stockreport.pl 381 29`). Because the shell interprets special characters (`|`, `&`, `;`) as command separators, you can chain your own OS commands onto the original one.

**Fresh Examples:**

- **Clean output via Pipe (`|`):** `productID=381&storeID=29 | whoami`
    
    - Runs `stockreport.pl 381 29 | whoami`. Piping discards the stock report and returns _only_ your command's output.
        
- **Real-world Ping feature:** Input `8.8.8.8; id` into an IP diagnostic tool $\rightarrow$ executes `ping -c 1 8.8.8.8; id`.
    
- **Breaking out of quotes:** If the backend wraps input in quotes (`"381"`), use `381" && whoami #` to close the quote, run your command, and comment out the rest of the line (Linux).
    

**Key Rules to Remember:**

- **URL-encode payloads:** Always encode `&` (`%26`) and `;` (`%3B`) in URLs so the web server doesn't treat them as separate HTTP parameters.
    
- **Test every parameter:** `productID` might be filtered while `storeID` is wide open.
    
- **Injecting at the end is cleaner:** Targeting the last argument avoids syntax errors from leftover trailing arguments.