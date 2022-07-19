# 取得登入狀態
```
az account list-locations
```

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




# AKS 叢集維護

## 取得 node resource group
az aks show --resource-group CoreServiceRG-Test --name MyCluster --query nodeResourceGroup -o tsv 

==>取得 MC_CoreServiceRG-Test_MyCluster_japaneast

## 列出 VM 主機
az vm list --resource-group MC_CoreServiceRG-Test_MyCluster_japaneast -o table

az vm list --resource-group CoreServiceRG-Test -o table

## 列出 node IP address
使用命令 az vm list-ip-addresses --resource-group CoreServiceRG-Test 列出 node IP address
 