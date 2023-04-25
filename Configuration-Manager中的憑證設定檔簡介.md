https://azureossd.github.io/2022/04/16/SSL-TLS-certificates-for-Apache-and-NGINX-on-Azure-VMs/

* 從 .pfx 提取密鑰 (.key) 和證書 (.pem) - *NIX 終端

運行以下命令以提取證書：

openssl pkcs12 -in yourDownloadedKeyVaultCert.pfx -nocerts -out yourExtractedPem.pem

```
openssl pkcs12 -in yourDownloadedKeyVaultCert.pfx -nocerts -out server.pem
```
系統將提示您輸入導入密碼和 PEM 密碼短語。
```
 Enter Import Password:
 Enter PEM pass phrase:
 Verifying - Enter PEM pass phrase:
```
最初從 Azure 下載證書時，導入密碼默認為空，如此處所示[。](https://docs.microsoft.com/en-us/azure/app-service/configure-ssl-certificate?tabs=apex%2Cportal#export-certificate)

**必須PEM pass phrase設置，不能留空。設置密碼短語並再次輸入以驗證它。**

openssl rsa -in <yourExtractedPem>.pem -out <yourNewKey>.key以獲取.key文件
```
openssl rsa -in <yourExtractedPem>.pem -out server.key
```
* Nginx 設置
```
ssl_certificate /etc/ssl/certs/<serverCert>.pem;
ssl_certificate_key /etc/ssl/private/<yourKey>.key;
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