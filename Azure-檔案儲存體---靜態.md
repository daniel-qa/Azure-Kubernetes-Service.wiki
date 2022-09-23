https://learn.microsoft.com/zh-tw/azure/aks/azure-files-volume

## 創建靜態  PVC -> 檔案共用  

1. pvc 指定 share name

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: azurefile
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: azurefile-csi
  volumeName: azurefile
  resources:
    requests:
      storage: 5Gi
```