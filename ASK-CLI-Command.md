
# 查詢相關
```
kubectl get nodes  

# Describe commands with verbose output
kubectl describe nodes my-node
kubectl describe pods my-pod

kubectl describe pods azure-vote-back

```

# 部署相關
kubectl apply -f azure-vote.yaml

# 刪除相關

$ az aks delete --resource-group myResourceGroup --name myAKSCluster --yes --no-wait
 