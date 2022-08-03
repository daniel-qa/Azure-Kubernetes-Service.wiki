# Service 
* 內部 port
```
apiVersion: v1
kind: Service
metadata:
  name: php-fpm
  labels:
    run: my-nginx
spec:
  ports:
  - port: 80
    protocol: TCP
  selector:
    run: php-fpm
```