https://docs.microsoft.com/zh-tw/azure/aks/tutorial-kubernetes-scale?tabs=azure-cli#autoscale-pods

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

* 若要使用自動調整程式，必須為您 Pod 中所有容器和 Pod 定義 CPU 要求和限制

ex: 平均 CPU 使用率超過其所要求使用量的 50%，則自動調整程式會增加 Pod，最多可達 10 個執行個體。 然後，為此部署定義最少 3 個執行個體：
```
kubectl autoscale deployment azure-vote-front --cpu-percent=50 --min=3 --max=10

```

## 查看自動調整程式的狀態，請使用 kubectl get hpa 命令，如下所示：

```
kubectl get hpa
```
```
NAME               REFERENCE                     TARGETS    MINPODS   MAXPODS   REPLICAS   AGE
azure-vote-front   Deployment/azure-vote-front   0% / 50%   3         10        3          2m
```