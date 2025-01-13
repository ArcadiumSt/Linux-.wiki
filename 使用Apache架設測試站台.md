# Apache2 多站點配置指南

這份指南說明如何在 Debian/Ubuntu 系統上配置多個 Apache 虛擬主機（Virtual Hosts）。

## 目錄
- [安裝](#安裝)
- [創建網站目錄](#創建網站目錄)
- [虛擬主機配置](#虛擬主機配置)
- [端口配置](#端口配置)
- [啟用站點](#啟用站點)

## 安裝

在 Debian/Ubuntu 系統上安裝 Apache2：

```bash
sudo apt install apache2
```

## 創建網站目錄

### 1. 創建目錄結構

```bash
# 創建網站目錄
sudo mkdir -p /var/www/site1
sudo mkdir -p /var/www/site2

# 創建測試頁面
echo "<h1>This is Site 1</h1>" | sudo tee /var/www/site1/index.html
echo "<h1>This is Site 2</h1>" | sudo tee /var/www/site2/index.html
```

### 2. 設置權限

```bash
# 設置目錄擁有者和權限
sudo chown -R www-data:www-data /var/www/site1
sudo chown -R www-data:www-data /var/www/site2
sudo chmod -R 755 /var/www/site1
sudo chmod -R 755 /var/www/site2
```

## 虛擬主機配置

### Site 1 配置

創建並編輯 `/etc/apache2/sites-available/site1.conf`：

```apache
<VirtualHost *:8081>
    DocumentRoot /var/www/site1
    <Directory /var/www/site1>
        Require all granted
        Options Indexes FollowSymLinks
        AllowOverride None
    </Directory>
</VirtualHost>
```

### Site 2 配置

創建並編輯 `/etc/apache2/sites-available/site2.conf`：

```apache
<VirtualHost *:8082>
    DocumentRoot /var/www/site2
    <Directory /var/www/site2>
        Require all granted
        Options Indexes FollowSymLinks
        AllowOverride None
    </Directory>
</VirtualHost>
```

## 端口配置

編輯 `/etc/apache2/ports.conf`：

```apache
Listen 8081
Listen 8082
```

## 啟用站點

```bash
# 啟用站點配置
sudo a2ensite site1.conf
sudo a2ensite site2.conf

# 重新載入並重啟 Apache
sudo systemctl reload apache2
sudo systemctl restart apache2
```

## 注意事項

1. 確保選擇的端口（8081 和 8082）未被其他服務使用
2. 如果有防火牆，需要開放相應端口
3. 配置文件的權限和所有權要正確設置

## 驗證配置

配置完成後，可以通過以下方式訪問網站：
- Site 1: `http://localhost:8081`
- Site 2: `http://localhost:8082`

## 故障排除

如果遇到問題，可以檢查 Apache 錯誤日誌：
```bash
sudo tail -f /var/log/apache2/error.log
```
