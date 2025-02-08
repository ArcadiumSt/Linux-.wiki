# Ubuntu 自動更新停用指南

## 問題背景
系統自動更新可能導致意外重啟，影響服務穩定性。本指南提供如何停用自動更新並進行相關檢查的步驟。

## 檢查系統狀態

### 1. 查看網路相關日誌
檢查網路介面和連線狀態的變化：
```bash
journalctl --since "2025-02-08 00:00:00" | grep -i "eth[01]\|link down\|network"
```

### 2. 檢查系統更新歷史
查看 APT 套件管理器的更新記錄：
```bash
cat /var/log/apt/history.log
```

## 停用自動更新

### 1. 停用並關閉服務
執行以下命令以停用自動更新：
```bash
sudo systemctl disable unattended-upgrades
sudo systemctl stop unattended-upgrades
```

### 2. 驗證服務狀態
檢查服務是否已正確停用：
```bash
# 檢查服務狀態
sudo systemctl status unattended-upgrades

# 確認服務已禁用
systemctl is-enabled unattended-upgrades
```

正確停用後，`systemctl status` 應顯示 `inactive (dead)` 且 `is-enabled` 應返回 `disabled`。

## 注意事項
1. 停用自動更新後，需要手動執行系統更新
2. 建議定期檢查安全更新
3. 重要更新建議在維護時間進行
4. 更新前務必進行資料備份

## 手動更新指令參考
```bash
# 更新套件清單
sudo apt update

# 檢視可更新的套件
apt list --upgradable

# 執行更新
sudo apt upgrade
```

## 相關檔案位置
- 更新歷史記錄：`/var/log/apt/history.log`
- 系統日誌：`/var/log/syslog`
- 自動更新配置：`/etc/apt/apt.conf.d/20auto-upgrades`

## 故障排除
如果需要重新啟用自動更新：
```bash
sudo systemctl enable unattended-upgrades
sudo systemctl start unattended-upgrades
```
