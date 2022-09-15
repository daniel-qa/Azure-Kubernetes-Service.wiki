https://docs.microsoft.com/zh-tw/azure/aks/azure-files-volume
* mountOptions
```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: azurefile
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: azurefile-csi
  csi:
    driver: file.csi.azure.com
    readOnly: false
    volumeHandle: unique-volumeid  # make sure this volumeid is unique in the cluster
    volumeAttributes:
      resourceGroup: EXISTING_RESOURCE_GROUP_NAME  # optional, only set this when storage account is not in the same resource group as agent node
      shareName: aksshare
    nodeStageSecretRef:
      name: azure-secret
      namespace: default
  mountOptions:
    - dir_mode=0777
    - file_mode=0777
    - uid=0
    - gid=0
    - mfsymlinks
    - cache=strict
    - nosharesock
    - nobrl
```



https://docs.microsoft.com/zh-tw/troubleshoot/azure/azure-kubernetes/mountoptions-settings-azure-files

* webfile
```
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: webfile
provisioner: kubernetes.io/azure-file
mountOptions:
  - dir_mode=0777
  - file_mode=0777
  - uid=1000
  - gid=1000
  - mfsymlinks
  - nobrl
  - cache=none
parameters:
  skuName: Standard_LRS
```

## 參數說明
* cache
```
cache=
Cache mode. See the section below on CACHE COHERENCY for details. Allowed values are:
�� none: do not cache file data at all
�� strict: follow the CIFS/SMB2 protocol strictly
�� loose: allow loose caching semantics
The default in kernels prior to 3.7 was "loose". As of kernel 3.7 the default is "strict".
```
* [sku_types](https://docs.microsoft.com/zh-tw/rest/api/storagerp/srp_sku_types)

SKU 主要和備援機制有關

* 參考

通过添加-o参数指定挂载可选选项：
```
uid：挂载成功后，文件所属的用户。如果未设置uid，则默认uid=0。
gid：挂载成功后，文件所属的用户组。如果未设置gid，则默认gid=0。
dir_mode：向用户授予指定目录的读取、写入和执行权限。必须以0开头，例如：0755、0644等。如果未设置dir_more，则默认dir_mode=0755。
file_mode：向用户授予普通文件的读取、写入和执行权限。必须以0开头，例如：0755、0644等。如果未设置file_mode，则默认file_mode=0755。
mfsymlinks：支持symbol link功能。
cache：
cache=strict：设置SMB文件系统使用客户端缓存。如果未设置cache，则默认cache=strict。
cache=none：设置SMB文件系统不使用客户端缓存。
```