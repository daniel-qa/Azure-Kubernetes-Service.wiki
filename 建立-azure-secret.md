https://learn.microsoft.com/zh-tw/azure/aks/azure-files-volume#create-a-kubernetes-secret

* 建立 Kubernetes 祕密

1. Get storage account key
```
# Get storage account key
STORAGE_KEY=$(az storage account keys list --resource-group $AKS_PERS_RESOURCE_GROUP --account-name $AKS_PERS_STORAGE_ACCOUNT_NAME --query "[0].value" -o tsv)
```
```
# Get storage account key
STORAGE_KEY=$(az storage account keys list --resource-group IESResourceGroup --account-name iesnas --query "[0].value" -o tsv)
```
Storage account key: kOHqeHSRFnggtIAYqwro4N+jgoSybtFgy0b/43eWu+aIs0KZgDCsPNCAjNCj2jzUo6T6SCmYv4OQaG9ThA1wpQ==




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