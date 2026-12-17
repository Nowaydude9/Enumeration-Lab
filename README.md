# Enumeration-Lab
CHALLENGE 1

Commands:nbtstat -a 192.168.1.3

Tool: windows command promt

Screenshot:
<img width="203" height="137" alt="image" src="https://github.com/user-attachments/assets/e0820d90-bde3-4e67-a708-d33b1208148c" />

Findings: we have found that the hostname is metasploitable,the messanger service is metasploitable and file srver service is metasploitable

CHALLENGE 2

Commands: nmap -F 192.168.1.3

Tool: zenmap

Screenshot:

<img width="335" height="343" alt="image" src="https://github.com/user-attachments/assets/c81f1ce1-5ae9-4fb7-8ce1-c6112cb97d5b" />

Findings: from this nmap scan, we have discovered a variety of open ports on metasploitable, for example, port 21,22 and port 80, which can be exploited

CHALLENGE 5

Commands: ping 192.168.1.3

Tool: windows command prompt

Screenshot:
<img width="232" height="104" alt="image" src="https://github.com/user-attachments/assets/a43fbb18-7ee4-48b1-867e-ef89efb69f5f" />

Findings: from this action, we have found that the device with that ip is using linux, shown by ttl = 64

CHALLENGE 7

Commands: nc 192.168.1.3
          VRFY root
          EXPN admin

Tool: netcat on linux

Screenshot:<img width="502" height="132" alt="image" src="https://github.com/user-attachments/assets/1fb4163f-c88c-4534-8ce4-e4d3ab2ba50d" />

Findings: the first command tells us that port 25 is open and is speaking smtp, the VRFY command is not working properly, which might mean that the mail server has VRFY resctricted or disabled. As for the EXPN command, it means that the SMTP server does not support or has disabled the EXPN command

CHALLENGE 9

Commands: nc 192.168.1.3 21

Tool: netcat on linux

Screenshot:
<img width="295" height="90" alt="image" src="https://github.com/user-attachments/assets/7fca98de-f43f-4381-ade9-0d64eba1ea48" />

Finding: we have confirm that an FTP server is active and the version is (vsFTpd 2.3.4)

CHALLENGE 10

Commands: ftp 192.168.1.3

Tool: kali linux

Screenshot:
<img width="421" height="235" alt="image" src="https://github.com/user-attachments/assets/3f028c7c-dcfc-4c54-bdef-76c6384be52c" />


Findings: Anonymous FTP is enabled, allowing unauthenticated users to access the server. with ls, we can see the list of directories inside

CHALLENGE 11

Commands:nmap --script smb-os-discovery -p445 192.168.1.3
         nmap --script smb-enum-users -p445 192.168.1.3

Tool: zenmap

Screenshot:
<img width="326" height="254" alt="image" src="https://github.com/user-attachments/assets/dadc96ea-1bcf-4747-a93b-9e8f4669dc73" />

<img width="298" height="224" alt="image" src="https://github.com/user-attachments/assets/645e86e4-f8e1-4f3f-8eb6-aca4e24f4f1a" />

findings: Scanning 192.168.1.3 with smb-os-discovery showed the target runs Unix (Samba 3.0.20-Debian) under the name metasploitable (localdomain). the smb-enum-users scan did not return any user accounts, showing SMB user enumeration was not disclosed

CHALLENGE 12

Commands: enum4linux -a 192.168.1.3

Tool: linux

Screenhot:

<img width="925" height="535" alt="image" src="https://github.com/user-attachments/assets/ac3afd7f-05fe-4458-8cc8-872e71270603" />

Findings:Found hostname METASPLOITABLE in WORKGROUP with file-sharing and browser services active. Users, groups, and SMB shares were not returned by this command.

CHALLENGE 16

Commands: nmap -sV 192.168.1.3/24

Tool: zenmap

Screenhot: 

<img width="451" height="238" alt="image" src="https://github.com/user-attachments/assets/7b109c30-4431-49bd-8a86-770c9cf27fa9" />

Findings:we discovered the version numbers for a few services, which is
         SSH (22): OpenSSH 4.7p1
         HTTP (80 / 8180): Apache httpd 2.2.8 / Apache Tomcat 1.1
         FTP (21 / 2121): vsftpd 2.3.4 / ProFTPD 1.3.1
         SQL (3306 / 5432): MySQL 5.0.51a / PostgreSQL 8.3.0 - 8.3.7

CHALLENGE 17

Commands: nmap -O 192.168.1.3/24

Tool: zenmap

Screenhot:

<img width="377" height="137" alt="image" src="https://github.com/user-attachments/assets/f39761b0-af2b-4f84-a267-f5f5394e1998" />

Findings:the scan shows that no exact os matches for host, thus theres no percentage shown, however, earlier scans have revealed that the target is using linux/unix
