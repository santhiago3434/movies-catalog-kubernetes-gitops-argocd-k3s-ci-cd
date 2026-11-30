# 🎬 MOVIES TMDA — Catálogo de Filmes Full-Stack em Kubernetes

> Plataforma full-stack de catálogo de filmes com área Premium, pagamentos, e-mails transacionais e assistente virtual com IA — orquestrada em **Kubernetes** com **GitOps (Argo CD)** e **pipeline CI/CD**.

[![CI](https://github.com/santhiago3434/movies-catalog-kubernetes-gitops-argocd-k3s-ci-cd/actions/workflows/ci.yml/badge.svg)](https://github.com/santhiago3434/movies-catalog-kubernetes-gitops-argocd-k3s-ci-cd/actions/workflows/ci.yml)
![Kubernetes](https://img.shields.io/badge/Kubernetes-k3d-326CE5?logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-GitOps-EF7B4D?logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python_3.12-009688?logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-Ingress-009639?logo=nginx&logoColor=white)

---

## 📋 Sobre o projeto

O **MOVIES TMDA** é uma aplicação full-stack onde o usuário busca filmes (via API do TMDB), monta sua lista pessoal (*quero ver*, *assistindo*, *assistido*) e pode assinar um plano **Premium** com conteúdo exclusivo. O projeto foi construído como estudo aprofundado de **arquitetura em microsserviços sobre Kubernetes**, integrando pagamentos, e-mails, geração de documentos e um chatbot com Inteligência Artificial.

Todo o ambiente roda em um cluster **Kubernetes local (k3d)**, com frontend e backend em containers separados, banco de dados persistente, roteamento via **NGINX Ingress**, **deploy automatizado por GitOps (Argo CD)** e **integração contínua (GitHub Actions)**.

---

## ✨ Funcionalidades

### 👤 Autenticação & Segurança
- Cadastro com **double opt-in** (confirmação por e-mail)
- Login por **usuário OU e-mail**
- Senhas com **bcrypt** + verificação de vazamento via **HIBP** (Have I Been Pwned)
- **JWT** para sessões · proteção **anti-robô** (Cloudflare Turnstile)
- Fluxo de **"Esqueci minha senha"** por e-mail

### 🎥 Catálogo
- Busca de filmes em tempo real (API do TMDB)
- Vitrine de destaques (em alta, lançamentos, populares, 2027, novembro)
- Detalhes com sinopse, trailers e galeria de imagens
- Lista pessoal com status (quero ver / assistindo / assistido)

### 💳 Assinatura Premium
- Pagamento via **PayPal (Sandbox)** — Orders API v2
- **Reembolso/estorno** com um clique
- **Comprovante em PDF** gerado no servidor (fpdf2) e anexado por e-mail
- Histórico de transações (livro-razão) com exclusão

### 🤖 Assistente Virtual (IA)
- Chatbot integrado com **Groq** (modelo GPT-OSS-20B)
- **RAG** (Retrieval-Augmented Generation): o bot conhece o catálogo real e os dados da conta
- Anti-alucinação: nunca inventa filmes ou políticas inexistentes

### 📧 E-mails & Conformidade
- E-mails transacionais via **Mailtrap** (confirmação, reset, pagamento, estorno)
- Formulário de contato
- Políticas de **Privacidade, Assinatura e Cancelamento** (LGPD / CDC)

---

## 🛠️ Stack

| Camada | Tecnologias |
|---|---|
| **Frontend** | Angular 22 · TypeScript · Tailwind CSS v4 · Signals |
| **Backend** | Python 3.12 · FastAPI · SQLAlchemy 2.0 · Uvicorn |
| **Banco** | MySQL 8 (StatefulSet) · phpMyAdmin |
| **Infra** | Docker (multi-stage) · Kubernetes (k3d) · NGINX Ingress |
| **CI/CD & GitOps** | GitHub Actions · GHCR · **Argo CD** |
| **Integrações** | TMDB · PayPal Sandbox · Mailtrap · Groq (IA) · Cloudflare Turnstile · HIBP |

---

## 🏗️ Arquitetura

### 🖥️ Runtime — o que roda no cluster

```
                        ┌─────────────────────────────┐
   Navegador  ───────▶  │     NGINX Ingress (k3d)      │
                        └──────────────┬──────────────┘
                              /         │         /api
                        ┌─────▼─────┐   │   ┌──────▼───────┐
                        │ Frontend  │   │   │   Backend     │
                        │ Angular + │   │   │  FastAPI      │
                        │  NGINX    │   │   │ (2 réplicas)  │
                        └───────────┘   │   └──────┬───────┘
                                        │          │
                                 ┌──────▼──────┐   │   APIs externas:
                                 │  MySQL 8    │◀──┘   TMDB · PayPal
                                 │ StatefulSet │       Mailtrap · Groq
                                 └─────────────┘
```

### 🔄 Pipeline — do push ao cluster (CI/CD + GitOps)

```mermaid
flowchart TD
    DEV[Git push] --> GHA[GitHub Actions<br/>CI: valida + builda imagens]
    GHA --> GHCR[(GHCR<br/>imagens Docker)]
    GHA -. atualiza manifests .-> REPO[(Repositório Git<br/>k8s/ manifests)]
    ARGO[Argo CD] -->|sincroniza + self-heal| K8S
    REPO --> ARGO

    subgraph K8S["Cluster Kubernetes (k3d)"]
      ING[NGINX Ingress] -->|/| FE[Frontend<br/>Angular + NGINX]
      ING -->|/api| BE[Backend<br/>FastAPI · 2 réplicas]
      BE --> DB[(MySQL 8<br/>StatefulSet)]
    end

    U[Navegador] --> ING
    BE -.-> EXT[APIs externas<br/>TMDB · PayPal · Mailtrap · Groq]
```

---

## 🔄 CI/CD & GitOps

O grande diferencial do projeto: **código quebrado nunca chega ao cluster.**

### Integração Contínua — GitHub Actions (`.github/workflows/ci.yml`)
Pipeline com **portão de qualidade** em 4 jobs:

| Job | O que valida |
|---|---|
| **Backend · Python 3.12** | dependências e checagens do FastAPI |
| **Frontend · Angular 22** | build do Angular |
| **Manifests · Kubernetes** | validação dos YAMLs do `k8s/` |
| **Build das imagens Docker** | só roda **se os 3 passarem** (`needs: [...]`) → publica no **GHCR** |

➡️ Resultado: imagens só são publicadas a partir de código validado.

### Entrega Contínua — Argo CD (GitOps)
O **Argo CD** vigia o repositório e mantém o cluster **sincronizado com o Git** (*source of truth*):
- **Synced + Healthy** = o cluster reflete exatamente o que está versionado.
- **Self-heal**: se um recurso for apagado/alterado manualmente, o Argo o **recria sozinho** em segundos — divergência não sobrevive.

> 💼 Em entrevista: *"Uso GitOps com Argo CD — o Git é a fonte da verdade e o cluster se auto-corrige (self-heal); o pipeline do GitHub Actions só publica imagens que passaram no portão de qualidade."*

---

## 🚀 Como rodar

### Pré-requisitos
- Docker · k3d · kubectl
- Contas (gratuitas) para as integrações: TMDB, PayPal Developer, Mailtrap, Groq

### 0. Clonar o repositório
```bash
git clone https://github.com/santhiago3434/movies-catalog-kubernetes-gitops-argocd-k3s-ci-cd.git
cd movies-catalog-kubernetes-gitops-argocd-k3s-ci-cd
```

### 1. Criar o cluster (sem o Traefik — o roteamento é via NGINX Ingress)
```bash
k3d cluster create movies-tmda --port "8090:80@loadbalancer" --k3s-arg "--disable=traefik@server:*"
```

### 2. Instalar o NGINX Ingress Controller
O cluster usa o **NGINX Ingress** como porta de entrada (`ingressClassName: nginx`). Sem este passo, o `http://localhost:8090` responde **404**.
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.3/deploy/static/provider/cloud/deploy.yaml

# aguarda o controller ficar pronto
kubectl wait -n ingress-nginx --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller --timeout=180s
```

### 3. Criar os Secrets (as chaves ficam FORA do código)
> Dica: copie os modelos `k8s/*-secret.yaml.example`, preencha com suas chaves e aplique — ou use os comandos abaixo.
```bash
kubectl create secret generic mysql-secret     --from-literal=MYSQL_USER=... --from-literal=MYSQL_PASSWORD=... --from-literal=MYSQL_DATABASE=catalogo
kubectl create secret generic tmdb-secret      --from-literal=TMDB_API_KEY=...
kubectl create secret generic jwt-secret       --from-literal=JWT_SECRET=...
kubectl create secret generic turnstile-secret --from-literal=TURNSTILE_SECRET=...
kubectl create secret generic groq-secret      --from-literal=GROQ_API_KEY=...
kubectl create secret generic mailtrap-secret  --from-literal=MAIL_HOST=... --from-literal=MAIL_USER=... --from-literal=MAIL_PASS=...
kubectl create secret generic paypal-secret    --from-literal=PAYPAL_CLIENT_ID=... --from-literal=PAYPAL_SECRET=...
```

### 4. Aplicar os manifestos e fazer o deploy
```bash
kubectl apply -f k8s/
./deploy.sh ambos          # builda e sobe backend + frontend
```
> Para deploy automatizado por GitOps, aplique também o `Application` do Argo CD: `kubectl apply -f k8s/argocd/application.yaml`.

### 5. Acessar
```
http://localhost:8090
```

> 💡 Durante o desenvolvimento do frontend, use `npx ng serve --proxy-config proxy.conf.json` (hot reload em `localhost:4200`).

---

## 📁 Estrutura

```
.
├── backend/              # FastAPI (API, autenticação, pagamentos, IA)
│   ├── app/main.py
│   ├── requirements.txt
│   └── Dockerfile        # imagem Python slim
├── frontend/             # Angular (SPA)
│   ├── src/app/
│   └── Dockerfile        # multi-stage: build Angular → NGINX
├── k8s/                  # manifestos Kubernetes (deployments, services, ingress, secrets)
│   ├── *-secret.yaml.example   # modelos de secret (sem valores reais)
│   └── argocd/application.yaml # app do Argo CD (GitOps)
├── .github/workflows/ci.yml    # pipeline CI (4 jobs → GHCR)
└── deploy.sh             # script de build + deploy (front | back | ambos)
```

---

## 🧠 Destaques técnicos

- **GitOps com Argo CD:** o Git é a fonte da verdade; o cluster se auto-corrige (*self-heal*) ao detectar divergência.
- **CI com portão de qualidade:** imagens só são publicadas no GHCR após backend, frontend e manifests passarem na validação.
- **RAG (Retrieval-Augmented Generation):** o chatbot recebe os filmes reais do catálogo e os dados da conta injetados em contexto antes de responder — evitando alucinações.
- **Multi-stage Docker build:** a imagem do frontend compila o Angular numa etapa e serve só os arquivos estáticos via NGINX, deixando a imagem final enxuta.
- **Cache de camadas:** `package.json` e `requirements.txt` são copiados antes do código para reaproveitar a instalação de dependências entre builds.
- **Segurança por padrão:** segredos nunca ficam no código (via Secrets do k8s + `os.getenv`); proteção contra IDOR, tabnabbing, enumeração de usuários e injeção de HTML.

---

## 📄 Licença & Créditos

Projeto desenvolvido para **fins educativos e de portfólio**. O código está sob a licença **MIT** — veja o arquivo [LICENSE](./LICENSE).

Este produto usa a API do **TMDB**, mas não é endossado nem certificado pelo TMDB.
Pagamentos processados em ambiente **sandbox** do PayPal (sem cobrança real).
Imagens e dados de filmes pertencem a seus respectivos titulares, conforme a **Lei nº 9.610/98**.

---

## 👤 Autor

**Santhiago** · [GitHub](https://github.com/santhiago3434)

© 2026 · Santhiago · Código sob a licença **MIT** (veja [LICENSE](./LICENSE)).