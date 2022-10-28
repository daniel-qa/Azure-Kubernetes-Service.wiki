https://docs.microsoft.com/zh-tw/cli/azure/group?view=azure-cli-latest
https://docs.microsoft.com/zh-tw/cli/azure/acr?view=azure-cli-latest#az-acr-login
* 登入
```
az login
az acr login -n myclusterregistry

az acr login -n sokclusterregistry
```
* 新增 Cluster
```
az aks get-credentials --resource-group IESResourceGroup --name SokCluster
```
## 查詢 Registry
* [az acr](https://learn.microsoft.com/en-us/cli/azure/acr?view=azure-cli-latest)
```
az acr list -o table

```


# Cluster 管理
> 查詢Cluster
```
kubectl config get-contexts  
```
> 切換分支
```
第二欄 NAME 就是 context 的名稱，透過 use-context 指令就能夠在不同的設定檔作切換：


kubectl config use-context <context-name>
像是這樣：

$ kubectl config use-context minikube
Switched to context "minikube".

$ kubectl config get-contexts
```


* 列出資源群組
```
az group list
```
* 查詢 pod  ( 命名空間 -n, 不填，預設為 default)
```
kubectl get pod -n=test
kubectl describe pod  mysql2-cc8744d5-2p2pl -n default-1660536780924
```
* 查詢所有命名空間 pod
> --all-namespaces  等於 -A
```
kubectl get pod -A 
```

* 查看資源情況
```
1、 查询node 资源情况 

    Kubectl top node

2、 查询Pod资源情况

    kubectl top pod -n <命名空间名称>
```


## kubectl 額外補充
* 簡寫
覺得每次下指令都要打 kubectl 很花時間的話，可以透過 alias 來節省時間，例如設定
```
alias kbs=kubectl 
```

kubectl 中的各項資源的名稱其實也都有內建的簡寫，可以透過指令
```
kubectl api-resources
```
去看到各個資源的簡寫，例如 deployments 可以簡寫成 deploy、services 簡寫成 svc 等。


