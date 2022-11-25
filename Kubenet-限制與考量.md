https://learn.microsoft.com/zh-tw/azure/aks/configure-kubenet#limitations--considerations-for-kubenet

# Kubenet 限制與考量

下列基本計算會比較網路模型中的差異：
```
kubenet - 一個簡單的 /24 IP 位址範圍，最多可支援叢集中的 251 個節點
 (每個 Azure 虛擬網路子網路會保留前三個用於管理作業的 IP 位址)
此節點計數最多可以支援 27,610 個 Pod (kubenet 每個節點預設最多 110 個 Pod)

Azure CNI - 相同的基本 /24 子網路範圍只能支援叢集中最多 8 個節點
此節點計數最多僅支援 240 個 Pod (Azure CNI 每個節點預設最多 30 個 Pod)
```