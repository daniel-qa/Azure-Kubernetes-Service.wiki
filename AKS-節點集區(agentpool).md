# [AKS 節點集區(agentpool)](https://learn.microsoft.com/zh-tw/azure/aks/use-multiple-node-pools)
在 Azure Kubernetes Service (AKS) 中，具有相同設定的節點會共同組成節點集區。 這些節點集區包含用來執行應用程式的基礎 VM。 初始的節點數目及其大小 (SKU) 是在您建立 AKS 叢集時定義的，其建立一個[系統節點集區](https://learn.microsoft.com/zh-tw/azure/aks/use-system-pools)。 若要支援具有不同計算或儲存體需求的應用程式，您可以建立額外的「使用者節點集區」。


在建立和管理支援多個節點集區的 AKS 叢集時，需遵守下列限制：

請參閱 [Azure Kubernetes Service (AKS) 中的配額、虛擬機器大小限制及區域可用性](https://learn.microsoft.com/zh-tw/azure/aks/quotas-skus-regions)。

* vcpu 資源

 [Standard_DS2_v2](https://learn.microsoft.com/zh-tw/azure/virtual-machines/dv2-dsv2-series#dsv2-series)
