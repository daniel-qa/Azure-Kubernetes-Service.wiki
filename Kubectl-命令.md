## 查詢 POD
```
kubectl describe pod busybox
```

## 刪除 deploymetn 相關資源
```
kubectl delete -f .\aspnetapp-deployment.yml  # 將部署與服務刪除.

```
https://kubernetes.io/docs/reference/kubectl/cheatsheet/

## 檢查 Config 詳情
```
kubectl config view
```

## 切換分支
```
kubectl config use-context  #命令快速在叢集之間進行切換
```
