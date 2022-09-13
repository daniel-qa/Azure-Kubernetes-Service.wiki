https://docs.microsoft.com/zh-tw/cli/azure/group?view=azure-cli-latest
https://docs.microsoft.com/zh-tw/cli/azure/acr?view=azure-cli-latest#az-acr-login

* 登入
```
az login
az acr login -n myclusterregistry

```

* 列出資源群組
```
az group list
```
* 查詢 pod  ( 命名空間 -n, 不填，預設為 default)
```
kubectl describe pod  mysql2-cc8744d5-2p2pl -n default-1660536780924
```
* 查詢所有命名空間 pod
> --all-namespaces  等於 -A
```
kubectl get pod -A 
```

