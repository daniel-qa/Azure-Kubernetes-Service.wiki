## [cluster 升級](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/cluster-%E5%8D%87%E7%B4%9A)

## [服務維護/操作](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/%E6%9C%8D%E5%8B%99%E7%B6%AD%E8%AD%B7-%E6%93%8D%E4%BD%9C)

## 資源管理
* [Azure 資源群組](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/Azure-%E4%B8%AD%E7%9A%84%E8%B3%87%E6%BA%90%E5%AD%98%E5%8F%96%E7%AE%A1%E7%90%86)
* [Azure 角色](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/%E4%BD%BF%E7%94%A8-Azure-%E5%85%A5%E5%8F%A3%E7%B6%B2%E7%AB%99%E6%8C%87%E6%B4%BE-Azure-%E8%A7%92%E8%89%B2) 
* Azure 原則

* [查看資源情況](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/az-command#%E6%9F%A5%E7%9C%8B%E8%B3%87%E6%BA%90%E6%83%85%E6%B3%81)

## Azure 虛擬網路( VNet)
* [Azure 虛擬網路簡介](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/Azure-%E8%99%9B%E6%93%AC%E7%B6%B2%E8%B7%AF%E7%B0%A1%E4%BB%8B)

* [虛擬網路對等互連](https://learn.microsoft.com/zh-tw/azure/virtual-network/virtual-network-peering-overview)
* [建立、變更或刪除虛擬網路對等互連](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/%E5%BB%BA%E7%AB%8B%E3%80%81%E8%AE%8A%E6%9B%B4%E6%88%96%E5%88%AA%E9%99%A4%E8%99%9B%E6%93%AC%E7%B6%B2%E8%B7%AF%E5%B0%8D%E7%AD%89%E4%BA%92%E9%80%A3)
## AKS 網路
* [Kubenet 限制與考量](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/Kubenet-%E9%99%90%E5%88%B6%E8%88%87%E8%80%83%E9%87%8F) 

```
Kubenet 和 Azure CNI 都會為您的 AKS 叢集提供網路連線能力。 不過，各有其優缺點。
```

```
在 AKS 中，您可以部署使用下列兩種網路模型之一的叢集：
* Kubenet 網路
  在部署 AKS 叢集時通常會建立並設定網路資源。

* Azure Container Networking Interface (CNI) 網路
  AKS 叢集會連線至現有的虛擬網路資源和設定。
```
* 在 Azure Kubernetes Service (AKS) 中設定 Azure CNI 網路
  https://learn.microsoft.com/zh-tw/azure/aks/configure-azure-cni

### SSL 憑證 [#](https://learn.microsoft.com/zh-tw/mem/configmgr/mdm/deploy-use/create-pfx-certificate-profiles)
* [Configuration Manager中的憑證設定檔簡介](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/Configuration-Manager%E4%B8%AD%E7%9A%84%E6%86%91%E8%AD%89%E8%A8%AD%E5%AE%9A%E6%AA%94%E7%B0%A1%E4%BB%8B)

* [在 Azure 虛擬機上為 Apache 和 NGINX 添加 SSL/TLS 證書](https://azureossd.github.io/2022/04/16/SSL-TLS-certificates-for-Apache-and-NGINX-on-Azure-VMs/) [#](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/%E5%9C%A8-Azure-%E8%99%9B%E6%93%AC%E6%A9%9F%E4%B8%8A%E7%82%BA-Apache-%E5%92%8C-NGINX-%E6%B7%BB%E5%8A%A0-SSL-TLS-%E8%AD%89%E6%9B%B8)

* [直接從 PFX 檔案匯出 伺服器憑證檔 與 私密金鑰檔](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/%E5%BE%9E-PFX-%E6%AA%94%E6%A1%88%E5%8C%AF%E5%87%BA-%E4%BC%BA%E6%9C%8D%E5%99%A8%E6%86%91%E8%AD%89%E6%AA%94-%E8%88%87-%E7%A7%81%E5%AF%86%E9%87%91%E9%91%B0%E6%AA%94)


## AKS 節點集區(agentpool) [#](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/AKS-%E7%AF%80%E9%BB%9E%E9%9B%86%E5%8D%80(agentpool))
* Node 資源分配
> * [虛擬機器 Standard_DS2_v2 ](https://learn.microsoft.com/zh-tw/azure/virtual-machines/dv2-dsv2-series) 
```
以 Standard_DS2_v2 為例，有2個 vcpu，
有兩個 node ，則每個 node 分得一個 vcpu, 
而每個 pod的 cpu 大小，不能超過 每個 node 的大小
在此例中，每個pod 的最大 cpu 為 1 vcpu

節點集區 agentpool ，代表實際的vm機器，例如 Standard_DS2_v2，
調整節點集區 agentpool 可設定有多少機器可以使用(可設自動調整)
```
* [自動調整 Node](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/%E8%87%AA%E5%8B%95%E8%AA%BF%E6%95%B4-Node) [#](https://learn.microsoft.com/zh-tw/azure/aks/cluster-autoscaler)

## [Azure 負載測試](https://github.com/daniel-qa/Azure-Kubernetes-Service/wiki/Azure-%E8%B2%A0%E8%BC%89%E6%B8%AC%E8%A9%A6)
