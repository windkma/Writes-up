# NerisBot Lab

Scenario
Unusual network activity has been detected within a university environment, indicating potential malicious intent. These anomalies, observed six hours ago, suggest the presence of command and control (C2) communications and other harmful behaviors within the network.

Your team has been tasked with analyzing recent network traffic logs to investigate the scope and impact of these activities. The investigation aims to identify command and control servers and uncover malicious interactions.

> *Q1: During the investigation of network traffic, unusual patterns of activity were observed in Suricata logs, suggesting potential unauthorized access. One external IP address initiated access attempts and was later seen downloading a suspicious executable file. This activity strongly indicates the origin of the attack.*
> 
- việc đầu tiên mà mình làm là xem có những sourcetype nào
    
    ```powershell
    | metadata type=sourcetypes | table sourcetype
    ```
    
    ![image.png](NerisBot%20Lab/image.png)
    
- đề nói có một ip đang tải xuống nhiều file thực thi, nên mình sẽ tìm trong suricata và lọc ra user agent, url trong lưu lượng
    
    ```powershell
    sourcetype="suricata" event_type="http" 
    | stats values(http.http_user_agent) as user_agents, values(http.url) as urls, values(src_ip) as server by dest_ip
    ```
    
    ![image.png](NerisBot%20Lab/image%201.png)
    
- mình thấy có địa chỉ này tải nhiều file .exe về và nó sử dụng trình duyệt Microsoft Internet Explorer 6.0 quá là cũ. Nên đây có thể là máy đã bị compromised và đang tải các file thực thi chứa mã độc về.

⇒ đáp án: `195.88.191.59` 

---

> *Q2: Investigating the attacker’s domain helps identify the infrastructure used for the attack, assess its connections to other threats, and take measures to mitigate future attacks. What is the domain name of the attacker server?*
> 
- tra địa chỉ 195.88.191.59 trong event_type:dns của suricata
    
    ```powershell
    sourcetype="suricata" event_type=dns 195.88.191.59
    ```
    
    ![image.png](NerisBot%20Lab/image%202.png)
    

⇒ đáp án: `nocomcom.com`

---

> *Q3: Knowing the IP address of the targeted system helps focus remediation efforts and assess the extent of the compromise. What is the IP address of the system that was targeted in this breach?*
> 
- đáp án là trường server ở câu 1

⇒ đáp án: `147.32.84.165`

---

> *Q4: Identify all the unique files downloaded to the compromised host. How many of these files could potentially be malicious?*
> 
- trong zeek:files, lưu lại thông tin chi tiết về các tệp được truyền tải qua mạng. Mình sẽ kiểm trích ra hash của các file kia và kiểm tra trên virustotal

```powershell
sourcetype="zeek:files" AND tx_hosts IN ("195.88.191.59", "60.190.223.75", "94.63.149.152") 
| table filename, md5 
| dedup md5
```

- tx_hosts (Transmitting Hosts): máy gửi tệp
- rx_hosts (Receiving Hosts): máy nhận tệp

![image.png](NerisBot%20Lab/image%203.png)

![image.png](NerisBot%20Lab/image%204.png)

- mình kiểm tra thì có 5 hash là mã độc

⇒ đáp án: `5`

---

> *Q5: What is the SHA256 hash of the malicious file disguised as a **`.txt`** file?*
> 
- vì zeek:files không ghi nhận tên file hay url nên mình sẽ tìm số byte truyền qua trên suricata tương ứng với zeek:files
    
    ```powershell
    sourcetype="suricata" event_type="http" dest_ip="195.88.191.59" url="/kx4.txt"
    ```
    
    ![image.png](NerisBot%20Lab/image%205.png)
    
- tìm được bytes của file này thì mình sẽ tìm đúng số byte trong zeek:files

```powershell
sourcetype="zeek:files" seen_bytes=37376
```

![image.png](NerisBot%20Lab/image%206.png)

- md5 = 564048b35da9d447f2e861d5896d908d
- vì đề yêu cầu sha256 nên mình tra trên virustotal

![image.png](NerisBot%20Lab/image%207.png)

⇒ đáp án: `6fbc4d506f4d4e0a64ca09fd826408d3103c1a258c370553583a07a4cb9a6530`