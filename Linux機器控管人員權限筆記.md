# Linux 使用者群組管理指南

## 目錄
- [使用者群組管理命令](#使用者群組管理命令)
- [權限管理基礎](#權限管理基礎)
- [Linux 群組類別說明](#linux-群組類別說明)
- [進階權限管理](#進階權限管理)
- [實際應用場景](#實際應用場景)
- [常見問題排解](#常見問題排解)
- [安全性建議](#安全性建議)
- [注意事項](#注意事項)
- [相關資源](#相關資源)

## 使用者群組管理命令

### 添加使用者 前 修改以下設定
```bash
SHELL=/bin/bash
SKEL=/etc/skel
```

### 建立帳號
```bash
sudo useradd -m -G sudo USER666 
```
-m (make)


建立使用者的家目錄 (/home/USER666)

同時會從 /etc/skel 複製基本設定檔案到新的家目錄

包含：.bashrc、.profile 等檔案

-G sudo (Groups)

將新使用者加入額外的群組

這裡是加入 sudo 群組

如果這裡使用-g 會使該使用者 主要群組與額外群組 都是sudo的情形

### 刪除帳號

userdel 命令可以用來刪除用戶，但是！它默認 只會刪除 /etc/passwd 檔案中的用戶訊息，

其他相關的用呼資料都不會刪除（用戶目錄不會刪除）
如果 要刪除其他用戶資料則需添加 -r 操作
```bash
## 查看所有用戶
tail /etc/passwd

## 刪除 `account_no_options` 用戶
userdel -r account_no_options

## 再次查看是否被刪除
tail /etc/passwd
```



### 改密碼
```bash
passwd USER666
```
此時登入出現錯誤 
Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

Could not chdir to home directory /home/SbUser36: No such file or directory
/usr/bin/xauth:  error in locking authority file /home/SbUser36/.Xauthority

是因為沒執行下面的語法

```bash
SHELL=/bin/bash
SKEL=/etc/skel
```

SHELL=/bin/bash

設定新建使用者的預設 shell 為 /bin/bash
這會影響使用 useradd 建立的新使用者
bash 是最常用的 shell，提供命令列補完、歷史記錄等功能

SKEL=/etc/skel

指定新使用者家目錄的範本目錄位置
當建立新使用者時，會將 /etc/skel 目錄下的所有檔案複製到新使用者的家目錄

通常包含：
.bashrc
.profile
.bash_logout
其他預設設定檔



### 添加使用者到群組
```bash
sudo usermod -aG root USER666
```
命令說明：
- `sudo`: 以超級使用者權限執行
- `usermod`: 修改使用者帳戶的工具
- `-a`: append，添加到現有群組，而不是替換
- `-G`: 指定要加入的群組
- `root`: 要加入的目標群組
- `USER666`: 要被修改的使用者名稱

### 從群組中移除使用者
```bash
sudo deluser USER666 root
```
使用此語法時，可能會執行失敗 如果遇到的情形是(may not del ... primary)
這代表sudo是該會員的主要群組
需要用下面的方式刪除
```bash
sudo usermod -g docker -aG sudo USER666 
```
-aG後面需要保留該會員需要的次要群組 如果沒有填寫
該會員只會剩下docer群組

## 權限管理語法解釋
-c 修改使用者的說明資訊，對應於修改 /etc/passwd 檔案中使用者資訊的第 5 個資訊

-d 修改使用者的主目錄，對應於修改 /etc/passwd 檔案中目標使用者資訊的個資訊

-e 修改使用者的失效日期，格式為 "YYYY-MM-DD"，對應於修改 /etc/shadow 檔案使用者密碼資訊的第 8 個資訊

-g 修改使用者的初始群組，對應於修改 /etc/passwd 檔案使用者資訊的第 4 資訊（GID）

-u 修改使用者的 UID，對應於修改 /etc/passwd 檔案使用者資訊的第 3 個資訊（UID）

-G 修改使用者的附加群組，其實就是把使用者加入其他使用者群組，即修改 /etc/group 檔案

-l 修改使用者名稱

-L 暫時鎖定使用者（Lock）

-U 解鎖使用者（Unlock），和 -L 對應

-s 修改使用者的登入 Shell，預設是 /bin/bash


### 檢查使用者群組
```bash
# 檢查使用者所屬群組
groups USER666

# 查看詳細資訊
id USER666
```

## 權限管理基礎

### 常用權限管理命令
```bash
# 查看檔案權限
ls -l filename

# 修改檔案權限
chmod 755 filename
chmod u+x filename

# 修改檔案擁有者
chown user:group filename

# 遞迴修改目錄權限
chmod -R 755 directory/
chown -R user:group directory/
```

### 權限數字表示法
權限數字對應：
- 4: 讀取權限 (r)
- 2: 寫入權限 (w)
- 1: 執行權限 (x)

常見組合：
- 777 (rwxrwxrwx): 完全權限
- 755 (rwxr-xr-x): 擁有者可讀寫執行，群組和其他人可讀和執行
- 644 (rw-r--r--): 擁有者可讀寫，群組和其他人只能讀

### 重要目錄權限建議
標準權限設定：
- /etc: 755
- /home: 755
- /var/log: 755
- /usr/bin: 755
- /tmp: 1777 (sticky bit)
- /root: 700

## Linux 群組類別說明

### 1. 系統預設重要群組

#### root 群組
- GID: 0
- 最高權限群組
- 通常只有 root 使用者屬於此群組
- 擁有完整的系統控制權限

#### sudo 群組
- 可以使用 `sudo` 命令的使用者群組
- 成員可以暫時提升至 root 權限
- 比直接使用 root 更安全
- Ubuntu 系統中常用

#### wheel 群組
- 在某些 Linux 發行版（如 CentOS）中類似 sudo 群組
- 傳統上用於管理員權限控制

#### adm 群組
- 系統管理群組
- 可以查看系統日誌
- 通常用於系統監控

### 2. 系統服務相關群組

#### daemon 群組
- 用於系統服務程序
- 通常權限受限
- 用於背景服務運行

#### sys 群組
- 系統群組
- 用於系統程序和設備存取

### 3. 硬體存取群組

#### disk 群組
- 可以存取硬碟設備
- 具有直接讀寫硬碟的權限

#### video 群組
- 可以存取顯示卡設備
- 用於圖形化介面存取

#### audio 群組
- 可以存取音效設備
- 控制聲音相關硬體

### 4. 網路相關群組

#### network 群組
- 網路管理相關權限
- 可以配置網路設定

#### docker 群組
- Docker 容器管理權限
- 可以執行 Docker 命令

### 5. 檔案系統群組

#### www-data 群組
- Web 伺服器使用的群組
- 用於網站檔案存取

#### ftp 群組
- FTP 服務相關
- 用於 FTP 檔案傳輸

### 6. 使用者相關群組

#### users 群組
- 一般使用者群組
- 基本系統使用權限

#### staff 群組
- 進階使用者群組
- 通常具有額外權限

## 進階權限管理

### 特殊權限位 (Special Permission Bits)
- SUID (4000): 執行時以擁有者權限運行
- SGID (2000): 執行時以群組權限運行
- Sticky Bit (1000): 只有擁有者能刪除檔案

常見用例：
- SUID: /usr/bin/passwd
- SGID: /usr/bin/write
- Sticky Bit: /tmp 目錄

### ACL (Access Control Lists) 使用
```bash
# 查看 ACL
getfacl filename

# 設定 ACL
setfacl -m u:user:rwx filename
setfacl -m g:group:rx filename

# 移除 ACL
setfacl -x u:user filename
```

## 實際應用場景

### Web 服務設定
```bash
# 設定 Apache/Nginx 網站目錄權限
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html

# 設定 SSL 憑證權限
sudo chmod 600 /etc/ssl/private/ssl-cert.key
```

### Docker 環境設定
```bash
# 添加使用者到 docker 群組
sudo usermod -aG docker $USER

# 設定 Docker 目錄權限
sudo chown root:docker /var/run/docker.sock
```

## 常見問題排解

### 權限問題診斷
1. 權限被拒絕
   ```bash
   # 檢查檔案權限
   ls -l filename
   # 檢查目錄權限
   ls -ld directory
   # 檢查完整路徑權限
   namei -l /path/to/file
   ```

2. 群組變更未生效
   - 使用者重新登入
   - 檢查 /etc/group
   - 使用 `newgrp` 命令

## 安全性建議

### 群組管理最佳實踐
1. 定期審查 sudo 群組成員
2. 避免直接使用 root 帳號
3. 為不同服務建立專屬使用者和群組
4. 定期檢查特殊權限檔案
5. 使用 ACL 進行更細緻的權限控制

## 注意事項
1. 修改使用者群組時需要使用 sudo 權限
2. 更改群組後，使用者可能需要重新登入才能生效
3. 建議遵循最小權限原則，不要過度授權
4. 定期檢查重要群組的成員列表
5. 重要系統檔案更改權限時需特別謹慎
6. 設定權限時應考慮安全性與可用性的平衡

## 相關資源 (AI提供)
- [Linux 使用者和群組管理官方文件](https://www.kernel.org/doc/html/latest/admin-guide/index.html)
- [Ubuntu 群組管理指南](https://help.ubuntu.com/community/GroupHowto)
- [Linux 權限管理詳解](https://wiki.archlinux.org/title/File_permissions_and_attributes)
- [ACL 使用指南](https://wiki.archlinux.org/title/Access_Control_Lists)
## 相關資源(自整理)
- [Linux 安全、日誌、用戶與群組權限、文件權限](https://hackmd.io/@AlienHackMd/H1IlqaJW2)
- [Linux用户管理之usermod、chage、userdel、id命令讲解](https://learnku.com/articles/48381)