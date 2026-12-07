# Implantação de Aplicação Fullstack no Kubernetes (Kind)

Projeto de implantação de uma aplicação fullstack de gerenciamento de mensagens (**React + Flask + PostgreSQL**) em um cluster **Kubernetes local utilizando Kind**, com separação de Namespaces, escalabilidade por réplicas, persistência de dados e roteamento de acesso via NGINX Ingress Controller.

## Aluno

- **Nome:** Cauã Victor Fonseca D'Almeida
- **Matrícula:** 20241380021

---

## Arquitetura da Solução

O cluster Kubernetes é provisionado utilizando **Kind**, com 1 nó `control-plane` e mapeamento das portas `7080` e `7443` do computador para as portas `80` e `443` do cluster.

A aplicação está organizada em dois Namespaces:

- **Namespace `app`:**
  - **Frontend (`frontend`):** aplicação desenvolvida em React, executada em um Deployment com **2 réplicas**, utilizando a imagem `cauafonseca/frontend:latest`, exposta internamente por meio de um Service ClusterIP na porta `80`.
  - **Backend (`backend`):** API desenvolvida em Python/Flask, executada em um Deployment com **2 réplicas**, utilizando a imagem `cauafonseca/backend:latest`, exposta internamente por meio de um Service ClusterIP na porta `5000`.
  - **ConfigMap (`backend-config`):** armazena as configurações de conexão com o banco de dados e parâmetros de execução da API.
  - **Secret (`backend-secret`):** armazena as credenciais de acesso ao PostgreSQL.
  - **Ingress (`projeto01-ingress`):** gerenciado pelo NGINX Ingress Controller, direcionando as requisições para o frontend e backend através do domínio `cauafonseca.com.br`.

- **Namespace `database`:**
  - **Banco de Dados (`postgres`):** PostgreSQL 15 executado por meio de um StatefulSet com 1 réplica.
  - **Secret (`postgres-secret`):** armazena as credenciais e configurações iniciais do banco de dados.
  - **Services (`postgres` e `postgres-headless`):** permitem a comunicação interna com o banco de dados.
  - **Persistência:** PersistentVolumeClaim de **1 GiB**, criado automaticamente pelo `volumeClaimTemplates` do StatefulSet, utilizando o StorageClass `standard` e acesso `ReadWriteOnce`.

### Imagens públicas no Docker Hub

- **Frontend:** [cauafonseca/frontend](https://hub.docker.com/r/cauafonseca/frontend)
- **Backend:** [cauafonseca/backend](https://hub.docker.com/r/cauafonseca/backend)

---

## Estrutura do Repositório

```text
projeto-k8s-deploy/
├── README.md
├── namespace.yaml
├── kind-config.yaml
├── frontend/
│   └── deployment.yaml
├── backend/
│   ├── deployment.yaml
│   └── configmap.yaml
├── database/
│   ├── statefulset.yaml
│   ├── pvc.yaml
│   └── secret.yaml
└── ingress/
    └── ingress.yaml
```

**Observação:** o arquivo `database/pvc.yaml` documenta a configuração do PVC. O volume persistente é criado automaticamente pelo StatefulSet por meio de `volumeClaimTemplates`, definido em `database/statefulset.yaml`.

---

## Passo a Passo para Replicar o Cenário

### 1. Pré-requisitos

Certifique-se de possuir Docker, Kind e kubectl instalados:

```bash
docker --version
kind --version
kubectl version --client
```

O serviço do Docker deve estar em execução.

### 2. Clonar o Repositório

Clone o repositório do projeto:

```bash
git clone https://github.com/caua-fonseca/projeto-k8s-deploy.git
cd projeto-k8s-deploy
```

### 3. Criar o Cluster Kind

O arquivo `kind-config.yaml` configura o cluster com um nó control-plane e o mapeamento das portas necessárias para o Ingress.

Crie o cluster:

```bash
kind create cluster --config kind-config.yaml
```

Verifique os nós:

```bash
kubectl get nodes
```

### 4. Instalar o NGINX Ingress Controller

Execute:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.13.3/deploy/static/provider/kind/deploy.yaml
```

Aguarde o controlador ficar disponível:

```bash
kubectl wait --namespace ingress-nginx \
  --for=condition=Ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=180s
```

Verifique:

```bash
kubectl get pods -n ingress-nginx
```

### 5. Criar os Namespaces

Aplique o arquivo `namespace.yaml`:

```bash
kubectl apply -f namespace.yaml
```

Verifique:

```bash
kubectl get namespaces
```

### 6. Aplicar os Manifestos da Aplicação

**Banco de dados:**

```bash
kubectl apply -f database/secret.yaml
kubectl apply -f database/statefulset.yaml
```

**Backend:**

```bash
kubectl apply -f backend/configmap.yaml
kubectl apply -f backend/deployment.yaml
```

**Frontend:**

```bash
kubectl apply -f frontend/deployment.yaml
```

**Ingress:**

```bash
kubectl apply -f ingress/ingress.yaml
```

**Observação:** não é necessário aplicar `database/pvc.yaml`, pois o PVC é gerenciado automaticamente pelo StatefulSet.

Verifique os recursos:

```bash
kubectl get pods -n app
kubectl get pods -n database
kubectl get services -A
kubectl get ingress -n app
kubectl get pvc -n database
```

### 7. Configurar o Domínio Local

Para acessar a aplicação pelo domínio `cauafonseca.com.br`, adicione a seguinte entrada ao arquivo `/etc/hosts`:

```bash
grep -q "cauafonseca.com.br" /etc/hosts || \
echo "127.0.0.1 cauafonseca.com.br" | sudo tee -a /etc/hosts
```

Como o Kind utiliza a porta `7080` no computador para acessar a porta `80` do cluster, configure o redirecionamento local:

```bash
sudo iptables -t nat -A PREROUTING \
-p tcp --dport 80 -j REDIRECT --to-ports 7080

sudo iptables -t nat -A OUTPUT \
-p tcp -d 127.0.0.1 --dport 80 -j REDIRECT --to-ports 7080
```

### 8. Testar e Acessar a Aplicação

Teste a API:

```bash
curl http://cauafonseca.com.br/api/health
```

Consulte as mensagens:

```bash
curl http://cauafonseca.com.br/api/mensagens
```

Acesse a aplicação pelo navegador:

**http://cauafonseca.com.br**

---

## Validação da Persistência de Dados

Para verificar se o PostgreSQL mantém os registros após a recriação do Pod:

```bash
kubectl delete pod postgres-0 -n database
```

Aguarde o Pod voltar a ficar disponível:

```bash
kubectl wait --for=condition=Ready pod/postgres-0 \
-n database --timeout=120s
```

Consulte novamente as mensagens:

```bash
curl http://cauafonseca.com.br/api/mensagens
```

Se os registros continuarem disponíveis, a persistência dos dados foi validada.
