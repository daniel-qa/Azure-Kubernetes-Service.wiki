https://kubernetes.io/zh-cn/docs/tasks/inject-data-application/define-command-argument-container/


## 本示例中，将创建一个只包含单个容器的 Pod。在 Pod 配置文件中设置了一个命令与两个参数：
* [pods/commands.yaml](https://raw.githubusercontent.com/kubernetes/website/main/content/zh-cn/examples/pods/commands.yaml)
```
apiVersion: v1
kind: Pod
metadata:
  name: command-demo
  labels:
    purpose: demonstrate-command
spec:
  containers:
  - name: command-demo-container
    image: debian
    command: ["printenv"]
    args: ["HOSTNAME", "KUBERNETES_PORT"]
  restartPolicy: OnFailure
```

