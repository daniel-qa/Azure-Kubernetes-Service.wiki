https://kubernetes.io/zh-cn/docs/concepts/services-networking/connect-applications-service/

# Service 
* 內部 port
```
apiVersion: v1
kind: Service
metadata:
  name: php-fpm
spec:
  type: ClusterIP
  ports:
  - port: 9000
  selector:
    app: php-fpm
```
