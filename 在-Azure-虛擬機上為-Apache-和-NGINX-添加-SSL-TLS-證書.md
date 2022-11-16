# 在 Azure 虛擬機上為 Apache 和 NGINX 添加 SSL/TLS 證書
```
已預設匯出正確的 pfx 憑證檔
```
## 提取密鑰 (.key) 和證書 (.pem) - *NIX 終端


運行以下命令以提取證書：
```
openssl pkcs12 -in <yourDownloadedKeyVaultCert>.pfx -nocerts -out <yourExtractedPem>.pem
```
```
openssl pkcs12 -in corekeyvaultjp-teammodelos8a1ca917-a005-4987-808c-d8c88590e726-20221116.pfx.pfx -nocerts -out server.pem
```