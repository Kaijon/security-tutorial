# 🔴 Day 1：Linux 核心結構與權限機制 (Linux Internals & Permissions)

歡迎來到「三個月資安紅隊專家養成計畫」的第一天！
今天的目標是深入理解 **Linux 系統的底層結構** 與 **檔案權限機制**。這些知識是未來進行「Linux 本地提權 (Local Privilege Escalation)」與「後滲透 (Post-Exploitation)」的最重要基石。

---

## 📖 核心知識點

### 1. Linux 目錄結構（重要目錄的資安意義）

在 Linux 中，「一切皆檔案」。以下是紅隊人員最關心的幾個目錄：

*   `/etc`：存放系統設定檔。
    *   `/etc/passwd`：列出系統所有使用者。歷史上曾存放密碼雜湊，現在為所有人可讀。
    *   `/etc/shadow`：存放使用者的加密密碼雜湊（Password Hash），**僅 root 可讀**。如果紅隊能讀取此檔案，就能進行離線密碼破解。
    *   `/etc/sudoers`：定義哪些使用者可以使用 `sudo` 提升至 root 權限。
*   `/proc`：一個虛擬檔案系統，反映記憶體與行程（Process）的即時狀態。
    *   `/proc/self/environ`：目前行程的環境變數。有時可利用於 Web LFI 漏洞以獲取 Shell。
*   `/var/log`：存放系統與服務的日誌。紅隊在完成任務後，常需分析此目錄以了解藍隊的監控範圍，或在必要時進行「足跡清理」（注意：合規演練中需謹慎操作）。
*   `/tmp` 與 `/dev/shm`：暫存目錄。通常所有使用者皆有寫入權限，是紅隊上傳攻擊工具、腳本的首選落腳點。`/dev/shm` 更是直接寫入記憶體，速度快且不易在硬碟留下痕跡。

---

### 2. 標準檔案權限 (rwx)

使用 `ls -l` 可以看到檔案的權限標記，例如 `-rwxr-xr-x`：

| 類型 | 擁有者 (User) | 群組 (Group) | 其他人 (Others) |
| :---: | :---: | :---: | :---: |
| `-` (檔案) | `rwx` (讀/寫/執行) | `r-x` (讀/無寫/執行) | `r-x` (讀/無寫/執行) |

*   **讀取 (r)**：數值為 **4**。對目錄而言，代表可列出目錄內容。
*   **寫入 (w)**：數值為 **2**。對目錄而言，代表可建立、刪除或重新命名目錄下的檔案。
*   **執行 (x)**：數值為 **1**。對目錄而言，代表可進入該目錄（`cd`）。

**權限八進位表示法**：
*   `chmod 755 filename` ➡️ `rwxr-xr-x` (4+2+1, 4+1, 4+1)
*   `chmod 644 filename` ➡️ `rw-r--r--` (4+2, 4, 4)

---

### 3. 特殊權限 (SUID / SGID / Sticky Bit)

這是紅隊提權（Privilege Escalation）的核心觀念。

#### ① SUID (Set Owner User ID)
當一個檔案被設定 SUID 時，**任何執行該程式的使用者，都會以「該檔案擁有者」的權限來執行**，而非執行者自身的權限。
*   **表示方式**：擁有者權限的 `x` 會變成小寫 `s`（若原本無執行權，則為大寫 `S`）。例如：`-rwsr-xr-x`。
*   **典型範例**：`/usr/bin/passwd`。因為修改密碼需要寫入僅 root 可讀寫的 `/etc/shadow`，所以 `passwd` 必須具備 SUID（屬於 root），讓一般使用者執行時能暫時獲得 root 權限寫入密碼。
*   **安全風險**：若管理員將不安全的程式（如 `find`, `vim`, `bash`）設定了 SUID，攻擊者即可利用這些程式以 root 身分執行任意指令。這就是 **GTFOBins** 提權技術的來源。

#### ② SGID (Set Group ID)
類似 SUID，執行者會獲得「該檔案所屬群組」的權限。若設在目錄上，在該目錄下建立的新檔案會自動繼承該目錄的群組。
*   **表示方式**：群組權限的 `x` 會變成 `s`。

#### ③ Sticky Bit (粘滯位)
通常設定在共享目錄（如 `/tmp`）。
*   **效果**：只有檔案的擁有者、目錄的擁有者或 root 才能刪除或修改該目錄下的檔案。即使其他人對該目錄有 `w` (寫入) 權限，也無法刪除別人的檔案。
*   **表示方式**：其他人權限的 `x` 會變成 `t`。例如：`drwxrwxrwt`。

---

## 🛠️ 實戰演練 (Hands-on Lab)

讓我們在本地端（您的 Mac 終端機）進行權限與 SUID 的操作演練。

### 步驟 1：建立測試帳號與環境
開啟終端機，建立一個測試目錄與兩個檔案：

```bash
mkdir -p /Users/kc/workplace/security/day1_lab
cd /Users/kc/workplace/security/day1_lab

# 建立一般檔案
echo "Secret Data" > secret.txt
chmod 600 secret.txt # 僅擁有者可讀寫
```

### 步驟 2：理解特殊權限 SUID 的威力
我們來寫一個簡單的 C 語言程式，它會嘗試讀取我們的 `secret.txt`：

1. 建立 `reader.c` 原始碼：
   ```c
   #include <stdio.h>
   #include <stdlib.h>
   #include <unistd.h>

   int main() {
       // 印出目前的真實 UID 與有效 UID (Effective UID)
       printf("Real UID: %d, Effective UID: %d\n", getuid(), geteuid());
       
       FILE *file = fopen("secret.txt", "r");
       if (file == NULL) {
           perror("Error opening file");
           return 1;
       }
       
       char ch;
       while ((ch = fgetc(file)) != EOF) {
           putchar(ch);
       }
       fclose(file);
       return 0;
   }
   ```
2. 編譯程式：
   ```bash
   gcc reader.c -o reader
   ```
3. 測試執行：
   ```bash
   ./reader
   ```
   此時應該可以順利讀取，因為你是 `secret.txt` 的擁有者。

4. 現在我們模擬「不同使用者」的情境。建立另一個沒有讀取權限的測試檔案，並將 `reader` 的擁有者設為他人，或者設定 SUID（注意：macOS 對於 Shell 腳本的 SUID 有嚴格防護，但編譯好的二進位檔仍遵循此規則）。

> [!WARNING]
> 在真實紅隊情境中，我們會使用以下指令搜尋系統中所有具備 SUID 的檔案：
> ```bash
> find / -perm -4000 -type f 2>/dev/null
> ```
> 此指令會尋找權限包含 `4000`（即 SUID）的檔案，並將錯誤訊息（如 Permission Denied）導向 `/dev/null`。

---

## 📝 本日挑戰與思考題

1. **思考題**：如果系統管理員將 `/usr/bin/find` 設為 SUID root，低權限使用者要如何利用它提權取得 root shell？（提示：查閱 [GTFOBins](https://gtfobins.github.io/) 中關於 `find` 的 SUID 利用方式）。
2. **實作題**：請在終端機執行 `find /usr/bin -perm -4000 -type f 2>/dev/null`，觀察 macOS 系統中有哪些預設的 SUID 程式，並思考為什麼它們需要 SUID 權限。

---

## 📚 延伸閱讀資源
*   [GTFOBins 官方網站](https://gtfobins.github.io/)：查閱各種 Linux 常見二進位檔的提權手法。
*   [TryHackMe: Linux Fundamentals](https://tryhackme.com/module/linux-fundamentals)：極佳的 Linux 入門引導課程。

**祝你 Day 1 學習愉快！完成閱讀與本地實作後，請告訴我，我們將推進至 Day 2。**
