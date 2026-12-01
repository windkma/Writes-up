# T1110-003 Lab

Scenario:

Adversaries may use a single or small list of commonly used passwords against many different accounts to attempt to acquire valid account credentials. Password spraying uses one password (e.g. 'Password01'), or a small list of commonly used passwords, that may match the complexity policy of the domain. Logins are attempted with that password against many different accounts on a network to avoid account lockouts that would normally occur when brute forcing a single account with many passwords. [**[1]**](http://www.blackhillsinfosec.com/?p=4645)

Typically, management services over commonly used ports are used when password spraying. Commonly targeted services include the following:

- SSH (22/TCP)
- Telnet (23/TCP)
- FTP (21/TCP)
- NetBIOS / SMB / Samba (139/TCP & 445/TCP)
- LDAP (389/TCP)
- Kerberos (88/TCP)
- RDP / Terminal Services (3389/TCP)
- HTTP/HTTP Management Services (80/TCP & 443/TCP)
- MSSQL (1433/TCP)
- Oracle (1521/TCP)
- MySQL (3306/TCP)
- VNC (5900/TCP)

In addition to management services, adversaries may "target single sign-on (SSO) and cloud-based applications utilizing federated authentication protocols," as well as externally facing email applications, such as Office 365.[**[2]**](https://www.us-cert.gov/ncas/alerts/TA18-086A)

In default environments, LDAP and Kerberos connection attempts are less likely to trigger events over SMB, which creates Windows "logon failure" event ID 4625.

> *Q1: Who was the last logged-in user?*
> 
- lọc 4624 rồi xem event mới nhất

![image.png](T1110-003%20Lab/image.png)

![image.png](T1110-003%20Lab/image%201.png)

⇒ đáp án: `Administrator`

> *Q2: What is the logon type of the failed logons?*
> 

![image.png](T1110-003%20Lab/image%202.png)

⇒ đáp án: `3`

> *Q3: What is the protocol the attacker tried to bruteforce?*
> 
- mình xác định được có brute force từ ip 192.168.1.60

![image.png](T1110-003%20Lab/image%203.png)

- vì mình biết logontype là 3 nên có thể khoanh vùng được **SMB** (port 445), **WinRM** (port 5985/5986), **LDAP** (port 389), hoặc **RDP có bật NLA**.
- event 1149 ghi lại quá trình khởi tạo phiên hoặc thiết lập kết nối RDP qua mạng, kiểm tra event id này, kết quả toàn bộ 7 event đều là địa chỉ ip của attacker.

![image.png](T1110-003%20Lab/image%204.png)

⇒ đáp án: `RDP`

> *Q4: How many users did the attacker succeed in getting their accounts?*
> 

![image.png](T1110-003%20Lab/image%205.png)

⇒ đáp án: `6`

> *Q5: According to Microsoft. What is the description of the "Sub Status" code for event id 4625?*
> 

![image.png](T1110-003%20Lab/image%206.png)

![image.png](T1110-003%20Lab/image%207.png)

⇒ đáp án: `User logon with misspelled or bad password`

> *Q6: How long did the bruteforce last? MM:SS*
> 

```powershell
event.code:4625 and winlog.event_data.IpAddress:192.168.1.60
```

![image.png](T1110-003%20Lab/image%208.png)

![image.png](T1110-003%20Lab/image%209.png)

⇒ đáp án: `05:48`

> *Q7: How many minutes passed before the attacker logged into the machine again?*
> 

⇒ đáp án: `11`

> *Q8: What is the name of the policy used to lock the account after a certain number of failed login attempts?*
> 

⇒ đáp án: `Account Lockout`