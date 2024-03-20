https://azureossd.github.io/2022/04/16/SSL-TLS-certificates-for-Apache-and-NGINX-on-Azure-VMs/

* 從 .pfx 提取密鑰 (.key) 和證書 (.pem) - *NIX 終端

運行以下命令以提取證書：

openssl pkcs12 -in yourDownloadedKeyVaultCert.pfx -nocerts -out yourExtractedPem.pem

```
openssl pkcs12 -in yourDownloadedKeyVaultCert.pfx -nocerts -out ExtractedPem.pem
```
系統將提示您輸入導入密碼和 PEM 密碼短語。
```
 Enter Import Password:
 Enter PEM pass phrase:
 Verifying - Enter PEM pass phrase:
```
最初從 Azure 下載證書時，導入密碼默認為空，如此處所示[。](https://docs.microsoft.com/en-us/azure/app-service/configure-ssl-certificate?tabs=apex%2Cportal#export-certificate)

**必須PEM pass phrase設置，不能留空。設置密碼短語並再次輸入以驗證它。**


下一步運行 **openssl rsa -in yourExtractedPem.pem -out yourNewKey.key** 以獲取.key文件。系統將再次提示您pass phrase應該與步驟 2 中設置的相同。

```
openssl rsa -in yourExtractedPem.pem -out yourNewKey.key
```

最後，獲取服務器證書
```
openssl pkcs12 -in yourDownloadedKeyVaultCert.pfx -clcerts -nokeys -out serverCert.pem
```
系統將再次提示您輸入一個Import Password，這是用於原始 Key Vault 
證書的證書。如上所述，默認情況下這是空的，因此將提示留空並按回車鍵。


您總共應該有 4 個文件，我們需要將其中 2 個文件帶到我們的虛擬機中。
```
<yourDownloadedKeyVaultCert>.pfx（原始 Key Vault 證書）

<yourExtractedPem>.pem（第一次加密.pem）

<yourNewKey>.key（我們解密.key自<yourExtractedPem>.pem）

<serverCert>.pem（我們從中提取的證書<yourDownloadedKeyVaultCert>.pfx）
```
我們需要將<yourNewKey>.key和<serverCert>.pem帶到虛擬機。

* Nginx 設置

```
ssl_certificate /etc/ssl/serverCert.pem;
ssl_certificate_key /etc/ssl/server.key;
```


***

https://learn.microsoft.com/zh-tw/mem/configmgr/protect/deploy-use/introduction-to-certificate-profiles

# Configuration Manager中的憑證設定檔簡介 

> 憑證設定檔有三種類型：

* 信任的 CA 憑證：部署受信任的根 CA 或中繼 CA 憑證。 當裝置必須驗證服務器時，這些憑證會形成信任鏈結。

* 簡單的憑證註冊通訊協定 (SCEP)：使用 SCEP 通訊協定要求裝置或使用者的憑證。 在執行 R2 或更新版本的伺服器上，此類型需要網路裝置註冊服務 (NDES Windows Server 2012) 角色。

若要建立 簡單憑證註冊通訊協定 (SCEP) 憑證設定檔，請先建立 信任的 CA 憑證 設定檔。

* 個人資訊交換 (.pfx)：要求裝置或使用者的 .pfx (也稱為 PKCS #12) 憑證。 建立 PFX 憑證設定檔的方法有兩種：

>　從現有[憑證匯入認證](https://learn.microsoft.com/zh-tw/mem/configmgr/mdm/deploy-use/import-pfx-certificate-profiles)
＞　[定義用來處理要求的憑證發行](https://learn.microsoft.com/zh-tw/mem/configmgr/mdm/deploy-use/create-pfx-certificate-profiles) 機構單位