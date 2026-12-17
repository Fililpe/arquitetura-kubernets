# Arquitetura Kubernetes

## Imagem própria, Pod e Service (Victor Julius)

Esta parte cobre a **imagem própria** publicada no Docker Hub e os manifestos `pod.yml` e `service.yml`, que
colocam a aplicação para rodar no cluster e a deixam acessível pelo navegador.

### Imagem própria no Docker Hub

A aplicação é uma página web estática servida pelo **nginx**. O código está em [`app/`](app/):

| Arquivo | Função |
|---|---|
| `app/Dockerfile` | Parte da imagem oficial `nginx:1.27-alpine` e copia a página para a pasta do nginx |
| `app/index.html` | Página exibida quando o Service é acessado |

Imagem publicada: **[`vjls21/k8s-recuperacao:1.0`](https://hub.docker.com/r/vjls21/k8s-recuperacao)**

```bash
# construir e publicar a imagem (dentro de arquitetura_kubernetes/app)
docker build -t vjls21/k8s-recuperacao:1.0 .
docker login
docker push vjls21/k8s-recuperacao:1.0
```

Usamos uma **tag fixa (`1.0`)** em vez de `latest`: assim o Pod sempre roda a mesma versão da imagem, e uma
publicação nova não muda o que está no cluster sem querer.

### Pod (`pod.yml`)

O **Pod** é a menor unidade que o Kubernetes executa: um "envelope" que roda um ou mais containers no mesmo
nó, compartilhando endereço de rede e armazenamento. Cada Pod recebe um IP interno do cluster, mas esse IP muda
quando o Pod é recriado. Por isso o acesso é feito por um Service.

| Campo | Valor | Para que serve |
|---|---|---|
| `kind` | `Pod` | Tipo do objeto criado |
| `metadata.name` | `k8s-recuperacao-pod` | Nome do Pod no cluster |
| `metadata.labels.app` | `k8s-recuperacao` | Rótulo que o Service usa para encontrar o Pod |
| `containers[].image` | `vjls21/k8s-recuperacao:1.0` | Imagem própria baixada do Docker Hub |
| `containers[].ports` | `80` | Porta em que o nginx escuta dentro do container |
| `resources` | requests 50m CPU / 32Mi; limits 200m CPU / 64Mi | Reserva e teto de recursos, para o Pod não consumir o nó inteiro |

### Service (`service.yml`)

O **Service** dá um endereço **estável** para acessar os Pods. Ele não aponta para um IP fixo: encontra os Pods
pelo **seletor de rótulos** (`app: k8s-recuperacao`) e distribui o tráfego entre eles. Se o Pod for recriado com
outro IP, o Service continua funcionando.

Usamos o tipo **NodePort**, que abre uma porta em todos os nós do cluster (faixa 30000–32767) para acesso de fora:

```
Navegador ──> Nó (porta 30080) ──> Service (porta 80) ──> Pod (containerPort 80)
```

| Campo | Valor | Para que serve |
|---|---|---|
| `type` | `NodePort` | Expõe o Service fora do cluster |
| `selector.app` | `k8s-recuperacao` | Liga o Service ao Pod pelo rótulo |
| `port` | `80` | Porta do Service dentro do cluster |
| `targetPort` | `80` | Porta do container para onde o tráfego vai |
| `nodePort` | `30080` | Porta aberta no nó para acesso externo |

### Como aplicar no minikube

```bash
minikube start
kubectl apply -f pod.yml -f service.yml
kubectl get pods,svc                       # Pod em Running e Service com 80:30080/TCP
kubectl get endpoints k8s-recuperacao-service   # mostra o IP do Pod ligado ao Service
minikube service k8s-recuperacao-service   # abre a página no navegador
```

Para remover: `kubectl delete -f service.yml -f pod.yml`.

> As evidências oficiais da execução no minikube (comandos, resultados e acesso pelo navegador) ficam na parte
> do Filipe.
