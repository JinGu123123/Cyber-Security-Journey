位置：attack.mitre.org
ATT&CK 是从真实攻击中提炼出来的行为方式，CVE 是漏洞库
Tactic 是目标，Technique 是为实现该目标采用的做法
核心动作：贴编号（映射）→ 看覆盖 → 找盲区

目前 mini-IDS 映射

| mini-IDS 规则              | Technique                       | Tactic    |
| ------------------------ | ------------------------------- | --------- |
| 端口扫描（5 秒 / 10 端口）        | T1046 Network Service Discovery | Discovery |
| 慢速端口扫描（60 秒 / 15 端口）     | T1046                           | Discovery |
| SYN Flood（1 秒 / 100 SYN） | T1498 Network Denial of Service | Impact    |

检测思路

| 平台      | 看什么 → 什么算可疑                                  |
| ------- | -------------------------------------------- |
| Windows | 关联进程创建、套接字连接和连续目标 IP 探测，发现执行网络枚举的进程          |
| Linux   | 审计 + NetFlow/pcap 遥测，看有没有工具或脚本快速连接多个服务或主机    |
| macOS   | Bonjour/mDNS 多播探测，或 dns-sd、nmap 之类的定向扫描      |
| 容器      | netcat、curl 或自定义二进制，对同命名空间 / VPC 子网内其他服务横向发现 |
