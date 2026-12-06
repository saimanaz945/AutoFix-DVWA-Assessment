# AutoFix Workshop - Scoped Web App Security Assessment

## Task 1: Lab Setup and Attack Surface Mapping

### Scope
The scope of this assessment is limited to the intentionally vulnerable application **DVWA (Damn Vulnerable Web App)** hosted on a local Metasploitable 2 virtual machine. The target IP address is `192.168.239.138`. No external or public-facing systems are in scope.

### Rules of Engagement
- **Allowed:** Testing is strictly confined to the local isolated lab environment. I am permitted to perform reconnaissance, port scanning, and endpoint mapping on the DVWA application and the Metasploitable 2 host.
- **Not Allowed:** No testing against real-world, production, or public websites. No denial-of-service (DoS) attacks that could crash the local lab.
- **Authorization:** This testing is authorized as part of the Ezitech Cyber Security internship task.

### Tools Used
- **Docker / Metasploitable 2:** For hosting the vulnerable local lab (DVWA).
- **Nmap:** For network reconnaissance and port scanning.
- **Burp Suite Community:** For traffic interception and mapping API endpoints.
- **Web Browser:** For interacting with the DVWA application.

### How to Reproduce the Lab
1. Start the Metasploitable 2 VM.
2. Open a browser and navigate to `http://192.168.239.138/dvwa/`.
3. Login with default credentials (admin / password).
4. Click "Create / Reset Database" to initialize the lab.
5. Use Nmap from Kali Linux: `nmap -sV 192.168.239.138`
6. ## Video Demo

[Click here to watch the IDOR Exploit & Fix Demo](https://drive.google.com/file/d/1EQz4vi3Xtu9Cb6M8DM5RiWGenisJ8o6U/view?usp=drivesdk)
