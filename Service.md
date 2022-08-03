https://kubernetes.io/zh-cn/docs/concepts/services-networking/connect-applications-service/

# Service 
* 內部 port
```
apiVersion: v1
kind: Service
metadata:
  name: aks-helloworld-one  
spec:
  type: ClusterIP
  ports:
  - port: 80
  selector:
    app: aks-helloworld-one
```
```
apiVersion: v1
kind: Service
metadata:
  name: php-fpm
  labels:
    run: php-fpm
spec:
  ports:
  - port: 80
    protocol: TCP
  selector:
    run: php-fpm
```