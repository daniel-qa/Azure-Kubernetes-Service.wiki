# 在 Azure 虛擬機上為 Apache 和 NGINX 添加 SSL/TLS 證書
```
已預設匯出正確的 pfx 憑證檔
```
## 提取密鑰 (.key) 和證書 (.pem) - *NIX 終端


### 2. 運行以下命令以提取證書：
```
openssl pkcs12 -in <yourDownloadedKeyVaultCert>.pfx -nocerts -out <yourExtractedPem>.pem

openssl pkcs12 -in corekeyvaultjp.pfx -nocerts -out ExtractedPem.pem
```

* 系統將提示您輸入導入密碼和 PEM 密碼短語。

```
 Enter Import Password:
 Enter PEM pass phrase:
 Verifying - Enter PEM pass phrase:
```
[最初從 Azure下載](https://docs.microsoft.com/en-us/azure/app-service/configure-ssl-certificate?tabs=apex%2Cportal#export-certificate)證書時，導入密碼默認為空，如此處所示。

必須設置，PEM pass phrase不能留空。設置密碼短語並再次輸入以驗證它。


### 3.下一步運行openssl rsa -in <yourExtractedPem>.pem -out <yourNewKey>.key以獲取.key文件。系統將再次提示您pass phrase應該與步驟 2 中設置的相同。
```
openssl rsa -in <yourExtractedPem>.pem -out <yourNewKey>.key

openssl rsa -in ExtractedPem.pem -out server.key
```

### 4. 最後，獲取服務器證書 openssl pkcs12 -in <yourDownloadedKeyVaultCert>.pfx -clcerts -nokeys -out <serverCert>.pem。系統將Import Password再次提示您輸入一個，這是用於原始 Key Vault 證書的證書。如上所述，默認情況下這是空的，因此將提示留空並按回車鍵。

```
openssl pkcs12 -in <yourDownloadedKeyVaultCert>.pfx -clcerts -nokeys -out <serverCert>.pem

openssl pkcs12 -in corekeyvaultjp.pfx -clcerts -nokeys -out serverCert.pem

```

### 5. 您總共應該有 4 個文件，我們需要將其中 2 個文件帶到我們的虛擬機中。
```
<yourDownloadedKeyVaultCert>.pfx（原始 Key Vault 證書）
<yourExtractedPem>.pem（第一次加密.pem）
<yourNewKey>.key（我們解密.key自<yourExtractedPem>.pem）
<serverCert>.pem（我們從中提取的證書<yourDownloadedKeyVaultCert>.pfx）
```

### 6. 我們需要將<yourNewKey>.key和<serverCert>.pem帶到虛擬機。