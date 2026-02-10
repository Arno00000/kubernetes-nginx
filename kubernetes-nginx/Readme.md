# Kubernetes Nginx + Apache (POC) — Web Solutions Ltda.

Prova de conceito de conteinerização e orquestração com Kubernetes (Minikube), atendendo ao requisito:
- **Nginx acessível na porta 8080**
- **Apache HTTPD acessível na porta 8081**

O objetivo é demonstrar **coexistência**, **isolamento**, **escala independente** e **replicabilidade** usando manifestos YAML.

---

## Tecnologias utilizadas

- **Ubuntu 24.04 (VM VirtualBox)** — ambiente de execução
- **Visual Studio Code (VS Code)** — edição dos arquivos do projeto
- **Docker** — runtime de containers e base para imagens
- **Kubernetes** — orquestração de containers
- **Minikube** — cluster Kubernetes local para laboratório
- **kubectl** — CLI para aplicar e gerenciar recursos do cluster

---

## Estrutura do repositório

```
kubernetes-nginx/
├─ README.md
├─ namespace/
│  └─ namespace.yaml
├─ configmap/
│  ├─ nginx-configmap.yaml
│  └─ apache-configmap.yaml
├─ secret/
│  └─ nginx-secret.yaml
├─ deployment/
│  ├─ nginx-deployment.yaml
│  └─ apache-deployment.yaml
├─ service/
│  ├─ nginx-service.yaml
│  └─ apache-service.yaml
├─ ingress/
│  └─ nginx-ingress.yaml
└─ hpa/
   └─ nginx-hpa.yaml
```

> Observação: para ambiente local, os Services estão como **ClusterIP** (boa prática). O acesso externo é feito via **port-forward**.

---

## Pré-requisitos

- Docker instalado e funcionando
- Minikube instalado
- kubectl instalado

---

## Passo a passo (comandos e função)

### 1) Iniciar o cluster
```bash
minikube start
# Inicia um cluster Kubernetes local usando o Minikube.
```

Verificar:
```bash
kubectl cluster-info
# Mostra informações do control plane e serviços principais do cluster.
```

### 2) Aplicar recursos Kubernetes (ordem recomendada)
```bash
kubectl apply -f namespace/namespace.yaml
# Cria o namespace "test" para isolar os recursos do projeto.

kubectl apply -f configmap/nginx-configmap.yaml
# Configuração e conteúdo do Nginx (nginx.conf + index.html).

kubectl apply -f configmap/apache-configmap.yaml
# Conteúdo do Apache via ConfigMap (index.html).

kubectl apply -f secret/nginx-secret.yaml
# Secret de exemplo consumido pelo Nginx via env (dados sensíveis).

kubectl apply -f deployment/nginx-deployment.yaml
# Deployment do Nginx (replicas, probes, volumes).

kubectl apply -f deployment/apache-deployment.yaml
# Deployment do Apache (separado e independente do Nginx).

kubectl apply -f service/nginx-service.yaml
# Service do Nginx (endereço fixo interno para os pods).

kubectl apply -f service/apache-service.yaml
# Service do Apache (endereço fixo interno para os pods).
```

Checar status:
```bash
kubectl get all -n test
# Lista pods, deployments, services, replicaset etc. do namespace test.
```

---

## Testes de acesso (requisito 8080 e 8081)

Abra **dois terminais**:

### Nginx (8080)
```bash
kubectl port-forward svc/nginx-service 8080:80 -n test
# Expõe o Service do Nginx na máquina local: http://localhost:8080
```

### Apache (8081)
```bash
kubectl port-forward svc/apache-service 8081:80 -n test
# Expõe o Service do Apache na máquina local: http://localhost:8081
```

---

## Escalabilidade independente (demonstração)

```bash
kubectl scale deployment nginx-deployment --replicas=3 -n test
# Aumenta o número de pods do Nginx sem afetar o Apache.

kubectl scale deployment apache-deployment --replicas=2 -n test
# Aumenta o número de pods do Apache sem afetar o Nginx.
```

---

## (Opcional) HPA do Nginx

```bash
kubectl apply -f hpa/nginx-hpa.yaml
# Habilita autoscaling (HPA) do Nginx por uso de CPU.
```

Verificar:
```bash
kubectl get hpa -n test
# Mostra o estado do autoscaler.
```

---

## Limpeza do ambiente

```bash
kubectl delete namespace test
# Remove todos os recursos do projeto de uma vez.

minikube stop
# Para o cluster local.
```

---

## Referências

- Docker Documentation: https://docs.docker.com/
- Kubernetes Documentation: https://kubernetes.io/docs/