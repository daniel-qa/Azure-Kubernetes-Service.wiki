

# 靜態建立PV，PVC

1. 先建立檔案共用 ( file share)
```
  p.s 注意大小設定，要一致
```
2. 建立 PV
>  [fileshare_pv.yaml](https://github.com/daniel-qa/Azure-Kubernetes-Service/blob/main/%E9%9D%9C%E6%85%8B%E5%BB%BA%E7%AB%8BPV%2C%20PVC(%20%E6%AA%94%E6%A1%88%E5%85%B1%E7%94%A8%20)/fileshare_pv.yaml)
3. 建立 PVC
>  [fileshare_pvc.yaml](https://github.com/daniel-qa/Azure-Kubernetes-Service/blob/main/%E9%9D%9C%E6%85%8B%E5%BB%BA%E7%AB%8BPV%2C%20PVC(%20%E6%AA%94%E6%A1%88%E5%85%B1%E7%94%A8%20)/fileshare_pvc.yaml)

4. 掛載
>  [fileshare_mount_pod.yaml](https://github.com/daniel-qa/Azure-Kubernetes-Service/blob/main/%E9%9D%9C%E6%85%8B%E5%BB%BA%E7%AB%8BPV%2C%20PVC(%20%E6%AA%94%E6%A1%88%E5%85%B1%E7%94%A8%20)/fileshare_mount_pod.yaml)
5. 可以使用 UI 檢視file share ，並上傳/修改資料



***
* Files share 參考

https://docs.microsoft.com/en-us/azure/aks/azure-files-volume