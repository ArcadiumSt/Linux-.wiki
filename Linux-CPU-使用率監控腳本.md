# Linux CPU 使用率監控腳本

這個專案提供了一個 Bash 腳本，用於監控 Linux 系統的 CPU 和記憶體使用情況，並生成詳細的統計報告。

## 功能特點

- 自動收集 CPU 使用率統計（user、system、iowait）
- 記錄記憶體使用情況
- 監控磁碟空間使用率
- 自動清理超過 10 天的舊記錄
- 支援 crontab 排程執行

## 安裝步驟

### 1. 安裝必要套件

首先需要安裝 sysstat 套件：

```bash
sudo apt update
sudo apt install sysstat
```

### 2. 檢查 sysstat 狀態

⚠️ 重要提醒：如果系統上運行著 HAProxy 或其他關鍵服務，請先檢查 sysstat 是否已經在正常工作，避免不必要的配置修改。

檢查 sar 數據收集狀態：
```bash
# 檢查是否有 sar 數據文件
ls /var/log/sysstat/sa*

# 測試 sar 命令是否能正常工作
sar -u
```

如果以上命令能正常運作並顯示數據，則無需修改 sysstat 的任何設置。

### 3. 調整監控頻率（按需配置）

1. 編輯 sysstat 的 cron 配置文件：
```bash
sudo nano /etc/cron.d/sysstat
```

2. 修改為每30秒收集數據（原始配置可能是每 10 分鐘）：
```bash
# 每分鐘執行兩次收集（間隔 30 秒）
* * * * * root /usr/lib/sysstat/sa1 1 1
* * * * * root ( sleep 30 ; /usr/lib/sysstat/sa1 1 1 )
```

3. 重啟 cron 服務使設置生效：
```bash
sudo systemctl restart cron
```

4. 檢查數據收集情況：
```bash
# 查看特定日期的記錄（例如：7號的記錄）
sar -f /var/log/sysstat/sa07
```

### 4. sysstat 服務配置（僅在必要時執行）

⚠️ 注意：如果 sar 命令已經能正常工作，請跳過此步驟。

如果確實需要配置，編輯 sysstat 配置文件（根據系統版本選擇其中之一）：

```bash
sudo nano /etc/default/sysstat
# 或
sudo nano /etc/sysstat/sysstat
```

### 5. 設定日誌保留時間

如果需要修改日誌保留天數，編輯：
```bash
sudo nano /etc/sysconfig/sysstat
```
找到 `HISTORY=7` 並根據需求修改天數。

### 6. 確認服務狀態

```bash
sudo systemctl status sysstat
```

## 腳本安裝

### 1. 建立腳本文件

將腳本保存到 `/usr/local/bin/cpu_stats.sh`：

```bash
sudo nano /usr/local/bin/cpu_stats.sh
```

### 2. 腳本內容

```bash
#!/bin/bash

# 設置 sar 日誌文件路徑
SAR_LOG="/var/log/sysstat/sa$(date +%d)"  # 根據日期獲取對應的日誌文件
LOG_FILE="/var/log/cpu_stats.log"        # CPU 和記憶體統計日誌文件

# 自動刪除 10 天前的記錄
if [ -f "$LOG_FILE" ]; then
  tmpfile=$(mktemp)  # 創建臨時文件
  awk -v date="$(date --date='10 days ago' '+%Y-%m-%d')" '
  BEGIN { delete_old = 0 }
  {
      if ($0 ~ /^\[.*\]$/) {  # 如果是日期行，檢查是否超過 10 天
          log_date = substr($0, 2, 10)  # 提取日期
          if (log_date < date) {
              delete_old = 1
          } else {
              delete_old = 0
          }
      }
      if (!delete_old) print $0
  }' "$LOG_FILE" > "$tmpfile"
  mv "$tmpfile" "$LOG_FILE"
fi

# 檢查 sar 日誌文件是否存在
if [ ! -f "$SAR_LOG" ]; then
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] Error: SAR log file not found" >> "$LOG_FILE"
  exit 1
fi

# 使用 sar 獲取 CPU 使用率統計
CPU_STATS=$(sar -u | tail -n 1)
MEM_STATS=$(free | grep Mem | awk '{print "Memory Usage: " $3/$2 * 100.0 "%"}')
DISK_SPACE=$(df -h /usr/data | awk 'NR==2 {print "剩餘存取空間容量:", $4, "使用率:", $5}')

# 寫入日誌
echo "[$(date '+%Y-%m-%d %H:%M:%S')]" >> "$LOG_FILE"
echo "$CPU_STATS" >> "$LOG_FILE"
echo "$MEM_STATS" >> "$LOG_FILE"
echo "$DISK_SPACE" >> "$LOG_FILE"
echo "----------------------------------------" >> "$LOG_FILE"
```

## 注意事項

1. 在修改任何系統配置前，請先備份現有配置
2. 如果系統已經能正常收集 sar 數據，請勿修改 sysstat 的設置
3. 在生產環境中，建議先在測試環境驗證腳本
4. 如果系統運行著 HAProxy 或其他關鍵服務，更要謹慎處理 sysstat 的配置
5. 調整監控頻率時要考慮系統負載，頻率過高可能會影響系統性能

## 故障排除

如果遇到問題，可以檢查：

1. sysstat 服務狀態：
```bash
systemctl status sysstat
```

2. sar 數據收集是否正常：
```bash
ls /var/log/sysstat/sa*
sar -u
```

3. 檢查 cron 作業是否正常運行：
```bash
grep sysstat /var/log/syslog
```

4. 日誌檔案權限：
```bash
ls -l /var/log/cpu_stats.log
```