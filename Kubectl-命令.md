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
當你今天有兩個 Kubernetes 的 cluster 的時候，分別是正式版的 cluster 跟測試用的 cluster，很頻繁在這兩個 cluster 作切換，
這時候只需要分別對兩個不同的 context 就可以了，然後利用 kubectl 提供的指令，就能在不同的 cluster 作切換。
```
* Context
```
在 Kubernetes 裡面，切換不同的 cluster 是以 context 為單位，一個 context 裡面必需要三個元件，
分別是 User、Server、Certification。這三個東西說起來也很直觀，
有個使用者 (User) 必須要有憑證 (Certification) 才能連到某個 Cluster (Server)。
```