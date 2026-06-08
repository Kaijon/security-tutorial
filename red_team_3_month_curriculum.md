# 🔴 三個月資安紅隊專家實戰養成計畫 (Red Team Specialist Training Program)

本教程旨在提供一份為期三個月（12 週）的系統性學習指引，幫助資安從業人員或具備基礎 IT 知識的學員，逐步掌握紅隊（Red Team）演練的核心觀念、工具鏈及實戰技能。

> [!NOTE]
> **紅隊演練 (Red Teaming) vs 滲透測試 (Penetration Testing)**
> 滲透測試主要關注「尋找與利用盡可能多的漏洞」，而紅隊演練則是在「模擬真實世界 APT 攻擊者，以特定業務目標（如獲取敏感數據、控制域控制器）為導向，並測試藍隊（Blue Team/SOC）的偵測與防禦能力」。

---

## 🎯 目標與先備知識

### 預期目標
* **掌握紅隊思維**：學會從攻擊者視角思考，避開偵測，尋找最脆弱的鏈結。
* **熟悉主流工具**：熟練操作 Nmap, Burp Suite, Metasploit, BloodHound, Chisel, Havoc/Sliver 等。
* **精通內網攻防**：具備 Windows Active Directory (AD) 網域環境的漏洞利用與橫向移動能力。
* **對接國際認證**：本課程設計涵蓋 OSCP (OffSec Certified Professional) 與 CRTO (Certified Red Team Operator) 的核心考點。

### 先備知識
* 基礎網路知識（TCP/IP、DNS、HTTP 協議、常見通訊埠）
* Linux 與 Windows 系統基本操作（命令列、服務管理）
* 基礎程式能力（能看懂 Python、Bash 或 PowerShell 腳本，並進行微調）

---

## 📅 第一個月：資安基礎、偵察與環境建置
本月重點在於打下紮實的底層基礎，學會收集目標情報，並搭建屬於自己的測試實驗室。

```mermaid
graph TD
    A[Week 1: 底層與網路基礎] --> B[Week 2: 網頁安全與自動化腳本]
    B --> C[Week 3: 開源情報 OSINT 與主動偵察]
    C --> D[Week 4: 漏洞評估與個人實驗室建置]
```

### 🗓️ Week 1：底層系統與網路核心
* **學習目標**：理解 Linux/Windows 的內部構造與核心網路協議。
* **核心主題**：
  * **Linux Internals**：權限機制（rwx, SUID/SGID）、行程管理、`/proc` 目錄、日誌系統。
  * **Windows Internals**：Windows API、行程與執行緒、登錄檔（Registry）、Access Tokens、LSASS。
  * **網路協議深究**：DNS 解析流程、HTTP/S 請求結構、TCP/UDP 三向交握、ARP 運作原理。
* **推薦實作**：
  * 使用 Command Line 查詢 Linux 系統日誌與網路連線。
  * 使用 Process Hacker 觀察 Windows 中的 `lsass.exe`、`svchost.exe` 行程。
* **核心工具**：SSH, Wireshark, Process Hacker, Sysinternals Suite.

### 🗓️ Week 2：Web 基礎與程式自動化
* **學習目標**：掌握 Web 應用的運作方式，並具備編寫簡單自動化工具的能力。
* **核心主題**：
  * **Web 運作機制**：Session, Cookie, JWT, SOP (同源政策), CORS 跨來源資源共用。
  * **Bash 腳本**：快速自動化處理文字、IP 列表、迴圈掃描。
  * **Python 腳本**：利用 `requests` 庫編寫自訂 PoC（漏洞證明）與 Exploit 腳本。
* **推薦實作**：
  * 用 Python 寫一個簡單的 Subdomain 爆破器。
  * 用 Bash 寫一個將 Nmap 輸出結果過濾出開放 Port 的一鍵腳本。
* **核心工具**：Python, Bash, VS Code, cURL.

### 🗓️ Week 3：開源情報收集 (OSINT) 與偵察
* **學習目標**：在不觸發警報的情況下，收集目標企業的公開情報與資產。
* **核心主題**：
  * **被動偵察 (Passive Recon)**：Google Hacking (Dorks)、Shodan/Censys 搜尋、Domain WHOIS、Certificate Transparency Logs (CRT.sh)。
  * **主動偵察 (Active Recon)**：子域名爆破、DNS 區域傳送 (Zone Transfer)、虛擬主機（Vhost）發現。
  * **社交工程準備**：在 LinkedIn 收集目標公司員工名單、電子郵件格式命名規律。
* **推薦實作**：
  * 使用 Google Dorks 尋找特定企業暴露在外的 PDF 敏感文件。
  * 使用 Subfinder 與 Amass 繪製目標組織的子網域名稱拓撲。
* **核心工具**：Shodan, Amass, Subfinder, Dnsrecon, Harvester.

### 🗓️ Week 4：漏洞評估與靶機實驗室建置
* **學習目標**：建立個人的虛擬漏洞測試環境，學習漏洞評估流程。
* **核心主題**：
  * **虛擬化技術**：VirtualBox 或 VMware Workstation 的網卡設定（NAT Network, Host-Only）。
  * **漏洞掃描**：使用漏洞掃描器發現已知漏洞（CVE），理解掃描器原理（指紋比對與非破壞性檢測）。
  * **威脅建模**：了解 MITRE ATT&CK 框架，將偵察到的資料進行威脅分類。
* **推薦實作**：
  * 在虛擬機中下載並安裝 Kali Linux 與 Windows 10/Server 靶機。
  * 使用 Nessus/OpenVAS 對靶機進行一次漏洞掃描，並學習解讀報告。
* **核心工具**：VirtualBox/VMware, Kali Linux, Nessus Home Edition.

---

## 📅 第二個月：初始存取與系統漏洞利用
本月重點在於如何突破目標邊界（Web、系統漏洞、社交工程），取得受害者系統的初始控制權，並在系統內提升權限。

```mermaid
graph TD
    A[Week 5: Web 滲透與邊界突破] --> B[Week 6: 社交工程與初始存取]
    B --> C[Week 7: 系統漏洞利用與 Shell 控制]
    C --> D[Week 8: 本地端權限提升]
```

### 🗓️ Week 5：網頁漏洞利用 (Web Exploitation)
* **學習目標**：理解並能手動利用 OWASP Top 10 的關鍵漏洞。
* **核心主題**：
  * **注入漏洞**：SQL Injection（Union-based, Error-based, Blind）、Command Injection。
  * **控制不當與偽造**：SSRF (Server-Side Request Forgery)、CSRF、IDOR (越權)。
  * **文件與反序列化**：LFI/RFI (本地/遠端文件包含)、反序列化漏洞（Deserialization）。
  * **API 滲透**：RESTful API 繞過與未授權存取。
* **推薦實作**：
  * 在 PortSwigger Web Security Academy 上完成 SQLi, SSRF, LFI 相關靶場。
  * 使用 Burp Suite 進行攔截、修改 Request、重放（Repeater）與暴力破解（Intruder）。
* **核心工具**：Burp Suite, SQLmap, Dirsearch, Gobuster.

### 🗓️ Week 6：社交工程與初始存取 (Initial Access)
* **學習目標**：模擬真實世界的釣魚攻擊與憑證收集。
* **核心主題**：
  * **釣魚郵件設計**：發信伺服器設定（SPF, DKIM, DMARC 繞過）、郵件模板設計。
  * **惡意載荷 (Payload)**：巨集文件 (VBA)、LNK 捷徑檔、HTA (HTML Application) 的利用。
  * **密碼攻擊**：Password Spraying (密碼噴灑)、Credential Stuffing (憑證填充)、暴力破解防護繞過。
* **推薦實作**：
  * 使用 Gophish 架設釣魚演練平台。
  * 製作一個簡單的 Windows LNK 捷徑檔，執行後會回連 Shell。
* **核心工具**：Gophish, Evilginx2 (中間人釣魚), Hashcat.

### 🗓️ Week 7：系統漏洞利用與 Shell 管理
* **學習目標**：利用已知系統漏洞，並在取得控制權後管理不同類型的 Shell。
* **核心主題**：
  * **漏洞庫利用**：Exploit-DB 的搜尋與編譯、GitHub 上的 PoC 代碼審查與修改（避免惡意後門）。
  * **Metasploit 框架**：模組結構（Exploits, Payloads, Auxiliaries, Post）、Meterpreter 運作機制。
  * **Shell 技術**：Bind Shell vs Reverse Shell、Webshell (PHP, ASPX, JSP)、Shell 升級與穩定化（TTY 升級）。
* **推薦實作**：
  * 利用 Metasploit 對一台未修補 MS17-010 (EternalBlue) 的 Windows 系統進行漏洞利用。
  * 實作將 Reverse nc shell 升級為互動式 TTY Shell (`python -c 'import pty; pty.spawn("/bin/bash")'`)。
* **核心工具**：Metasploit Framework, Searchsploit, Netcat (nc), Socat.

### 🗓️ Week 8：本地權限提升 (Privilege Escalation)
* **學習目標**：在已取得低權限帳號的系統上，提權至 Root (Linux) 或 SYSTEM (Windows)。
* **核心主題**：
  * **Linux 提權**：SUID 檔案利用（GTFOBins）、不安全的 Cron Job、Sudo 配置錯誤、核心漏洞 (Kernel Exploits)。
  * **Windows 提權**：UAC 繞過 (UAC Bypass)、DLL Hijacking、Unquoted Service Paths (未加引號服務路徑)、AlwaysInstallElevated。
  * **敏感資訊搜尋**：設定檔中的明文密碼、記憶體中的憑證。
* **推薦實作**：
  * 練習手動與自動化工具（PEASS-ng）尋找靶機上的提權漏洞。
  * 手動利用 Windows 服務路徑未加引號（Unquoted Service Path）進行提權。
* **核心工具**：LinPEAS, WinPEAS, PowerUp, Local Potato (Windows 提權工具).

---

## 📅 第三個月：AD 域滲透、橫向移動與紅隊規避
本月是紅隊演練的核心精髓。你將學習如何在企業常見的 Active Directory 網域環境中前進，並使用紅隊專用的 Command & Control (C2) 框架。

```mermaid
graph TD
    A[Week 9: Active Directory 網域滲透] --> B[Week 10: 橫向移動與內網穿透]
    B --> C[Week 11: C2 基礎與防毒繞過]
    C --> D[Week 12: 實戰演練與報告撰寫]
```

### 🗓️ Week 9：Active Directory (AD) 網域滲透
* **學習目標**：理解企業級 AD 網域架構，並掌握主流的 AD 攻擊鏈。
* **核心主題**：
  * **AD 基礎**：LDAP、Kerberos 協議原理（AS-REQ, AS-REP, TGS-REQ, TGS-REP, AP-REQ）、GPO、網域控制器 (DC)。
  * **憑證獲取**：LSASS 記憶體傾印 (Dumping)、SAM 資料庫讀取、Kerberoasting、AS-REP Roasting。
  * **權限維持與票據**：Golden Ticket (黃金票據)、Silver Ticket (銀級票據)、Pass-the-Hash (PtH)、Pass-the-Ticket (PtT)。
* **推薦實作**：
  * 使用 BloodHound 收集 AD 網域資訊，分析出最快抵達 Domain Admin 的攻擊路徑。
  * 實作 Kerberoasting 攻擊，並使用 Hashcat 破解服務帳號密碼。
* **核心工具**：Mimikatz, BloodHound, Impacket (secretsdump, psexec, wmiexec), Rubeus.

### 🗓️ Week 10：橫向移動與內網穿透 (Lateral Movement & Pivoting)
* **學習目標**：在隔離的內網環境中穿梭，建立穩固的跳板通道。
* **核心主題**：
  * **橫向移動 (Lateral Movement)**：使用 WMI, WinRM, PsExec 遠端執行指令。
  * **連接埠轉發與穿透 (Port Forwarding & Pivoting)**：Local/Remote/Dynamic Port Forwarding。
  * **代理技術**：SOCKS 代理、Sshuttle、Chisel、Proxychains。
* **推薦實作**：
  * 架設多層內網環境（雙網卡靶機），使用 Chisel 建立 SOCKS 代理，讓 Kali 能掃描並存取第三層內網的機器。
* **核心工具**：Chisel, Proxychains, Plink, SSH, WinRM.

### 🗓️ Week 11：紅隊 C2 框架與基本防禦規避 (Defense Evasion)
* **學習目標**：架設命令與控制（C2）基礎設施，理解 EDR/AV 防禦原理與規避技巧。
* **核心主題**：
  * **C2 框架**：Beaconing 概念、HTTP/DNS/SMB 監聽器 (Listeners)。
  * **防禦規避 (Bypass)**：AMSI (Antimalware Scan Interface) 繞過、PowerShell 混淆、Living off the Land Binaries (LOLBAS)。
  * **載荷封裝**：使用開源封裝器（如 ScareCrow, Inveigh）繞過防毒軟體靜態掃描。
* **推薦實作**：
  * 架設 Sliver 或 Havoc C2 伺服器，生成並在 Windows 靶機上執行 Beacon 取得控制權。
  * 觀察防毒軟體對一般 Payload 的反應，並實作簡單的混淆技術以繞過偵測。
* **核心工具**：Sliver C2, Havoc C2, Cobalt Strike (選修), ScareCrow, Obfuscation tools.

### 🗓️ Week 12：綜合紅隊演練、紫隊與報告撰寫
* **學習目標**：整合所有學到的技術進行實戰模擬，並撰寫專業的紅隊演練報告。
* **核心主題**：
  * **戰術整合**：從 Initial Access -> PrivEsc -> Pivoting -> AD Domination 的完整攻擊鏈演練。
  * **紅藍對抗與紫隊 (Purple Teaming)**：與防守方（藍隊）對齊時間軸（Timeline alignment），分析哪些攻擊觸發了警報。
  * **紅隊報告撰寫**：如何將技術細節轉化為高階主管與技術人員都能理解的報告（包含 Remediation 建議）。
* **推薦實作**：
  * 完成 Hack The Box Pro Labs (例如 Dante 或 Zephyr) 或 TryHackMe 的 Wreath 內網靶場。
  * 根據演練結果，撰寫一份包含 MITRE ATT&CK 映射與修補建議的紅隊報告。
* **核心工具**：Draw.io (繪製攻擊拓撲), Markdown/Word 報告模板.

---

## 🛠️ 實戰靶場與學習資源

> [!TIP]
> **「只看書學不會紅隊，動手操作才是關鍵。」**
> 建議每週至少花 50% 以上的時間在靶場實作。

### 1. 線上練習平台
* **TryHackMe (THM)**：適合新手。
  * 推薦路徑：*Jr Penetration Tester* ➡️ *Offensive Pentesting* ➡️ *Red Teaming*。
* **Hack The Box (HTB)**：適合中高級學者。
  * 推薦練習：HTB Machines (Active, Retired), *Dante* Pro Lab, *Zephyr* Pro Lab。
* **PortSwigger Web Security Academy**：全球最頂尖的 Web 安全免費學習平台。

### 2. 書籍與部落格推薦
* 《The Hack Playbook 3》 - Peter Kim (紅隊實戰聖經)
* 《Red Team Development and Operations》 - Joe Vest
* **Red Team Notes** (ired.team)：極佳的紅隊技術手冊，包含各種 Bypass 與 AD 攻防手法。
* **LOLBAS Project** / **GTFOBins**：內建命令繞過百科全書。

---

## 🎓 推薦國際證照路徑

為了檢驗學習成果並提升職場競爭力，建議以以下證照為學習目標：

| 證照名稱 | 授證機構 | 難易度 | 考試形式 | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| **eJPT** | INE | 🟢 初級 | 實戰靶機 | 適合第一個月結束後檢驗基礎。 |
| **OSCP** | OffSec | 🟡 中級 | 24小時實戰 | 滲透測試黃金證照，檢驗單兵作戰能力與 Web/OS 漏洞利用。 |
| **CRTO** | Zero-Point Security | 🟡 中級 | 48小時 AD 靶機 | 紅隊網域安全首選證照，主要使用 Cobalt Strike 進行演練。 |
| **OSEP** | OffSec | 🔴 高級 | 48小時實戰 | 專注於防禦規避、沙箱繞過與內網滲透。 |
