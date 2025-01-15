# Linux 硬體資訊查詢指令大全

此文件整理了在 Linux 系統下查詢硬體資訊的常用指令，包含 CPU、記憶體、磁碟、網路等各種硬體資訊的查詢方法。

## 目錄
- [系統整體資訊](#系統整體資訊)
- [CPU 資訊](#cpu-資訊)
- [記憶體資訊](#記憶體資訊)
- [磁碟資訊](#磁碟資訊)
- [網路資訊](#網路資訊)
- [PCI 設備資訊](#pci-設備資訊)
- [USB 設備資訊](#usb-設備資訊)
- [其他硬體資訊](#其他硬體資訊)

## 系統整體資訊

### uname 指令
```bash
# 顯示所有系統資訊
uname -a

# 顯示核心版本
uname -r

# 顯示硬體平台
uname -m
```

### dmidecode 指令
```bash
# 顯示所有硬體資訊
sudo dmidecode

# 顯示 BIOS 資訊
sudo dmidecode -t bios

# 顯示系統資訊
sudo dmidecode -t system
```

## CPU 資訊

### 處理器資訊
```bash
# 查看 CPU 資訊
cat /proc/cpuinfo

# 查看 CPU 核心數
nproc

# 查看 CPU 使用狀況
top
htop  # 需要安裝 htop 套件
```

### CPU 負載查看
```bash
# 查看系統負載
uptime

# 查看 CPU 使用率
mpstat 1
```

## 記憶體資訊

### 記憶體使用狀況
```bash
# 顯示記憶體使用情況
free -h

# 詳細記憶體資訊
cat /proc/meminfo

# 查看記憶體即時使用狀況
watch -n 1 free -m
```

### Swap 使用情況
```bash
# 查看 swap 使用情況
swapon --show

# 查看詳細 swap 統計
vmstat
```

## 磁碟資訊

### 磁碟和分割區
```bash
# 列出所有磁碟和分割區
sudo fdisk -l

# 以樹狀結構顯示區塊裝置
lsblk

# 查看已掛載的檔案系統使用情況
df -h

# 查看目錄大小
du -sh /path/to/directory

# 查看指定路徑存取位置/var/log
df -h /var/log

# 查看當前xvd分區
lsblk | grep xvd

```

### 磁碟詳細資訊
```bash
# 查看磁碟 UUID 和檔案系統類型
sudo blkid

# 查看磁碟分割表
sudo parted -l

# 查看磁碟 I/O 狀態
iostat -x 1
```

## 網路資訊

### 網路介面
```bash
# 顯示所有網路介面
ip addr show

# 顯示網路介面統計資訊
ip -s link

# 傳統方式顯示網路介面
ifconfig
```

### 網路連接
```bash
# 顯示路由表
ip route show

# 顯示網路連接狀態
netstat -tuln

# 顯示網路連接統計
netstat -s
```

## PCI 設備資訊

```bash
# 顯示所有 PCI 設備
lspci

# 顯示詳細 PCI 設備資訊
lspci -v

# 顯示特定 PCI 設備詳細資訊
lspci -s 00:02.0 -v
```

## USB 設備資訊

```bash
# 顯示 USB 設備
lsusb

# 顯示詳細 USB 設備資訊
lsusb -v

# 顯示 USB 設備樹狀結構
usb-devices
```

## 其他硬體資訊

### 硬體時鐘
```bash
# 顯示硬體時鐘時間
sudo hwclock --show
```

### 聲音設備
```bash
# 顯示聲音設備
aplay -l
```

### 顯示卡資訊
```bash
# 顯示顯示卡資訊
glxinfo | grep "OpenGL"
```

## 實用技巧

### 即時監控
```bash
# 系統資源監控
top
htop

# 磁碟 I/O 監控
iotop

# 網路流量監控
iftop
```

### 資訊輸出到檔案
```bash
# 將系統資訊輸出到檔案
sudo lshw > system_info.txt

# 將硬體資訊輸出到檔案
sudo dmidecode > hardware_info.txt
```

## 注意事項

1. 部分指令需要 root 權限（使用 sudo）
2. 某些指令可能需要額外安裝套件
3. 不同 Linux 發行版可能有細微差異
4. 建議定期備份硬體資訊以便追蹤變化

## 相關套件安裝

### Ubuntu/Debian
```bash
sudo apt-get update
sudo apt-get install htop iotop iftop lshw
```

### CentOS/RHEL
```bash
sudo yum install htop iotop iftop lshw
```

## 參考資料

- Linux Documentation Project
- Man pages
- [Linux Command Library](http://linux.die.net/)

## 授權

本文件採用 MIT 授權條款。歡迎自由使用、修改和分享。

## 貢獻

歡迎提交 Issue 或 Pull Request 來改善此文件。