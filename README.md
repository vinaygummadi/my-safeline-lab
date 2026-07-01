<<<<<<< HEAD


**### Project Overview**



**This project demonstrates how a Web Application Firewall (WAF) can detect and block SQL Injection attacks using SafeLine WAF and Damn Vulnerable Web Application. The lab environment is built on an isolated Ubuntu virtual machine using Docker containers.**



**The workflow includes:**



**\* Deploying a deliberately vulnerable web application (DVWA).**



**\* Performing a successful SQL Injection attack.**



**\* Installing and configuring SafeLine WAF.**



**\* Verifying that the same attack is detected and blocked.**



**\* Implementing rate limiting to reduce flooding and abuse attempts.**



**### Why Preventing SQL Injection Is Important**



**SQL Injection is one of the most common and dangerous web application vulnerabilities. An attacker can manipulate database queries to:**



**\* Bypass authentication mechanisms.**



**\* View sensitive user data.**



**\* Modify or delete records.**



**\* Gain unauthorized access to backend systems.**



**By placing a WAF in front of the application, malicious requests can be inspected before they reach the web server or database. In this project, SafeLine identifies the SQL Injection payload and blocks it, demonstrating how organizations can add an additional layer of defense even when an application contains vulnerabilities.**



**### Key Outcome**



**Lab Verified**



**Before enabling SafeLine WAF, the payload 1' OR '1'='1 successfully returns database records. After enabling SafeLine, the same request is blocked and recorded in the WAF logs, proving that the protection mechanism is working as intended.**



=======
# my-safeline-lab
>>>>>>> afb8e1d853c20f0e4a353e5db04088e488222e85
