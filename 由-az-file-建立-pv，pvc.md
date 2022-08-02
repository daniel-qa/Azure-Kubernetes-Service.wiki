https://docs.microsoft.com/zh-tw/azure/aks/azure-files-volume


使用 Azure 檔案服務作為 Kubernetes 磁碟區之前，
必須建立 Azure 儲存體帳戶與檔案共用。 

必需: 資源群組、儲存體帳戶，以檔案共用 ( myshare )

 * 資源群組 :  CoreServiceRG-Test

 * 儲存體帳戶 :  corestorageservicetest

 * 檔案共用 (File shares) :  myshare

 * 取得 storage account key
   (STORAGE_KEY)
```
  az storage account keys list --resource-group CoreServiceRG-Test --account-name corestorageservicetest --query "[0].value" -o tsv
```
```
zQSbJ/7CTamf1sbFFPeSIcZNMvlwuIgla+3HzWguuDMP97PIN3o6DYM9FzR5v+w8xcMJBhEw+TWlIepOMUYWOw==
```

## 建立 Kubernetes 祕密
Kubernetes 必須要有認證才能存取前面步驟中建立的檔案共用。 
這些認證會儲存在 [Kubernetes 祕密]，並在建立 Kubernetes Pod 時參考。
```
kubectl create secret generic azure-secret --from-literal=azurestorageaccountname=corestorageservicetest --from-literal=azurestorageaccountkey=zQSbJ/7CTamf1sbFFPeSIcZNMvlwuIgla+3HzWguuDMP97PIN3o6DYM9FzR5v+w8xcMJBhEw+TWlIepOMUYWOw==
```

## 將檔案共用掛接為內嵌磁片區 ( inline volume )

若要將Azure 檔案儲存體共用掛接至 Pod，請在容器規格中設定磁片區。

