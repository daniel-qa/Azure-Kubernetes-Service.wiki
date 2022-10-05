https://learn.microsoft.com/en-us/cli/azure/acr?view=azure-cli-latest#az-acr-build

# az build
> 透過 az build 指令，build 本地 dockerfile，並推送到 az regisrty

```
az acr build --image sample/hello-world:v1 \
  --registry myregistry  \
  --file Dockerfile . 

```
https://learn.microsoft.com/zh-tw/cli/azure/acr?view=azure-cli-latest#az_acr_list
