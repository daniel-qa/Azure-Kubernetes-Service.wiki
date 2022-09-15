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