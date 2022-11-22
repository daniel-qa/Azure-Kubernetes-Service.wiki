# Azure 負載測試

* 什麼是 Azure 負載測試預覽？ [#](https://learn.microsoft.com/zh-tw/azure/load-testing/overview-what-is-azure-load-testing)

> * 讓您產生大規模負載
> * [使用 URL 快速為您的 Web 應用程式建立負載測試](https://learn.microsoft.com/zh-tw/azure/load-testing/quickstart-create-and-run-load-test)，而不需事先瞭解測試控管。
> * 識別效能瓶頸

> * 可以 [下載測試結果](https://learn.microsoft.com/zh-tw/azure/load-testing/how-to-export-test-results)



![](https://learn.microsoft.com/zh-tw/azure/load-testing/media/overview-what-is-azure-load-testing/azure-load-testing-architecture.svg)

## 快速入門：使用 Azure 負載測試預覽建立和執行負載測試 [#](https://learn.microsoft.com/zh-tw/azure/load-testing/quickstart-create-and-run-load-test)

## 計價說明
```

虛擬使用者時數 (VUH) 額外使用量是怎麼計算

回答:

VUH, 計算的顆粒為分鐘

50 虛擬使用者時數 (VUH)

等同於 1000 人，使用3分鐘

1000 X 3 = = 3,000 個虛擬使用者分鐘

3,000 個虛擬使用者分鐘 / 每小時 60 分鐘 = 50 個虛擬使用者小時

```
* JMeter 腳本
```
JMeter 線程數，最多設定 250

每個引擎最多也是 250
1000人，就設定 4 個引擎

250 x 4 = 1000

```