# Information Gathering tools
## 1. dmitry (Deepmagic Information Gathering Tool)
### High-Level Summary
> Dmitry is a free and open-source tool which is used for information gathering. Dmitry stands for DeepMagic Information Gathering Tool. It’s a command-line tool Using Dmitry tool You can collect information about the target, this information can be used for social engineering attacks. It can be used to gather a number of valuable pieces of information.
### Recommendations
> Information Gathering Tool through which we can get all basic required information of it
### Methodologies
> In Kali Linux only it is pre defined tool which can be used for Information Gathering Scope of this Tool is to scan possible subdomains, email addresses, tcp port scan of a host, lookup on the IP address of a host.
### Service Enumeration
> By this we can get to know which all are live application running on the system
### Penetration
> N.A
### System Vulnerable:
> dmitry -s domain
### Report – House Cleaning
> Clean up was conducted after assessment of each target to remove any artifacts from the penetration test. The removals included any user accounts created and any files uploaded to the targets. Additionally, any configuration changes made were reverted to their original state.

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/6d64e983-7499-4f54-8d4b-fc39f3b966c1)

We can scan all subdomains of an Ip address of a host

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/40181af0-a8dc-4722-b816-8e8e62f882c2)

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/672a45e3-f35a-4185-bb9d-928696671ce5)

## 2. Nmap(Network Mapper)
### High-Level Summary
> NMAP uses raw IP packets in novel ways to determine which hosts are available on the network, what services (application name and version) those hosts are offering, which operating systems (and OS versions) they are running, what type of packet filters/firewalls are in use, etc.
### Recommendations
> This Tool is majorly used in port scanning and security auditing
### Methodologies
> Its free utility tool available in kali linux
### Information Gathering
Discovers Hosts, Scanning order and port specification, The detection of service or version and operating system, Scanning Ports.
### Service Enumeration
> N.A
### Penetration
> We can get the information of open ports in that particular domain

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/5bd027c8-d4e7-4dbb-a1cf-83de96b6e34c)

### Report – House Cleaning
> Clean up was conducted after assessment of each target to remove any artifacts from the penetration test. The removals included any user accounts created and any files uploaded to the targets. Additionally, any configuration changes made were reverted to their original state.

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/c933f7bf-31e4-4c5f-93a9-59f1fa32b441)

## 3. Maltego
### High-Level Summary
> Maltego is an open-source intelligence forensic application. Which will help you to get more accurate information and in a smarter way. In simple words, it is an information-gathering tool.
### Recommendations
> This Tool is majorly used in port scanning and security auditing.
### Methodologies
> Its free utility tool available in kali linux

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/0f857cad-a44a-493c-8ed5-03acb009ea0e)

### Information Gathering
> Discovers Hosts, Scanning order and port specification, The detection of service or version and operating system, Scanning Ports.
### Service Enumeration
> N.A.
### Penetration
> We can get the information of open ports in that particular domain
### Report – House Cleaning
> Clean up was conducted after assessment of each target to remove any artifacts from the penetration test. The removals included any user accounts created and any files uploaded to the targets. Additionally, any configuration changes made were reverted to their original state.

# Vulnerability Analysis Tools
## 1. Nikto
### High-Level Summary
> Nikto is an open-source web server scanner which performs comprehensive tests against web servers for multiple items. You can use Nikto with any web servers like Apache, Nginx, IHS, OHS, Litespeed, and so on. Nikto can check for server configuration items such as the presence of multiple index files, HTTP server options, and will attempt to identify installed web servers and software. Items and plugins scanned by Nikto are frequently updated and can be automatically updated.
### Recommendations
> This Tool is majorly used in port scanning and security auditing.
### Methodologies
> Its free utility tool available in kali linux

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/fba81a2d-9fc1-4b5d-a33b-7e7de22ce4a8)

### Information Gathering
> Discovers Hosts, Scanning order and port specification, The detection of service or version and operating system, Scanning Ports. 
### Service Enumeration
> N.A.
### Penetration
> We can get the information of open ports in that particular domain
### Report – House Cleaning
> Clean up was conducted after assessment of each target to remove any artifacts from the penetration test. The removals included any user accounts created and any files uploaded to the targets. Additionally, any configuration changes made were reverted to their original state.

## 2. Legion
### High-Level Summary
> Legion tool is a super-extensible and semi-automated network penetration testing framework.GUI with panels and a long list of options that allow pentesters to quickly find and exploit attack vectors on hosts. It has the feature of real-time auto-saving of project results and tasks. Legion also provides services like Automatic recon and scanning with NMAP, whataweb, sslyzer, Vulners, webslayer, SMBenum, dirbuster, nikto, Hydra, and almost 100 auto-scheduled scripts are added to it. Modular functionality of Legion Tool allows users to easily customize Legion.
### Recommendations
> Automatic detection of CVEs (Common Vulnerabilities and Exposures and CPEs (Common Platform Enumeration).
### Methodologies
> Its free utility tool available in kali linux which is GUI Based and also we can customize it.

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/c9993f06-6a8c-4fce-82d0-1e453978dcfc)

### Information Gathering
> We can conduct host discovery, custom port scanning, and custom discovery options.

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/4a95b41e-cda3-4db2-98c4-0529f81fe744)

### Service Enumeration
> N.A.
### Penetration
> We can get the information of open ports of host and many more options like auto detecting CVE
### Report – House Cleaning
> Clean up was conducted after assessment of each target to remove any artifacts from the penetration test. The removals included any user accounts created and any files uploaded to the targets. Additionally, any configuration changes made were reverted to their original state.

## 3. Nmap Scripting Engine (NSE)
### High-Level Summary
> The Nmap Scripting Engine (NSE) is a powerful component of the Nmap (Network Mapper) tool that allows users to automate a variety of tasks during network exploration and security scanning. NSE is designed to extend the functionality of Nmap by enabling users to run scripts to perform tasks beyond traditional port scanning. These scripts can be used to gather additional information about target systems, detect vulnerabilities, or even automate exploitation. Nmap Scripts are written in Lua Language
### Recommendations
> Automatic detection of CVEs (Common Vulnerabilities and Exposures and CPEs (Common Platform Enumeration).
### Information Gathering
> We can conduct host discovery, custom port scanning, and custom discovery options.

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/b94e77d7-5900-45c7-afaa-bbd40ae0a2ad)

### Service Enumeration
> N.A.
### Penetration
> We can get the information of open ports of host and many more options like auto detecting CVE
### Report – House Cleaning
> Clean up was conducted after assessment of each target to remove any artifacts from the penetration test. The removals included any user accounts created and any files uploaded to the targets. Additionally, any configuration changes made were reverted to their original state.

# Web Application Analysis Tools
## 1. Burp Suite
### High-Level Summary
> Burp Suite is a cybersecurity tool designed for web application security testing. It is help in finds bugs in the websites and is gui based tool. There are 3 additions of burp suite
*  Burp suite community (Free)
*  Burp suite professional
*  Burp suite Enterprise

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/db6ca6cb-d27f-441f-9e6f-ce832b15dad2)

### Recommendations
> It is used to perform security testing in web application and also finding exploits in that surface.
### Methodologies
> It contain many features some them are
* Proxy: Burp Suite acts as a proxy server between the user's browser and the target web application. It allows the user to intercept and modify the communication between the two, enabling the analysis and manipulation of HTTP requests and responses.
* Intruder: Burp Intruder is a powerful tool for performing automated attacks against web applications. It can be used to test the susceptibility of an application to different types of attacks, such as brute force and parameter tampering.

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/64670b3b-eb28-42e5-945c-39f3aa57a08c)

### Information Gathering
> We can conduct host discovery, custom port scanning, and custom discovery options.
### Service Enumeration
> N.A
### Penetration
> We can get the information of open ports of host and many more options like auto detecting CVE
### Report – House Cleaning
> Clean up was conducted after assessment of each target to remove any artifacts from the penetration test. The removals included any user accounts created and any files uploaded to the targets. Additionally, any configuration changes made were reverted to their original state.

## 2. WPScan-(WordPress Scan)
### High-Level Summary
> WordPress is known to have many flaws and vulnerabilities. WPScan will scan the WordPress website for its version, plugins, users and also has an in-built password cracker
### Recommendations
> This is used specifically for Websites hosted on WordPress.
### Methodologies
> Checking the version of WordPress used and associated vulnerabilities for that version. Checks for database dumps that may be openly accessible.
### Information Gathering
> We can conduct host discovery, custom port scanning, and custom discovery options.

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/ed627d70-d3a8-4912-91f3-00d39205e4f0)

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/085db268-b9ef-43f1-bb5f-cba13c4ce2f8)

### Service Enumeration
> N.A.
### Penetration
> We can get the information of open ports of host and many more options like auto detecting CVE
### Report – House Cleaning
> Same as above

## 3. WhatWeb
### High-Level Summary
> WhatWeb identifies websites. It recognises web technologies including content management systems (CMS), blogging platforms, statistic/analytics packages, JavaScript libraries, web servers, and embedded devices.
### Recommendations
> It scans website with aggression level set to 1 -v is for more readablility
### Methodologies
> This tool can identify and recognize all the web technologies available on the target website. This tool can identify technologies used by websites such as blogging, content management system, all JavaScript libraries. .
### Information Gathering
> We can conduct host discovery, custom port scanning, and custom discovery options.

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/d8d583a3-cc81-4dbc-aa24-3bd33b7f8c86)

![image](https://github.com/udayk01/CYBER-SECURITY-LAB/assets/52235763/680ac296-4977-4663-990a-34964897da80)

### Service Enumeration
> N.A.
### Penetration
> WhatWeb is responsible for grabbing particular information from the target website. Whatweb works as an information-gathering tool and can identify all the email addresses, SQL errors, technology used in the website.
### Report – House Cleaning
> Same as above




