# Linux 網路配置與網關調整筆記

我會幫您整理一份關於 Linux 網路配置與網關調整的筆記，特別是關於 cloud-init 和 netplan 的使用。這份筆記適合上傳到 GitHub。

## 1. Cloud-Init 網路配置基礎

### 什麼是 Cloud-Init

Cloud-Init 是一個在雲環境中用於初始化系統的工具，主要功能包括：
- 負責在系統首次啟動時進行配置
- 常用於雲服務器的初始設置
- 管理網路配置、SSH 密鑰、套件安裝等

### Netplan 配置文件

在支援 Netplan 的 Linux 系統中（如 Ubuntu 18.04+），Cloud-Init 會生成 `/etc/netplan/50-cloud-init.yaml` 配置文件。

## 2. 網路介面與路由配置

### 檢視當前 Cloud-Init 配置

```bash
sudo cat /etc/netplan/50-cloud-init.yaml
```

### 網路介面設置

典型的配置包含：
- eth0：內部網路介面設置
- eth1：外部網路介面設置

### 路由規則解析

在 Netplan 配置中，路由規則格式為 `to: [目標網段] via: [網關IP]`：

```yaml
routes:
  - to: "10.0.0.0/8" 
    via: "10.66.118.1"
```

這表示：
- 目的地是 10.0.0.0/8 網段的封包（所有以 10 開頭的 IP 位址）
- 要透過 10.66.118.1 這個網關轉發

常見路由規則示例：

| 目標網段 | 網關 | 說明 |
|---------|------|------|
| 10.0.0.0/8 | 10.66.118.1 | 所有 10.x.x.x 網段流量 |
| 161.10.0.0/16 | 10.66.118.1 | 特定私有網段流量 |
| 161.5.0.0/14 | 10.66.118.1 | 特定私有網段流量 |
| 0.0.0.0/0 | 10.66.118.1 | 預設路由（其他所有流量） |

## 3. 網關配置調整

### 手動添加預設網關

可以通過以下方式添加預設網關：

1. 直接修改 netplan 配置文件：
```yaml
routes:
  - to: "0.0.0.0/0"
    via: "10.66.118.1"
```

2. 使用 ip 命令（臨時生效）：
```bash
sudo ip route add default via 10.66.118.1
```

### 應用網路配置變更

修改 netplan 配置後，需執行以下命令使設定生效：
```bash
sudo netplan apply
```

### 常見問題與解決方案

**多重預設網關警告**

當系統中有多個網路介面（如 eth0 和 eth1）都配置了預設網關（0.0.0.0/0）時，可能會出現警告訊息。例如：

```
Warning: Multiple default routes found for the same interface. Only one will be used.
```

**解決方案**：
- 確保只有一個介面設置預設網關
- 或使用 metric 參數設置路由優先級

**缺少網路介面**

如果 `ip link show` 命令輸出中沒有顯示某個在配置中定義的網路介面（如 eth1），則所有流量會通過可用的介面（如 eth0）路由。

**檢查網路介面狀態**：
```bash
ip link show
```

## 4. 實用命令參考

```bash
# 查看當前網路配置
ip addr

# 查看路由表
ip route

# 查看網路介面狀態
ip link show

# 臨時添加路由
sudo ip route add [目標網段] via [網關IP]

# 刪除路由
sudo ip route del [目標網段]

# 重啟網路服務
sudo systemctl restart networking
```

## 5. 最佳實踐

1. **備份配置文件**：修改前先備份
   ```bash
   sudo cp /etc/netplan/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml.bak
   ```

2. **驗證配置**：應用前檢查配置是否有語法錯誤
   ```bash
   sudo netplan try
   ```

3. **監控網路連接**：配置變更後確認連接狀態
   ```bash
   ping -c 4 8.8.8.8
   ```

4. **記錄變更**：保持變更記錄，便於追蹤和故障排除