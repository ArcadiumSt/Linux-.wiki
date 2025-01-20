# IP 連線測試腳本說明文件

此文件提供兩種不同方式（netcat 和 telnet）來測試多個 IP 位址和端口的連接狀態。

## 目錄
- [測試方法比較](#測試方法比較)
  - [使用 Netcat](#1-使用-netcat-nc)
  - [使用 Telnet](#2-使用-telnet)
- [使用說明](#使用說明)
- [功能特點](#功能特點)
- [注意事項](#注意事項)

## 測試方法比較

### 1. 使用 Netcat (nc)

優點：
- 輸出更簡潔明瞭
- 有內建的超時設定
- 測試速度較快
- 不會進入交互模式

```bash
#!/bin/bash
# 檔案名稱: check_conn_nc.sh
# 描述: 使用 netcat 測試多個 IP 和端口的連接狀態
# 需求: netcat (nc)

# 定義顏色輸出
GREEN='\033[0;32m'
RED='\033[0;31m'
NC='\033[0m' # No Color

# 檢查是否安裝了 nc
if ! command -v nc &> /dev/null; then
    echo "錯誤: 需要安裝 netcat"
    echo "Ubuntu/Debian: sudo apt-get install netcat"
    echo "CentOS/RHEL: sudo yum install nc"
    exit 1
fi

# 定義要測試的 IP 和端口列表
CONNECTION_LIST=(
    "12.118.33.134 80"
    "12.118.33.177 80"
    "12.118.33.134 443"
    "12.118.33.177 443"
    "12.118.33.19 80"
    "12.118.33.2 80"
    "12.118.33.19 443"
    "12.118.33.2 443"
    "12.118.33.151 80"
    "12.118.33.138 80"
    "12.118.33.179 80"
)

# 測試每個連接
for conn in "${CONNECTION_LIST[@]}"; do
    IP=$(echo $conn | cut -d' ' -f1)
    PORT=$(echo $conn | cut -d' ' -f2)
    echo -n "測試 $IP:$PORT - "
    if nc -zv -w 3 $IP $PORT 2>&1 | grep -q "succeeded"; then
        echo -e "${GREEN}連接成功${NC}"
    else
        echo -e "${RED}連接失敗${NC}"
    fi
done
```

### 2. 使用 Telnet

優點：
- 最常見的連接測試工具
- 指令簡單好記
- 大多數 Linux 系統都預裝
- 可以直接進行交互式連接測試

```bash
#!/bin/bash
# 檔案名稱: check_conn_telnet.sh
# 描述: 使用 telnet 測試多個 IP 和端口的連接狀態
# 需求: telnet

# 定義顏色輸出
GREEN='\033[0;32m'
RED='\033[0;31m'
NC='\033[0m' # No Color

# 檢查是否安裝了 telnet
if ! command -v telnet &> /dev/null; then
    echo "錯誤: 需要安裝 telnet"
    echo "Ubuntu/Debian: sudo apt-get install telnet"
    echo "CentOS/RHEL: sudo yum install telnet"
    exit 1
fi

# 定義要測試的 IP 和端口列表
CONNECTION_LIST=(
    "13.120.5.134 80"
    "13.120.5.177 80"
    "13.120.5.134 443"
    "13.120.5.177 443"
    "13.120.5.19 80"
    "13.120.5.2 80"
    "13.120.5.19 443"
    "13.120.5.2 443"
    "13.120.5.151 80"
    "13.120.5.138 80"
    "13.120.5.179 80"
)

# 測試每個連接
for conn in "${CONNECTION_LIST[@]}"; do
    IP=$(echo $conn | cut -d' ' -f1)
    PORT=$(echo $conn | cut -d' ' -f2)
    echo -n "測試 $IP:$PORT - "
    if timeout 3 telnet $IP $PORT >/dev/null 2>&1; then
        echo -e "${GREEN}連接成功${NC}"
    else
        echo -e "${RED}連接失敗${NC}"
    fi
done
```

## 使用說明

### 依賴套件安裝

1. Netcat 安裝：
   ```bash
   # Ubuntu/Debian
   sudo apt-get install netcat
   # CentOS/RHEL
   sudo yum install nc
   ```

2. Telnet 安裝：
   ```bash
   # Ubuntu/Debian
   sudo apt-get install telnet
   # CentOS/RHEL
   sudo yum install telnet
   ```

### 執行步驟

1. 將腳本內容複製到檔案中（例如：`check_conn_nc.sh` 或 `check_conn_telnet.sh`）

2. 給予執行權限：
   ```bash
   chmod +x check_conn_nc.sh
   # 或
   chmod +x check_conn_telnet.sh
   ```

3. 執行腳本：
   ```bash
   ./check_conn_nc.sh
   # 或
   ./check_conn_telnet.sh
   ```

## 功能特點

- 批量測試多個 IP 和端口
- 顏色化輸出結果
- 3 秒超時控制
- 依賴套件檢查
- 清晰的成功/失敗狀態顯示

## 注意事項

1. 確保有適當的網路權限來進行連接測試
2. 某些環境可能需要 root 權限來安裝依賴套件
3. 防火牆設置可能會影響測試結果
4. 建議在測試前先確認目標 IP 和端口的可用性
