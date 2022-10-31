https://learn.microsoft.com/zh-tw/training/modules/introduction-to-azure-virtual-networks/
# Azure 虛擬網路簡介

Azure 虛擬網路 (VNet) 是私人網路在 Azure 中的基本建置組塊。
它是專屬於您訂用帳戶的 Azure 雲端邏輯隔離。 

## Azure 虛擬網路的功能

Azure VNet 可讓 Azure 中的資源安全地互相通訊，以及與網際網路和內部部署網路通訊。

* 與網際網路通訊。 
 依預設，VNet 中的所有資源都能夠進行對網際網路的輸出通訊。 您可以藉由指派公用 IP 位址或公用負載平衡器，對該項資源進行輸入通訊。 您也可以使用公用 IP 或公用負載平衡器來管 理您的輸出連線。

* Azure 資源之間的通訊。 
Azure 資源可透過下列三種主要機制進行通訊：VNet、VNet 服務端點和 VNet 對等互連。 虛擬網路不僅可以與 VM 連線，也可以與 App Service Environment、**Azure Kubernetes Service** 和 Azure 虛擬機器擴展集等其他 Azure 資源連線。 您可以使用服務端點來連線至其他 Azure 資源類型，例如 Azure SQL 資料庫和儲存體帳戶。 當您建立 VNet 時，您的服務和 VNet 中的 VM 可以直接且安全地在雲端中彼此通訊。

* 篩選網路流量。 
  您可以使用網路安全性群組和網路虛擬設備 (例如防火牆、閘道、Proxy，以及網路位址轉譯 (NAT) 服務) 的任何組合，來篩選子網路之間的網路流量。

* 路由傳送網路流量。 
  Azure 依預設會路由子網路、連線的虛擬網路、內部部署網路和網際網路之間的流量。 您可以實作路由表或邊界閘道協定 (BGP) 路由，以覆寫 Azure 所建立的預設路由。