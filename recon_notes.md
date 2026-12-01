# Initial Reconnaissance Notes

### 1. Nmap Scan Output
**Command used:** `nmap -sV 192.168.239.138`

**Findings:**
The Nmap scan revealed several open ports and services on the Metasploitable 2 target. Below is the structured output:

| Port | State | Service | Version |
| :--- | :--- | :--- | :--- |
| 21/tcp | open | ftp | vsftpd 2.3.4 |
| 22/tcp | open | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23/tcp | open | telnet | Linux telnetd |
| 25/tcp | open | smtp | Postfix smtpd |
| 53/tcp | open | domain | ISC BIND 9.4.2 |
| 80/tcp | open | http | Apache httpd 2.2.8 ((Ubuntu) DAV/2) |
| 111/tcp | open | rpcbind | 2 (RPC #100000) |
| 139/tcp | open | netbios-ssn | Samba smbd 3.X - 4.X |
| 445/tcp | open | netbios-ssn | Samba smbd 3.X - 4.X |
| 512/tcp | open | exec | netkit-rsh rexecd |
| 513/tcp | open | login | |
| 514/tcp | open | shell | |
| 1099/tcp | open | java-rmi | GNU Classpath grmiregistry |
| 1524/tcp | open | bindshell | Metasploitable root shell |
| 2049/tcp | open | nfs | 2-4 (RPC #100003) |
| 2121/tcp | open | ftp | ProFTPD 1.3.1 |
| 3306/tcp | open | mysql | MySQL 5.0.51a-3ubuntu5 |
| 5432/tcp | open | postgresql | PostgreSQL DB 8.3.0 - 8.3.7 |
| 5900/tcp | open | vnc | VNC (protocol 3.3) |
| 6000/tcp | open | X11 | (access denied) |
| 6667/tcp | open | irc | UnrealIRCd |
| 8009/tcp | open | ajp13 | Apache Jserv (Protocol v1.3) |
| 8180/tcp | open | http | Apache Tomcat/Coyote JSP engine 1.1 |

**Observations:**
- Port 80 is open and running Apache, which hosts the DVWA application.
- Port 22 (SSH) and 21 (FTP) are open, indicating potential remote access services.
- Port 3306 (MySQL) is open.
- **Nmap Scan Screenshot:**
![Nmap Scan](./images/nmap_scan.jpeg)

## 2. DVWA Application Endpoints
Using Burp Suite and browser navigation, the following main pages and endpoints were mapped:

- **Home:** `http://192.168.239.138/dvwa/index.php`
- **Brute Force:** `http://192.168.239.138/dvwa/vulnerabilities/brute/`
- **Command Execution:** `http://192.168.239.138/dvwa/vulnerabilities/exec/`
- **CSRF:** `http://192.168.239.138/dvwa/vulnerabilities/csrf/`
- **File Inclusion:** `http://192.168.239.138/dvwa/vulnerabilities/fi/?page=include.php`
- **SQL Injection:** `http://192.168.239.138/dvwa/vulnerabilities/sqli/`
- **SQL Injection (Blind):** `http://192.168.239.138/dvwa/vulnerabilities/sqli_blind/`
- **File Upload:** `http://192.168.239.138/dvwa/vulnerabilities/upload/`
- **XSS (Reflected):** `http://192.168.239.138/dvwa/vulnerabilities/xss_r/`
- **XSS (Stored):** `http://192.168.239.138/dvwa/vulnerabilities/xss_s/`
- **DVWA Security:** `http://192.168.239.138/dvwa/security.php`
- **PHP Info:** `http://192.168.239.138/dvwa/phpinfo.php`
- **About:** `http://192.168.239.138/dvwa/about.php`

## 3. Burp Suite Evidence
Below is the screenshot of Burp Suite HTTP History showing the intercepted traffic and mapped endpoints:

**Burp Suite HTTP History Screenshot:**
![Burp Suite History](./images/burp_history.jpeg)
![Burp Suite History](./images/burp_history2.jpeg)

*(Note: The screenshot will be uploaded separately in the repository)*
