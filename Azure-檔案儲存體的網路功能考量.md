https://learn.microsoft.com/zh-tw/azure/storage/files/storage-files-networking-overview

# Azure 檔案儲存體的網路功能考量

* **SMB 檔案共用**會透過連接埠 445 進行通訊，許多組織和網際網路服務提供者 (ISP) 均會封鎖此連接埠的輸出 (網際網路) 流量。 這種做法源自與已淘汰和非網際網路安全版的 SMB 通訊協定有關的舊版安全性指引。 雖然 SMB 3.x 是網際網路安全通訊協定，但組織或 ISP 原則可能無法變更。 因此，裝載 SMB 檔案共用通常需要進行額外的網路設定才能在 Azure 外部使用。

* **NFS 檔案共用**依賴網路層級驗證，因此只能透過受限制的網路存取。 
  **使用 NFS 檔案共用一律會需要某種層級的網路設定。**

***
* NFS 只適用，**進階檔案共用 (FileStorage)、LRS/ZRS**