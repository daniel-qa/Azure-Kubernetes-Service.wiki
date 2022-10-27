https://kubernetes.io/zh-cn/docs/concepts/services-networking/connect-applications-service/

# Service 

> 透過 **- name: http** 來綁定 Service 的 port

> 多个端口的时候需要行业下面的例子一样指定port的name

```
apiVersion: v1
kind: Service
metadata:
  name: svc1
  namespace: default
spec:
  ports:
  - name: port7064
    protocol: TCP
    port: 7064
    targetPort: 31496
  - name: port7164
    protocol: TCP
    port: 7164
    targetPort: 31337
---
apiVersion: v1
kind: Endpoints
metadata:
  name: svc1
  namespace: default
subsets:
  - addresses:
      - ip: 192.168.1.2
    ports:
    - name: port7064
      port: 31496
    - name: port7164
      port: 31337
```

* Deployment Yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
spec:
  selector:
    matchLabels:
      app: hello
      tier: backend
      track: stable
  replicas: 7
  template:
    metadata:
      labels:
        app: hello
        tier: backend
        track: stable
    spec:
      containers:
        - name: hello
          image: "gcr.io/google-samples/hello-go-gke:1.0"
          ports:
            - name: http
              containerPort: 80
```
* Service Yaml
```
kind: Service
apiVersion: v1
metadata:
  name: hello
spec:
  selector:
    app: hello
    tier: backend
  ports:
  - protocol: TCP
    port: 80
    targetPort: http

```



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
