## **What is SSRF?**
- **What it is:** A vulnerability where an attacker tricks the backend server into making HTTP requests to unintended locations on their behalf.
- **Why it's dangerous (Trust Bypass):** Firewalls block external users from reaching internal company systems, **but they trust the web server itself**. By hijacking the server to make the request, the attacker bypasses the firewall completely.
- **What attackers target:**
    - **Internal-only services:** Accessing hidden admin panels, databases, or cloud metadata endpoints (e.g., `http://localhost/admin` or `[http://169.254.169.254](http://169.254.169.254)`) that aren't exposed to the public internet.
    - **External systems:** Forcing the server to connect to an attacker-controlled server to leak sensitive data like API keys or authorization credentials.

---
## **SSRF attacks against the server**
- **What it is:** Tricking the application into making an HTTP request back to **itself** via its loopback interface (`127.0.0.1` or `localhost`).
- **How it works (The Flow):**
    1. The app accepts a URL inside a parameter to fetch backend data (e.g., `stockApi=[http://stock.site.com/check](http://stock.site.com/check)`).
    2. The attacker replaces that URL with a local destination: `stockApi=http://localhost/admin`.
    3. The server fetches `/admin` from itself and sends the response back to the attacker.
- **Why it bypasses security (Implicit Trust):** Normally, `/admin` blocks external users. However, apps often skip authentication checks for requests coming from `localhost` (`127.0.0.1`), assuming local traffic is safe and comes from a trusted internal administrator.
- **Why Applications Implicitly Trust Localhost Requests:**
- **Front-End Access Controls Bypassed:** Authentication/authorization checks often happen on a separate gateway or reverse proxy sitting _in front_ of the main app. Looping back via `localhost` hits the backend directly, skipping the security checkpoint.
- **Disaster Recovery Backdoors:** Developers sometimes allow passwordless admin access from `127.0.0.1` so sysadmins logged directly into the physical/virtual server can recover the system if credentials are lost.
- **Internal-Only Ports:** The admin panel may run on a separate internal port (e.g., `:8080`) that firewalls block from the public internet—so developers assume nobody external can reach it and skip login checks.
- **Root Causes of Localhost Trust in SSRF:**
	1. **Gateway Bypass:** Security checks live on a front-end proxy; internal loopback traffic skips it.
	2. **Disaster Recovery:** Passwordless local admin access built in for emergency recovery.
	3. **Hidden Ports:** Admin tools hosted on internal-only ports, relying on network isolation instead of authentication.

---
## **SSRF attacks against other back-end systems**
- **What it is:** Using the vulnerable web server as a bridge to reach separate internal servers on the private network (e.g., `192.168.x.x` or `10.x.x.x`) that external users cannot access directly.
- **Why they are vulnerable (Weak Security Posture):**
    - Internal systems use **non-routable private IP addresses** and sit behind firewalls.
    - Because developers rely on network isolation to keep outsiders out, these internal services often have **no authentication** at all—anyone on the internal network can use them freely.
- **How it's exploited:**
    - The attacker swaps the vulnerable URL parameter to point at an internal IP address (e.g., `stockApi=[http://192.168.0.68/admin](http://192.168.0.68/admin)`).
    - The public web server forwards the request across the internal network and hands the admin page back to the attacker.
- Pivoting through the public web server to reach private, non-routable internal IPs (e.g., `[http://192.168.0.68/admin](http://192.168.0.68/admin)`).
- **Why it works:** Internal services rely on firewalls/network topology for protection rather than login checks, leaving sensitive admin panels completely open once an attacker reaches the internal network via SSRF.
