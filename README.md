# CI/CD local com GitLab CE + Kubernetes (sem custo de nuvem)

Pipeline de CI/CD completo — build de imagem Docker e deploy em um cluster Kubernetes real — rodando inteiramente em ambiente local (Windows + WSL + VirtualBox/Vagrant), sem depender de nenhuma conta de nuvem paga.

## Objetivo

Reproduzir o fluxo de CI/CD ensinado em cursos que normalmente usam GCP/AWS, mas sem precisar de cartão de crédito ou conta de nuvem — mantendo o mesmo nível de realismo: cluster Kubernetes de verdade (via `kubeadm`), GitLab CE de verdade, GitLab Runner de verdade.

## Arquitetura

```mermaid
graph LR
    subgraph "Windows Host"
        WSL["WSL Ubuntu<br/>GitLab CE (container)"]
    end
    subgraph "VirtualBox — rede host-only 172.89.0.0/24"
        M["master-1<br/>control-plane"]
        W1["worker-1<br/>node + GitLab Runner"]
        W2["worker-2<br/>node"]
    end
    WSL -- "http://192.168.56.1:8929<br/>(netsh portproxy)" --> W1
    W1 -- "kubectl apply<br/>(KUBE_CONFIG)" --> M
    M --- W1
    M --- W2
```

- GitLab CE roda em container Docker dentro do WSL, exposto em `http://192.168.56.1:8929` via `netsh portproxy` do Windows.
- Cluster Kubernetes real, provisionado com `kubeadm` via Vagrant/VirtualBox (1 control-plane + 2 workers).
- `worker-1` também roda o **GitLab Runner** (Docker Executor), responsável por executar os jobs do pipeline.

## Pipeline

| Stage | Job | O que faz |
|---|---|---|
| test | `hello_job` | Smoke test simples — confirma que o runner está respondendo |
| build | `criar_imagens` | Builda a imagem Docker (via Docker-in-Docker) e publica no Docker Hub |
| deploy | `deploy_local_runner` / `deploy_job` | Aplica Deployment + Service no cluster real via `kubectl` |

## Decisões técnicas e por quê

- **Docker-in-Docker sem TLS** (`DOCKER_TLS_CERTDIR: ""`, `DOCKER_HOST: tcp://docker:2375`): mais simples de operar com um runner já em modo `privileged`, e evita uma race condition real de geração de certificado que existe no modo com TLS (documentada no lab [cicd-dio](https://github.com/jcadeoliveira/cicd-dio)).
- **`bitnami/kubectl:latest` com `entrypoint: [""]`**: obrigatório — essa imagem tem um entrypoint próprio que quebra a execução do `script:` do GitLab CI se não for sobrescrito.
- **`KUBE_CONFIG` como variável de CI/CD tipo `File`** (não `Variable`): contém o `admin.conf` do cluster. Usar o tipo errado faz o `kubectl --kubeconfig="$KUBE_CONFIG"` tentar abrir um arquivo cujo "nome" é o YAML inteiro — erro real encontrado durante o desenvolvimento.
- **Runner com `privileged = true`**: necessário para o Docker-in-Docker funcionar dentro do executor Docker.

## O que este lab demonstra

- Pipeline completo test → build → deploy, contra um cluster Kubernetes real (não simulado).
- Deploy idempotente e persistente: o resultado sobrevive ao fim do job (Deployment + Service `NodePort`).
- Uso de variáveis de CI/CD sensíveis (credenciais de registry, kubeconfig) de forma segura via GitLab CI/CD Variables.
