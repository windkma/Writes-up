# GhostConnect - TA583 Lab

Scenario

On April 21, 2026, a FedBridge analyst grew suspicious after opening a link in their inbox and later ran a manual antivirus scan that flagged a persistence installer on their workstation. Initial triage revealed unexpected script execution, PowerShell activity, and outbound connections to external servers. You have been provided with endpoint telemetry and recovered browser artifacts. Reconstruct the full intrusion from the initial lure through data exfiltration, surfacing the operator's mistakes along the way.

---

> *Q1: The compromise began on a workstation when a user launched the email client on FB-WKS64. What is the username of the compromised account?*
> 
- trước tiên mình kiểm tra xem có những sourcetype nào
    
    ```powershell
    | metadata type=sourcetypes
    | stats count by sourcetype
    ```
    

![image.png](GhostConnect%20-%20TA583%20Lab/image.png)

![image.png](GhostConnect%20-%20TA583%20Lab/image%201.png)

- mở một email trên một ứng dụng thì có thể là outlook, tên cũ của tiến trình outlook là outlook.exe và tên mới là olk.exe
    
    ```powershell
    index=* FB-WKS64 olk.exe
    ```
    

![image.png](GhostConnect%20-%20TA583%20Lab/image%202.png)

- system là tài khoản hệ thống nên

⇒ đáp án: `chriskarma`

---

> *Q2: The user clicked a link inside the email, which spawned a browser. What is the full URL of the delivery page the victim was directed to?*
> 

```powershell
index=* source="xmlwineventlog:microsoft-windows-sysmon/operational" olk.exe host="FB-WKS64"
| table _time CommandLine ParentCommandLine
| sort _time
```

![image.png](GhostConnect%20-%20TA583%20Lab/image%203.png)

- mình thấy một đường link chạy trên chrome được sinh ra từ outlook, chứng tỏ người dùng đã ấn vào link này từ outlook

⇒ đáp án: `http://52.59.253.168/download_invitee.php`

---

> *Q3: The lure page automatically downloaded a malicious script to the host. What is the full source URL it was originally downloaded from?*
> 
- kiểm tra lưu lượng mạng bằng log của suricata xem đường link này chuyển hướng đến đâu
    
    ```powershell
    index=* sourcetype=suricata:json http://52.59.253.168/download_invitee.php
    ```
    

![image.png](GhostConnect%20-%20TA583%20Lab/image%204.png)

- ghi nhận chuyển hướng từ url ban đầu sang một vbscript /E-INVITE.vbs

⇒ đáp án: `http://52.59.253.168/E-INVITE.vbs`

---

> *Q4: Once executed, the dropped script orchestrated the next stage by spawning multiple child processes within seconds. List the two children of wscript.exe in chronological order.*
> 

```powershell
index=* host="FB-WKS64" source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 wscript.exe
| table _time CommandLine  ParentCommandLine
| sort _time
```

![image.png](GhostConnect%20-%20TA583%20Lab/image%205.png)

- ghi nhận người dùng đã ấn vào tệp vbscript kia và script đó đã tạo ra powershell và chrome

=> đáp án: `powershell.exe, chrome.exe`

---

> *Q5: The next-stage payload was retrieved from a legitimate cloud-hosting service. What is the file ID embedded in that download URL?*
> 
- đáp án ở câu trên khi E-INVITE.vbs đã mở một url trên chrome để tải một file trên googledrive

⇒ đáp án: `1Yqzl-L-1FGWm4iOwieRFv9zr0urEEGWR`

---

> *Q6: After extracting the second-stage archive, the user double-clicked the loader executable. What is the full file path of the first-stage loader?*
> 
- mình sẽ tìm hành vi tải file trên googledrive kia tạo ra file thực thi nào trên hệ thống
    
    ```powershell
    index=* host="FB-WKS64" source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=11 earliest="04/21/2026:12:00:00" latest="04/22/2026:00:00:00"
    | table _time Image TargetFilename
    | sort _time
    ```
    

![image.png](GhostConnect%20-%20TA583%20Lab/image%206.png)

- mình thấy chrome tạo ra một file nén 7z và sau đó được giải nén thành FileServer.exe

⇒ đáp án: `FileServer.exe` 

---

> *Q7: Among the loader's discovery commands, one queried a specific scheduled task by name, likely an OPSEC check to verify a prior footprint. What task name was queried?*
> 
- mình sẽ kiểm tra các tiến trình được sinh ra từ file thực thi mã độc FileServer.exe
    
    ```powershell
    index=* source="xmlwineventlog:microsoft-windows-sysmon/operational" ParentCommandLine="*FileServer.exe*"
    | table _time CommandLine ParentCommandLine
    | sort _time
    ```
    
    ![image.png](GhostConnect%20-%20TA583%20Lab/image%207.png)
    
    ![image.png](GhostConnect%20-%20TA583%20Lab/image%208.png)
    

⇒ đáp án: `vulntask`

---

> *Q8: The loader inspected the ACL on a single file, suggesting preparation for a hijack or overwrite. What is the full path of that file?*
> 

![image.png](GhostConnect%20-%20TA583%20Lab/image%209.png)

- icacls là công cụ để kiểm tra các quyền trên file đó

⇒ đáp án: `c:\tasks\schtask.bat`

---

> *Q9: AD enumeration was performed via a wrapper script that was iteratively re-staged in two different filesystem locations during the operation. List both full paths of adf.bat in the order they appeared.*
> 

![image.png](GhostConnect%20-%20TA583%20Lab/image%2010.png)

- attacker đã đưa các lệnh để chạy công cụ AdFind (bị đổi tên thành AF.exe) vào scirpt adf.bat để chạy một thể
- AdFind là công cụ để liệt kê thông tin từ AD cũng như các thư mục LDAP khác

⇒ đáp án: `C:\Windows\Temp\adf.bat, C:\Users\chriskarma\AppData\Roaming\adf.bat`

---

> *Q10: The wrapper script queried four distinct Active Directory object types using LDAP objectcategory filters. List the four objectcategory values in the order the assembly commands ran.*
> 

![image.png](GhostConnect%20-%20TA583%20Lab/image%2011.png)

⇒ đáp án: `computer, person, organizationalUnit, group`

---

> *Q11: After execution, the first-stage loader retrieved and ran a second-stage implant. What is the full file path where it was written to disk?*
> 

![image.png](GhostConnect%20-%20TA583%20Lab/image%2012.png)

⇒ đáp án: `C:\Users\chriskarma\AppData\Local\FileR.exe`

---

> *Q12: What is the SHA256 hash of the second-stage loader?*
> 
- view event đó và mình tìm được sha256 luôn

![image.png](GhostConnect%20-%20TA583%20Lab/image%2013.png)

⇒ đáp án: `8bab731ac2f7d015b81c2002f518fff06ea751a34a711907e80e98cf70b557db`

---

> *Q13: Using the second-stage loader hash from Q12, what malware family does Elastic identify on VirusTotal, and what is the sample’s First Submission timestamp (UTC)?*
> 

![image.png](GhostConnect%20-%20TA583%20Lab/image%2014.png)

![image.png](GhostConnect%20-%20TA583%20Lab/image%2015.png)

⇒ đáp án`SilentConnect, 2026-03-10 18:48:19`

---

> *Q14: One of loaders retrieved an additional payload from a secondary C2 server distinct from the delivery infrastructure. What is the complete URL being fetched?*
> 

![image.png](GhostConnect%20-%20TA583%20Lab/image%2016.png)

⇒ đáp án: `http://34.228.194.206:80/f`

---

> *Q15: A Python reverse shell to the primary C2 reveals the operator's source template, the script ends by spawning a non-native shell binary that wouldn't even resolve on Windows. What is the path of the shell binary in the subprocess.call list?*
> 
- kiểm tra kết nối C2 kia đã tải và thực thi trực tiếp những tiến trình gì
    
    ```powershell
    index=* source="xmlwineventlog:microsoft-windows-sysmon/operational" ParentCommandLine="*powershell.exe*" earliest="04/21/2026:00:00:00" latest="04/22/2026:00:00:00"
    | table _time CommandLine ParentCommandLine
    | sort _time
    ```
    

![image.png](GhostConnect%20-%20TA583%20Lab/image%2017.png)

- thấy một đoạn lệnh reverse shell nhưng attacker nhầm payload cho linux

⇒ đáp án: `/bin/sh`

---

> *Q16: A persistence installer was dropped to the victim's Downloads folder well before the user was induced to execute it. What is the UTC timestamp when this MSI file was first written to disk?*
> 

```powershell
index=* host="FB-WKS64" source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=11 earliest="04/21/2026:12:00:00" latest="04/22/2026:00:00:00" "C:\\Users\\chriskarma\\Downloads*.msi"
| table _time Image TargetFilename
| sort _time
```

![image.png](GhostConnect%20-%20TA583%20Lab/image%2018.png)

⇒ đáp án: `2026-04-21 16:33`

---

> *Q17: The operator's first attempt to archive user data referenced source paths that don't exist on this host,  a clear sign of script-template reuse from a previous engagement. What username appears in those non-existent paths?*
> 
- xem lại đoạn lệnh được sinh ra từ kết nối đến C2 34.228.194.206:80/f
    
    ```powershell
    index=* source="xmlwineventlog:microsoft-windows-sysmon/operational" ParentCommandLine="*powershell.exe*" earliest="04/21/2026:00:00:00" latest="04/22/2026:00:00:00"
    | table _time CommandLine ParentCommandLine
    | sort _time
    ```
    

![image.png](GhostConnect%20-%20TA583%20Lab/image%2019.png)

- attacker đã nén nhầm thư mục của user khác

⇒ đáp án: `jdoe`

---

> *Q18: Before exfiltrating data, the attacker staged the victim's files by compressing two directories into a single archive. What is the full file path of the archive created during this staging step?*
> 

⇒ đáp án: `C:\Windows\Temp\~sys_upd.zip`

---

> *Q19: The operator's PowerShell pipeline transformed the staged archive's bytes into a transmission-safe encoding before POSTing them out over HTTPS. What's the encoding scheme used and the full destination URL?*
> 

![image.png](GhostConnect%20-%20TA583%20Lab/image%2020.png)

⇒ đáp án: `base64, https://52.59.253.168/upload`