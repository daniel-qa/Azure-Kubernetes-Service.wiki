https://docs.microsoft.com/zh-tw/azure/storage/files/storage-how-to-create-file-share?tabs=azure-portal

https://docs.microsoft.com/zh-tw/azure/storage/files/storage-files-scale-targets

## 檔案共用類型

|  檔案共用類型   | 
|  ----  | 
| 標準檔案共用 (GPv2)、LRS/ZRS|
| 標準檔案共用 (GPv2)、GRS/GZRS |
| 進階檔案共用 (FileStorage)、LRS/ZRS |


## Azure 檔案服務延展性和效能目標


Azure 檔案擴展目標
Azure 檔案共用已部署到儲存體帳戶，這是代表共用儲存體集區的最上層物件。 此儲存體集區可以用來部署多個檔案共用。 因此，有三個要考慮的類別：儲存體帳戶、Azure 檔案共用和個別檔案。

### 儲存體帳戶擴展目標

Azure 檔案儲存體的儲存體帳戶有兩種主要類型：

* **一般用途第 2 版 (GPv2) 儲存體帳戶：**

GPv2 儲存體帳戶可讓您在**標準/硬碟型 (HDD 型)** 的硬體上部署 Azure 檔案共用。 
除了儲存 Azure 檔案共用，GPv2 儲存體帳戶還可以儲存其他儲存體資源，例如 Blob 容器、佇列或資料表。 
檔案共用可以部署到最佳化的交易 (預設)、經常性存取或非經常性存取層。

* **FileStorage 儲存體帳戶：**

FileStorage 儲存體帳戶可讓您在**進階/固態磁碟型 (SSD 型)** 硬體上部署 Azure 檔案共用。 
FileStorage 帳戶只能用來儲存 Azure 檔案共用；
不能在 FileStorage 帳戶中部署其他儲存體資源 (Blob 容器、佇列、資料表等等)。


| 屬性	| GPv2 儲存體帳戶 (標準)	| FileStorage 儲存體帳戶 (高階) |
| ---- | ---- | ---- |
| 並行要求速率上限 | 20,000 IOPS |  100,000 IOPS |


https://docs.microsoft.com/zh-tw/azure/storage/files/storage-troubleshoot-linux-file-connection-problems

## 針對 Linux (SMB) 中的 Azure 檔案儲存體問題進行疑難排解

###掛接在 Linux VM 上的 Azure 檔案共用效能變慢
原因 1：快取

效能變慢可能的一個原因是已停用快取。 如果您要重複存取檔案，快取會相當有用，否則可能會產生額外負荷。 在停用之前，請檢查您是否使用快取。

原因 1 的解決方案
若要查看是否停用快取，請尋找 cache= 項目。

Cache=none 表示已停用快取。 使用預設的 mount 命令或明確地為 mount 命令加上 **cache=strict** 選項來重新掛接共用，以確保啟用預設快取或 "strict" 快取模式。
