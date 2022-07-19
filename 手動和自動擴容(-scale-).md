# 手動調整 Pod

(https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#get) 命令，如下所示：

kubectl get pods


若要手動變更 azure-vote-front 部署中的 Pod 數目，
請使用 [kubectl scale](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#scale) 命令。 

下列範例會將前端 Pod 的數目增加為 5：

```
kubectl scale --replicas=5 deployment/azure-vote-front

```

# 自動調整 Pod

```
kubectl autoscale deployment azure-vote-front --cpu-percent=50 --min=3 --max=10

```