https://learn.microsoft.com/zh-tw/azure/aks/azure-files-volume#create-a-kubernetes-secret

* 建立 Kubernetes 祕密
```
kubectl create secret generic azure-secret --from-literal=azurestorageaccountname=$AKS_PERS_STORAGE_ACCOUNT_NAME --from-literal=azurestorageaccountkey=$STORAGE_KEY
```
* $AKS_PERS_STORAGE_ACCOUNT_NAME
```
```

*使用命令檢查密鑰是否創建
```
kubectl get secret -n <namespaceName>

```