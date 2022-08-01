https://kubernetes.io/zh-cn/docs/tasks/inject-data-application/define-command-argument-container/


## 使用环境变量来设置参数
```
env:
- name: MESSAGE
  value: "hello world"
command: ["/bin/echo"]
args: ["$(MESSAGE)"]
```
## 在 Shell 来执行命令
> 有时候，你需要在 Shell 脚本中运行命令。 例如，你要执行的命令可能由多个命令组合而成，或者它就是一个 Shell 脚本。 这时，就可以通过如下方式在 Shell 中执行命令：
```
command: ["/bin/sh"]
args: ["-c", "while true; do echo hello; sleep 10;done"]
```
## 创建一个只包含单个容器的 Pod。添加一个命令与两个参数：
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
* 創建 pod
```
kubectl apply -f https://k8s.io/examples/pods/commands.yaml
```
* 取得 pod
```
kubectl get pods
```
* 如果要获取容器启动时执行命令的输出结果，可以通过 Pod 的日志进行查看：
```
kubectl logs command-demo
```
* 日志中显示了 HOSTNAME 与 KUBERNETES_PORT 这两个环境变量的值：
```
command-demo
tcp://10.3.240.1:443
```

* 範例
```
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  shareProcessNamespace: true
  containers:
  - name: nginx
    image: nginx
  - name: shell
    image: busybox
    stdin: true
    tty: true
```



