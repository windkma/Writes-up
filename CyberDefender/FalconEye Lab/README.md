# FalconEye Lab

Scenario 

As a SOC analyst, you aim to investigate a security breach in an Active Directory network using Splunk SIEM solution to uncover the attacker's steps and techniques while creating a timeline of their activities. The investigation begins with network enumeration to identify potential vulnerabilities. Using a specialized privilege escalation tool, the attacker exploited an unquoted service path vulnerability in a specific process.

Once the attacker had elevated access, the attacker launched a DCsync attack to extract sensitive data from the Active Directory domain controller, compromising user accounts. The attacker employed evasion techniques to avoid detection and utilized a pass-the-hash (pth) attack to gain unauthorized access to user accounts. Pivoting through the network, the attacker explored different systems and established persistence.

Throughout the investigation, tracking the attacker's activities and creating a comprehensive timeline is crucial. This will provide valuable insights into the attack and aid in identifying potential gaps in the network's security.

![image.png](FalconEye%20Lab/image.png)

---

> *Q1: Which account did the attacker use for the **initial pass-the-hash logon** (LogonType 9, seclogo)?*
> 
- một cuộc tấn công pass the hash thường tạo ra logon type 9 (NewCredentials), xảy ra khi một tiến trình được chạy bằng thông tin xác thực mới. Ví dụ lệnh runas /netonly để chạy một tài khoản khác qua mạng mà tài khoản đang đăng nhập hiện tại không cần logout.
- khi một công cụ như mimikatz dùng ntlm hash đánh cắp được để tạo ra một phiên cmd.exe chạy bằng tài khoản có hash đó, bằng cách là nạp thông tin xác thực (ntlm hash) vào lsass.exe trên cmd.exe đó, khi gõ lệnh trên cmd này thì cmd này sẽ gửi yêu cầu kết nối tới máy đích, và sẽ phản hồi thông tin xác thực (ntlm hash được nạp vào) cho máy đích đó khi được yêu cầu xác thực.

```powershell
index=* 4624 LogonType=9
```

- mình thấy kết quả có 2 username là HelpDesk và Administrator nằm trên 2 host là CLIENT02 và ABDULLAH
- mình sẽ kiểm tra các tiến trình trên 2 host này
    
    ```powershell
    index=* host=CLIENT02 OR host=ABDULLAH NOT ("*splunk*") EventCode=1
    | table _time CommandLine ParentCommandLine host
    | sort _time
    ```
    

![image.png](FalconEye%20Lab/image%201.png)

- qua kiểm tra thì mình thấy CLIENT02 có nhiều hoạt động đáng ngờ của hành vi discovery.

![image.png](FalconEye%20Lab/image%202.png)

⇒ đáp án: `Abdullah-work\HelpDesk`

---

> *Q2: What is the name of the compromised machine?*
> 
- như phân tích ở câu trên thì tên máy là Client02

⇒ đáp án: `Client02`

---

> *Q3: Which AD enumeration tool's PowerShell script did the attacker run on CLIENT02 (per the 4104 ScriptBlockText logs)?*
> 
- mình có thể confirm việc có hành vi liệt kê AD trong mạng bằng
    
    ```powershell
    index="folks" source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3 SourceHostname="Client02.Abdullah.Ali.Alhakami" direction=outbound
    ```
    

![image.png](FalconEye%20Lab/image%203.png)

- port 389 là giao thức LDAP, việc một host truy vấn nhiều DLAP như này chứng tỏ là hành vi liệt kê AD.

```powershell
index=* host=CLIENT02 EventCode=4104
```

![image.png](FalconEye%20Lab/image%204.png)

- công cụ phổ biến để liệt kê AD băng powershell là Bloodhound

⇒ đáp án: `Bloodhound`

---

> *Q4: The attacker used an Unquoted Service Path to escalate privileges. What is the name of the vulnerable service?*
> 
- Unquoted Service Path là lợi dụng các dịch vụ chạy không đưa path vào dấu “” khiến cho windows xử lý sai những path có khoảng trắng ở giữa. Khi một path có khoảng trắng ở giữa, ví dụ “C:\Program Files\abc.exe”, nếu như không đưa vào dấu “” thì windows sẽ chạy lần lượt
    - C:\Program
    - C:\Program Files\abc.exe
    
    để xem lệnh nào hợp lệ. Attacker lợi dụng điều này bằng cách tạo một file thực thi mã độc là C:\Program.exe nên khi services.exe chạy C:\Program Files\abc.exe thì C:\Program.exe sẽ được chạy.
    
- attacker sử dụng dịch vụ để chạy thì mình sẽ tìm các dịch vụ bị tạo đáng ngờ bằng sc.exe
    
    ```powershell
    index=* host=CLIENT02 EventCode=1 sc.exe
    | table _time CommandLine ParentCommandLine
    | sort _time
    ```
    
    ![image.png](FalconEye%20Lab/image%205.png)
    
- tìm thấy lệnh tạo dịch vụ chạy tự động bằng sc.exe mà không đưa binpath vào dấu “”, lệnh đúng phải là
    
    ```powershell
    binpath= "\"C:\Program Files\Basic Monitoring\Automate-Basic-Monitoring.exe\""
    ```
    
- mình sẽ kiểm tra lại bằng cách so sánh Image và CommandLine của các tiến trình được tạo
    
    ```powershell
    index=* host=CLIENT02 EventCode=1 ParentCommandLine="*services.exe" earliest="05/09/2023:11:00:00"
    | table _time Image CommandLine ParentCommandLine
    | sort _time
    ```
    
    ![image.png](FalconEye%20Lab/image%206.png)
    

⇒ đáp án: `Automate-Basic-Monitoring.exe`

---

> *Q5: What is the SHA256 of the executable that escalates the attacker's privileges?*
> 
- đề bài yêu cầu tìm sha256 của tiến trình ở câu trên

![image.png](FalconEye%20Lab/image%207.png)

- có thể file thực thi C:\program.exe này được thay đổi nên hash khác

⇒ đáp án: `8ACC5D98CFFE8FE7D85DE218971B18D49166922D079676729055939463555BD2`

---

> *Q6: When did the attacker download **fun.exe**?*
> 

```powershell
index=* host=CLIENT02 EventCode=11 fun.exe
```

![image.png](FalconEye%20Lab/image%208.png)

⇒ đáp án: `2023-05-10 05:08`

---

> *Q7: What Mimikatz command did the attacker execute to perform the DCSync attack?*
> 
- DCSync attack là tấn công mạng lợi dụng cơ chế sao chép dữ liệu của AD để gửi yêu cầu copy các cridentials trên máy DC. Attacker giả lập một DC và gửi yêu cầu đồng bộ qua MS-DRSR, yêu cầu tài khoản này phải có các quyền như *Replicating Directory Changes* và *Replicating Directory Changes All.*

```powershell
index=* host=CLIENT02 EventCode=1 NOT ("*splunk*")
| table _time CommandLine ParentCommandLine
| sort _time
```

- mình đã dump các tiến trình ra và xem bằng Timeline Explorer cho dễ nhìn

![image.png](FalconEye%20Lab/image%209.png)

- fun.exe có thể là mimikatz.exe bị đổi tên, chạy module lsadump:dcsyn của mimikatz để giả mạo dc yêu cầu lấy dữ liệu xác thực

⇒ đáp án: `lsadump::dcsync /user:Abdullah-work\Administrator` 

---

> *Q8: What is the original name of **fun.exe**?*
> 

⇒ đáp án: `mimikatz`

---

> *Q9: The attacker performed the Over-Pass-The-Hash technique. What is the AES256 hash of the account he attacked?*
> 
- Over-Pass-The-Hash là kỹ thuật sử dụng NTLM hash hoặc khóa AES-256 bị đánh cắp để xin vé tgt thật, thay vì dùng ntlm hash để xác thực bằng NTLM. Các bạn có thể tự tìm hiểu lại cơ chế hoạt động của khóa AES trong quy trình xác thực và cấp vé TGT.
- trong bài này yêu cầu tìm khóa mã hóa, event 4768 ghi lại yêu cầu cấp vé TGT, nó có thể tìm được user nào đã bị yêu cầu tgt.

```powershell
index=* EventCode=4768
```

![image.png](FalconEye%20Lab/image%2010.png)

- 0x12 (AES256-CTS-HMAC-SHA1-96) là mức mã hóa tiêu chuẩn, còn 0x17 (RC4-HMAC) là mức mã hóa sử dụng luôn NTLM hash để làm khóa.
- kiểm tra event đó

![image.png](FalconEye%20Lab/image%2011.png)

```powershell
index=* Mohammed AES256
| table _time user cmdline
```

![image.png](FalconEye%20Lab/image%2012.png)

- phát hiện công cụ Rubeus đổi tên thành Microsoft-Update.exe

⇒ đáp án: `facca59ab6497980cbb1f8e61c446bdbd8645166edd83dac0da2037ce954d379`

---

> *Q10: What service did the attacker abuse to access the Client03 machine as Administrator?*
> 

![image.png](FalconEye%20Lab/image%2013.png)

- đây là kỹ thuật tấn công Kerberos Constrained Delegation (ủy quyền có giới hạn) bằng công cụ Rubeus, giúp kẻ tấn công lợi dụng quyền ủy quyền của máy tính Client02$ để mạo danh Administrator và chiếm quyền điều khiển từ xa máy Client03.
- Cấu hình ủy quyền là tính năng trong Active Directory cho phép một dịch vụ hoặc một máy tính (như máy chủ web, máy chủ ứng dụng) được phép thay mặt người dùng cuối đi xác thực và truy cập vào một dịch vụ khác trong mạng mà không bắt người dùng phải nhập lại mật kkhẩu
    - **"C:\Users\HelpDesk\Microsoft-Update.exe" s4u:** Chạy module tấn công **S4U** của Rubeus (gồm 2 bước liên tiếp là **S4U2Self** và **S4U2Proxy**).
    - **/user:Client02$:** Tài khoản máy tính của Client02 (ký hiệu $ ở cuối) — đối tượng được quản trị viên cấu hình quyền ủy quyền trong Active Directory.
    - **/aes256:0a87dfe1...:** Khóa bí mật AES-256 của máy Client02$ (kẻ tấn công trích xuất được từ bộ nhớ LSASS/Registry sau khi leo thang lên quyền SYSTEM trên Client02), dùng để tự xin vé TGT cho Client02$.
    - **/msdsspn:http/Client03:** Dịch vụ đích được phép ủy quyền (msDS-AllowedToDelegateTo). Ở đây http đại diện cho giao thức quản trị từ xa **WinRM (PowerShell Remoting)** trên máy **Client03**.
    - **/impersonateuser:Administrator:** Tài khoản mục tiêu mà Client02$ xin mạo danh (quản trị viên tối cao Administrator).
    - **/ptt (Pass-the-Ticket):** Tiêm trực tiếp vé dịch vụ (TGS) mang danh nghĩa Administrator cho dịch vụ http/Client03 vào bộ nhớ phiên hiện tại.

⇒ đáp án: `http/Client03`

---

> *Q11: The Client03 machine spawned a new process when the attacker logged on remotely. What is the process name?*
> 
- kiểm tra tiến trình được tạo sau khoảng thời gian có lệnh ở Q10

⇒ đáp án: `wsmprovhost.exe`

---

> *Q12: The attacker compromises the **it-support** account. What was the logon type?*
> 
- tài khoản it-support bị chiếm là HELPDESK, tạo ra logontype 9

⇒ đáp án: `9`

---

> *Q13: What ticket name did the attacker generate to access the parent DC as Administrator?*
> 

![image.png](FalconEye%20Lab/image%2014.png)

```powershell
"C:\Users\HelpDesk\Better-to-trust.exe" "kerberos::golden /user:Administrator /domain:Abdullah.Ali.Alhakami /sid:S-1-5-21-1316629931-576095952-2750207263 /sids:S-1-5-21-2314577697-1335098093-3289815499-519 /rc4:8a1a8ab21f32a13a8d83254d33448424 service:krbtgt /target:Ali.Alhakami /ticket:trust-test2.kirbi"
```

⇒ đáp án: `trust-test2.kirbi`