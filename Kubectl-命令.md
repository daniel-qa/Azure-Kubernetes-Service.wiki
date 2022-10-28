# Basic Commands
* 查詢 POD
```
kubectl describe pod busybox
```
* 刪除 deploymetn 相關資源
```
kubectl delete -f .\aspnetapp-deployment.yml  # 將部署與服務刪除.
```
## [更新資源](https://kubernetes.io/zh-cn/docs/reference/kubectl/cheatsheet/#updating-resources)

### kubectl rollout
```
kubectl set image deployment/frontend www=image:v2               # 滚动更新 "frontend" Deployment 的 "www" 容器镜像
``` 



https://kubernetes.io/docs/reference/kubectl/cheatsheet/

# Kubectl Config 指令集
## 檢查 Config 詳情
```
kubectl config view
```

## 切換 Cluster
```
kubectl config get-contexts                          # display list of contexts
kubectl config current-context                       # display the current-context
kubectl config use-context my-cluster-name           # set the default context to my-cluster-name

kubectl config set-cluster my-cluster-name           # set a cluster entry in the kubeconfig
```
* 說明
```
要存取某個 Kubernetes 的 cluster，必須先設定好 Kubernetes 的 context，
context 裡面會描述要如何存取到你的 Kubernetes 的 cluster。
```