https://learn.microsoft.com/zh-tw/azure/aks/cluster-autoscaler


# 自動調整 Node
> 若要變更節點計數，請使用 [az aks update](https://learn.microsoft.com/zh-tw/cli/azure/aks#az-aks-update) 命令
```
az aks update \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --update-cluster-autoscaler \
  --min-count 1 \
  --max-count 5
```

![](https://learn.microsoft.com/zh-tw/azure/aks/media/autoscaler/cluster-autoscaler.png)


```
一般會由  hpa 先進行 pod 的擴容，
pod pending ，等待 node 分配資源

此時，node 會進行增加，再分配資源給 pod

```

# 手動調整 Node
```
az aks scale --resource-group myResourceGroup --name myAKSCluster --node-count 3
```