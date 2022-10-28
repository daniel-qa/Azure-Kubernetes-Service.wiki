## 查詢 POD
```
kubectl describe pod busybox
```

## 刪除 deploymetn 相關資源
```
kubectl delete -f .\aspnetapp-deployment.yml  # 將部署與服務刪除.

```
## [更新資源](https://kubernetes.io/zh-cn/docs/reference/kubectl/cheatsheet/#updating-resources)

### kubectl rollout
```

``` 



https://kubernetes.io/docs/reference/kubectl/cheatsheet/

# Kubectl Config 指令集
## 檢查 Config 詳情
```
kubectl config view
```

## 切換分支
```
kubectl config get-contexts                          # display list of contexts
kubectl config current-context                       # display the current-context
kubectl config use-context my-cluster-name           # set the default context to my-cluster-name

kubectl config set-cluster my-cluster-name           # set a cluster entry in the kubeconfig

```
