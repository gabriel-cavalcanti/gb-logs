# GB Logs — Guia de Desenvolvimento

> **"O log da nossa jornada virando Platform Engineers — em público."**
> Gabriel & Breno · Recife, Brasil · 2026

---

## Como usar este documento

Este guia foi feito para ser seguido do início ao fim, na ordem das tasks.
Cada task tem: o que estudar antes, o que fazer, como dividir e como saber que terminou.

Quando vocês terminarem a Sprint 1 inteira e marcarem todos os checkboxes,
avisem e recebem o guia detalhado da Sprint 2.

**Regras do jogo:**
- Façam cada task juntos (call, presencial, o que for) — um não avança sem o outro entender
- Mini-tasks individuais são feitas em paralelo, mas revisadas juntos antes de seguir
- Dúvida? Primeiro tente 15 minutos sozinho. Depois peça ajuda com o erro específico
- Commit ao final de cada dia, mesmo que não termine a task

---

## Índice

- [Visão do Projeto](#visão-do-projeto)
- [Funcionalidades](#funcionalidades)
- [Stack Tecnológica](#stack-tecnológica)
- [Arquitetura](#arquitetura)
- [Modelo de Dados](#modelo-de-dados)
- [Contrato da API](#contrato-da-api)
- [SPRINT 1 — Guia Detalhado](#sprint-1--guia-detalhado-20-dias)
- [SPRINT 2 — Esboço](#sprint-2--produto-completo)
- [SPRINT 3 — Esboço](#sprint-3--platform-engineering)
- [SPRINT 4 — Esboço](#sprint-4--frontend-evoluído)
- [GitHub e LinkedIn](#github-e-linkedin)

---

## Visão do Projeto

O **GB Logs** é um blog técnico full stack construído do zero por Gabriel e Breno.
A ideia central: em vez de só consumir conteúdo técnico, vamos produzi-lo.
Cada tecnologia que estudamos vira um artigo publicado no próprio blog que construímos.

O blog é, ao mesmo tempo, o produto e o portfólio.

### O time

| Pessoa | Papel geral | Foco de aprendizado |
|---|---|---|
| **Gabriel** | Engenheiro full stack com ênfase em backend/infra | Java, Spring Boot, Docker, segurança, CI/CD |
| **Breno** | Engenheiro full stack com ênfase em frontend | React, TypeScript, Tailwind, experiência do usuário |

> Ambos entendem todo o projeto. A divisão de foco é para aprofundamento,
> não para ignorância — Breno entende o backend, Gabriel entende o frontend.

### Identidade visual

| Token | Cor | Onde usar |
|---|---|---|
| `--bg-primary` | `#0A0E1A` | Fundo geral |
| `--bg-surface` | `#111827` | Cards, sidebar |
| `--bg-border` | `#1E293B` | Bordas |
| `--accent-cyan` | `#22D3EE` | CTAs, links, destaques |
| `--accent-blue` | `#3B82F6` | Gradientes, hover |
| `--text-primary` | `#F1F5F9` | Texto principal |
| `--text-secondary` | `#94A3B8` | Subtítulos, datas |
| `--code-bg` | `#0F172A` | Blocos de código |

- **Tipografia de títulos:** JetBrains Mono (monospace, DNA de programador)
- **Tipografia de corpo:** Inter (limpa, legível)
- **Logo:** `> GB_` com cursor piscando

Referência visual: [blog.formacao.dev](https://blog.formacao.dev)
Dark theme + hero com gradiente + grid de cards + leitura tipográfica limpa.

---

## Funcionalidades

### Lado público (qualquer visitante)

| Código | Funcionalidade | Sprint |
|---|---|---|
| P01 | Homepage: hero + grid de artigos publicados | Sprint 1 |
| P02 | Filtro de artigos por tag/categoria | Sprint 1 |
| P03 | Página de detalhe: título, cover, autor, data, conteúdo Markdown, tempo de leitura | Sprint 1 |
| P04 | Página "Sobre" com info do blog e autores | Sprint 1 |
| P05 | Busca textual por título e conteúdo | Sprint 2 |
| P06 | Comentários moderados | Sprint 2 |
| P07 | Feed RSS `/feed.xml` | Sprint 2 |
| P08 | Sitemap.xml para SEO | Sprint 2 |
| P09 | Paginação de artigos | Sprint 2 |

### Área admin (autores autenticados)

| Código | Funcionalidade | Sprint |
|---|---|---|
| A01 | Login seguro via JWT | Sprint 1 |
| A02 | Dashboard: lista de todos os artigos (incluindo rascunhos) | Sprint 1 |
| A03 | Criar artigo (título, slug automático, sumário, cover URL, conteúdo Markdown, tags, status) | Sprint 1 |
| A04 | Editar artigo | Sprint 1 |
| A05 | Excluir artigo | Sprint 1 |
| A06 | Publicar / despublicar artigo (DRAFT ↔ PUBLISHED) | Sprint 1 |
| A07 | Preview antes de publicar | Sprint 2 |
| A08 | Roles: ADMIN edita tudo, AUTHOR só os próprios | Sprint 2 |
| A09 | Aprovar / rejeitar comentários | Sprint 2 |
| A10 | Métricas simples (views por artigo) | Sprint 2 |
| A11 | Rate limiting no login (brute force protection) | Sprint 2 |

### O que não entra (decisão técnica)

| Feature | Por que não |
|---|---|
| Cadastro público | Mais superfície de ataque. Dois admins seedados no banco resolve. |
| Upload de imagem | Precisa de storage externo (S3). Cover é uma URL por enquanto. |
| Editor visual (WYSIWYG) | Complexidade de UI sem retorno de aprendizado. Admin escreve Markdown puro. |
| Newsletter / e-mail | É uma infra própria. Fora do escopo das primeiras sprints. |
| Comentários na Sprint 1 | Novos usuários escrevendo no banco = XSS, spam, moderação. Custo alto agora. |

---

## Stack Tecnológica

### Backend

| Tecnologia | Versão | Função |
|---|---|---|
| Java | 21 LTS | Linguagem principal |
| Spring Boot | 3.x | Framework principal |
| Spring Web | — | Controllers REST (`@RestController`) |
| Spring Data JPA + Hibernate | — | Acesso ao banco (ORM) |
| Spring Security | — | Proteção de rotas |
| jjwt (JJWT) | 0.12.x | Geração e validação de JWT |
| Flyway | — | Migrations versionadas do banco |
| Bean Validation | — | Validação de entrada (`@NotBlank`, `@Email`) |
| Lombok | — | Reduz boilerplate (`@Getter`, `@Builder`) |
| JUnit 5 + Mockito | — | Testes unitários |
| Maven | — | Build e dependências |
| Docker | — | Containerização |

### Frontend

| Tecnologia | Versão | Função |
|---|---|---|
| React | 18 | Biblioteca de UI |
| TypeScript | 5.x | Tipagem estática |
| Vite | 5.x | Build tool rápido |
| React Router | 6 | Roteamento client-side |
| Axios | 1.x | Chamadas HTTP + interceptor JWT |
| Tailwind CSS | 3.x | Estilização utilitária |
| react-markdown | — | Renderização de Markdown |
| Context API | — | Estado global de autenticação |

### Banco de dados e infra

| Tecnologia | Onde | Função |
|---|---|---|
| PostgreSQL 16 | Docker (local) / Supabase (produção) | Banco relacional |
| Flyway | Backend | Versionamento do schema |
| Docker Compose | Local | Sobe backend + banco juntos |
| Render | Produção | Deploy do backend (container) |
| Vercel | Produção | Deploy do frontend (SPA) |
| Supabase | Produção | Banco gerenciado gratuito |
| GitHub Actions | CI | Build e testes a cada push |

---

## Arquitetura

```
USUÁRIO (browser)
      │
      │ HTTPS
      ▼
┌─────────────────────┐       ┌──────────────────────────────┐
│   FRONTEND (SPA)    │──────▶│      BACKEND (REST API)      │
│  React + TypeScript │  JWT  │    Java + Spring Boot        │
│  Deploy: Vercel     │◀──────│    Deploy: Render (Docker)   │
└─────────────────────┘       └──────────────┬───────────────┘
                                             │ JPA / SQL
                                             ▼
                               ┌─────────────────────────────┐
                               │    BANCO DE DADOS           │
                               │    PostgreSQL               │
                               │    Local: Docker            │
                               │    Produção: Supabase       │
                               └─────────────────────────────┘
```

### Fluxo de uma requisição pública

```
Usuário clica em um artigo
→ React Router renderiza a página ArticleDetail
→ Axios faz GET /api/articles/{slug}
→ Spring Boot recebe a requisição
→ ArticleController chama ArticleService
→ ArticleService chama ArticleRepository
→ Hibernate executa SELECT no PostgreSQL
→ Dados voltam em JSON
→ React renderiza o conteúdo Markdown
```

### Fluxo de uma requisição autenticada (admin)

```
Admin clica em "Publicar artigo"
→ Axios faz PATCH /api/admin/articles/{id}/publish
  com header: Authorization: Bearer <token>
→ JwtAuthFilter intercepta e valida o token
→ Spring Security verifica se a rota é permitida
→ ArticleController executa a ação
→ Retorna 200 OK
```

### Estrutura de pastas do repositório

```
gb-logs/
├── backend/                        ← Java/Spring Boot
│   ├── src/main/java/dev/gblogs/
│   │   ├── article/                ← feature: artigos
│   │   │   ├── Article.java
│   │   │   ├── ArticleController.java
│   │   │   ├── ArticleService.java
│   │   │   ├── ArticleRepository.java
│   │   │   └── dto/
│   │   │       ├── ArticleRequest.java
│   │   │       └── ArticleResponse.java
│   │   ├── auth/                   ← feature: autenticação
│   │   │   ├── AuthController.java
│   │   │   ├── JwtService.java
│   │   │   └── JwtAuthFilter.java
│   │   ├── author/                 ← feature: autores
│   │   │   └── Author.java
│   │   └── config/                 ← configurações globais
│   │       ├── SecurityConfig.java
│   │       └── CorsConfig.java
│   ├── src/main/resources/
│   │   ├── db/migration/           ← scripts SQL do Flyway
│   │   │   ├── V1__create_authors.sql
│   │   │   ├── V2__create_articles.sql
│   │   │   ├── V3__create_tags.sql
│   │   │   └── V4__seed_data.sql
│   │   └── application.yml
│   ├── Dockerfile
│   └── pom.xml
│
├── frontend/                       ← React/TypeScript
│   ├── src/
│   │   ├── components/             ← componentes reutilizáveis
│   │   │   ├── Header.tsx
│   │   │   ├── ArticleCard.tsx
│   │   │   ├── TagFilter.tsx
│   │   │   └── CodeBlock.tsx
│   │   ├── pages/                  ← páginas da aplicação
│   │   │   ├── Home.tsx
│   │   │   ├── ArticleDetail.tsx
│   │   │   ├── About.tsx
│   │   │   ├── Login.tsx
│   │   │   └── admin/
│   │   │       ├── Dashboard.tsx
│   │   │       └── ArticleForm.tsx
│   │   ├── context/
│   │   │   └── AuthContext.tsx
│   │   ├── services/
│   │   │   └── api.ts              ← instância Axios + interceptor
│   │   └── types/
│   │       ├── Article.ts
│   │       ├── Author.ts
│   │       └── Tag.ts
│   ├── .env.example
│   └── package.json
│
├── .github/
│   └── workflows/
│       ├── backend-ci.yml
│       └── frontend-ci.yml
│
├── docker-compose.yml              ← sobe backend + postgres local
└── README.md
```

---

## Modelo de Dados

### Diagrama ER

```
┌──────────────┐       ┌──────────────────────────┐
│   authors    │       │         articles          │
├──────────────┤       ├──────────────────────────┤
│ id (PK)      │──┐    │ id (PK)                   │
│ name         │  └───▶│ author_id (FK)            │
│ email        │       │ title                     │
│ password_hash│       │ slug (UNIQUE)             │
│ role         │       │ summary                   │
│ avatar_url   │       │ content (TEXT)            │
│ bio          │       │ cover_image_url           │
│ created_at   │       │ status (DRAFT/PUBLISHED)  │
└──────────────┘       │ reading_time_minutes      │
                       │ created_at                │
                       │ updated_at                │        ┌──────────┐
                       │ published_at              │        │   tags   │
                       └──────────────┬────────────┘        ├──────────┤
                                      │                     │ id (PK)  │
                              ┌───────────────┐             │ name     │
                              │ article_tags  │────────────▶│ slug     │
                              ├───────────────┤             └──────────┘
                              │ article_id FK │
                              │ tag_id FK     │
                              └───────────────┘
```

### Scripts SQL (Flyway — ordem obrigatória)

```sql
-- V1__create_authors.sql
CREATE TABLE authors (
  id            BIGSERIAL    PRIMARY KEY,
  name          VARCHAR(100) NOT NULL,
  email         VARCHAR(255) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  role          VARCHAR(20)  NOT NULL DEFAULT 'AUTHOR',
  avatar_url    TEXT,
  bio           TEXT,
  created_at    TIMESTAMP    NOT NULL DEFAULT NOW()
);

-- V2__create_articles.sql
CREATE TABLE articles (
  id                   BIGSERIAL    PRIMARY KEY,
  author_id            BIGINT       REFERENCES authors(id),
  title                VARCHAR(255) NOT NULL,
  slug                 VARCHAR(255) NOT NULL UNIQUE,
  summary              TEXT,
  content              TEXT         NOT NULL,
  cover_image_url      TEXT,
  status               VARCHAR(20)  NOT NULL DEFAULT 'DRAFT',
  reading_time_minutes INTEGER,
  created_at           TIMESTAMP    NOT NULL DEFAULT NOW(),
  updated_at           TIMESTAMP    NOT NULL DEFAULT NOW(),
  published_at         TIMESTAMP
);

-- V3__create_tags.sql
CREATE TABLE tags (
  id   BIGSERIAL   PRIMARY KEY,
  name VARCHAR(50) NOT NULL UNIQUE,
  slug VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE article_tags (
  article_id BIGINT REFERENCES articles(id) ON DELETE CASCADE,
  tag_id     BIGINT REFERENCES tags(id)     ON DELETE CASCADE,
  PRIMARY KEY (article_id, tag_id)
);

-- V4__seed_data.sql
INSERT INTO tags (name, slug) VALUES
  ('Backend',       'backend'),
  ('Frontend',      'frontend'),
  ('Banco de Dados','banco-de-dados'),
  ('Ambiente',      'ambiente'),
  ('Segurança',     'seguranca'),
  ('Arquitetura',   'arquitetura'),
  ('Fundamentos',   'fundamentos'),
  ('Dicas',         'dicas');

-- SENHAS: gerar o hash BCrypt antes e substituir aqui
-- Ver task T04 para instrução de como gerar o hash
INSERT INTO authors (name, email, password_hash, role) VALUES
  ('Gabriel', 'gabriel@gblogs.dev', '$2a$12$HASH_GABRIEL_AQUI', 'ADMIN'),
  ('Breno',   'breno@gblogs.dev',   '$2a$12$HASH_BRENO_AQUI',   'ADMIN');
```

---

## Contrato da API

> **Local:** `http://localhost:8080`
> **Produção:** `https://api-gblogs.onrender.com`

### Públicos (sem autenticação)

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/articles` | Lista artigos publicados. Query: `?tag=backend` |
| `GET` | `/api/articles/:slug` | Detalhe de um artigo publicado |
| `GET` | `/api/tags` | Lista todas as tags |

### Autenticação

| Método | Rota | Body |
|---|---|---|
| `POST` | `/api/auth/login` | `{ "email": "", "password": "" }` → `{ "token": "..." }` |

### Admin (requer `Authorization: Bearer <token>`)

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/admin/articles` | Lista todos (rascunhos + publicados) |
| `POST` | `/api/admin/articles` | Cria artigo |
| `PUT` | `/api/admin/articles/:id` | Atualiza artigo |
| `DELETE` | `/api/admin/articles/:id` | Exclui artigo |
| `PATCH` | `/api/admin/articles/:id/publish` | DRAFT → PUBLISHED |
| `PATCH` | `/api/admin/articles/:id/unpublish` | PUBLISHED → DRAFT |

### Exemplo de resposta — GET /api/articles

```json
{
  "content": [
    {
      "id": 1,
      "title": "Docker na prática",
      "slug": "docker-na-pratica",
      "summary": "Como containerizamos nossa API Spring Boot.",
      "coverImageUrl": "https://...",
      "readingTimeMinutes": 7,
      "publishedAt": "2026-06-20T14:30:00Z",
      "author": {
        "name": "Gabriel",
        "avatarUrl": "https://..."
      },
      "tags": ["Ambiente", "Backend"]
    }
  ],
  "totalElements": 6,
  "totalPages": 1,
  "number": 0
}
```

---

---

# SPRINT 1 — Guia Detalhado (20 dias)

**Período:** 16 de junho – 5 de julho de 2026
**Ritmo:** 1h30 por dia, por pessoa
**Total:** ~30h Gabriel + ~30h Breno = 60h de equipe
**Meta:** Blog funcionando em produção, com login, CRUD, Docker e CI no ar.

## Visão geral das tasks

| Task | Nome | Dias | Tipo |
|---|---|---|---|
| T01 | Setup do Repositório e Ambiente | 1–2 | Juntos |
| T02 | Contrato da API | 2 | Juntos |
| T03 | Scaffold Backend + Frontend | 3 | Paralelo |
| T04 | Banco de Dados e Migrations | 3–4 | Paralelo |
| T05 | CRUD de Artigos — Backend | 4–8 | Paralelo |
| T06 | Interface Pública — Frontend | 4–8 | Paralelo |
| T07 | Autenticação — Backend | 9–11 | Paralelo |
| T08 | Autenticação — Frontend | 11–12 | Paralelo |
| T09 | Integração e Debugging | 12–13 | Juntos |
| T10 | Painel Admin Completo | 13–14 | Paralelo |
| T11 | Docker + Deploy | 14–17 | Paralelo |
| T12 | CI/CD + Conteúdo + Finalização | 18–20 | Paralelo + Juntos |

---

## T01 — Setup do Repositório e Ambiente

> ⏱ **Duração:** Dias 1–2 · **Tipo:** Juntos (façam em call)

### 📚 Antes de começar — o que estudar

Antes de abrir o terminal, revisem esses pontos. Se qualquer um não souber algo, estudem juntos:

**Git e GitHub:**
- [ ] O que é um repositório? O que é um branch?
- [ ] Diferença entre `git add`, `git commit` e `git push`
- [ ] O que é um Pull Request? Por que usamos mesmo sendo só dois?
- [ ] 📺 [Vídeo PT-BR: Git e GitHub para iniciantes — Attekita Dev](https://www.youtube.com/watch?v=xEKo29OWILE)

**Conventional Commits (padrão de mensagem de commit):**
- [ ] O que significa `feat:`, `fix:`, `chore:`, `docs:`?
- [ ] 📄 [Conventional Commits em 5 minutos](https://www.conventionalcommits.org/pt-br/)

**GitHub Projects (Kanban):**
- [ ] O que é um board Kanban? Como criar cards e mover entre colunas?

### 🎯 O que vamos construir nesta task

Ao final da T01, vocês terão:
- Repositório `gb-logs` no GitHub, com branch `main` protegida
- Kanban com as issues desta sprint criadas
- Ambiente local de cada um funcionando (Java, Docker, Node.js)
- Arquivo `docker-compose.yml` que sobe o PostgreSQL localmente
- Primeiro commit no repositório

### 👥 Como dividir

**🤝 Juntos (façam ao mesmo tempo, em call):**

1. Um de vocês cria o repositório `gb-logs` no GitHub
   - Marcar como **Public**
   - Adicionar `README.md` inicial
   - Adicionar o outro como collaborator: `Settings → Collaborators → Add people`

2. Configurar branch protection na `main`:
   - `Settings → Branches → Add branch protection rule`
   - Branch name pattern: `main`
   - Marcar: `Require a pull request before merging`
   - Marcar: `Require approvals: 1`
   - Isso força vocês a sempre revisar o código um do outro antes de subir

3. Criar GitHub Project (Kanban):
   - Aba `Projects → New Project → Board`
   - Nome: `GB Logs — Sprint 1`
   - Colunas: `Backlog`, `Em Progresso`, `Em Revisão`, `Concluído`
   - Criar uma issue para cada task da sprint (T01 a T12) e colocar no Backlog

4. Criar o arquivo `docker-compose.yml` na raiz do repositório:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16
    container_name: gblogs-db
    environment:
      POSTGRES_DB: gblogs
      POSTGRES_USER: gblogs_user
      POSTGRES_PASSWORD: gblogs_pass
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  adminer:
    image: adminer
    container_name: gblogs-adminer
    ports:
      - "8081:8080"
    depends_on:
      - postgres

volumes:
  postgres_data:
```

> 💡 **O que é isso?**
> O `docker-compose.yml` descreve dois serviços: o banco de dados (PostgreSQL)
> e o Adminer (interface visual para ver o banco no browser).
> Com um comando, os dois sobem juntos.

5. Fazer `git push` desse arquivo e abrir o primeiro Pull Request:
   - Branch: `chore/setup-inicial`
   - Um faz o push, o outro revisa e aprova
   - Merge na `main`

---

**🔵 Gabriel — mini-tasks individuais:**

Instalar e verificar as ferramentas de backend:

```bash
# Verificar se já tem instalado:
java -version    # deve mostrar Java 21
mvn -version     # deve mostrar Maven 3.x
docker -version  # deve mostrar Docker
```

Se não tiver: baixar JDK 21 em [adoptium.net](https://adoptium.net),
Maven em [maven.apache.org](https://maven.apache.org/download.cgi),
Docker Desktop em [docker.com](https://www.docker.com/products/docker-desktop/).

Depois de instalar:
- Rodar `docker compose up -d` na raiz do projeto
- Abrir `http://localhost:8081` e logar com: servidor `postgres`, usuário `gblogs_user`, senha `gblogs_pass`
- Confirmar que o banco `gblogs` existe
- Instalar IntelliJ IDEA Community Edition (ou usar o que já tiver)

---

**🟣 Breno — mini-tasks individuais:**

Instalar e verificar as ferramentas de frontend:

```bash
# Verificar:
node -version    # deve mostrar v20+
npm -version     # deve mostrar 10+
```

Se não tiver: baixar Node.js LTS em [nodejs.org](https://nodejs.org).

- Instalar VS Code em [code.visualstudio.com](https://code.visualstudio.com)
- Instalar extensões no VS Code:
  - `ESLint`
  - `Prettier - Code formatter`
  - `Tailwind CSS IntelliSense`
  - `TypeScript Error Translator`
- Instalar [Insomnia](https://insomnia.rest) ou [Postman](https://www.postman.com) — será usado para testar a API

---

### ✅ Checklist de conclusão da T01

```
[ ] Repositório gb-logs criado e público no GitHub
[ ] Os dois são collaborators do repositório
[ ] Branch main tem proteção (PR obrigatório + 1 approval)
[ ] GitHub Project criado com colunas e issues para T01–T12
[ ] docker-compose.yml commitado na main (via PR)
[ ] Gabriel: java, mvn e docker funcionando no terminal
[ ] Gabriel: docker compose up -d sobe o banco sem erro
[ ] Gabriel: Adminer acessível em localhost:8081
[ ] Breno: node e npm funcionando no terminal
[ ] Breno: VS Code com extensões instaladas
[ ] Breno: Insomnia ou Postman instalado
```

---

## T02 — Contrato da API

> ⏱ **Duração:** Dia 2 · **Tipo:** Juntos (decisão conjunta, não pule)

### 📚 Antes de começar — o que estudar

**O que é uma API REST:**
- [ ] O que significa REST? O que são recursos?
- [ ] O que são HTTP verbs? (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)
- [ ] O que são status codes? (`200`, `201`, `400`, `401`, `403`, `404`, `500`)
- [ ] O que é JSON e por que usamos?
- [ ] 📺 [Vídeo PT-BR: O que é API REST? — Filipe Deschamps](https://www.youtube.com/watch?v=ghTrp1x_1As)

### 🎯 O que vamos construir nesta task

Uma definição escrita e acordada entre vocês de todos os endpoints da API —
antes de escrever qualquer código. Isso é fundamental porque Gabriel vai
construir o backend e Breno vai consumir essa API no frontend.
Se não combinarem antes, as peças não vão se encaixar.

### 👥 Como dividir

**🤝 Juntos — façam isso em call, os dois precisam entender:**

Revisem juntos o [Contrato da API](#contrato-da-api) que está neste documento.
Para cada endpoint, discutam:

1. O que o frontend vai precisar enviar? (body, params, headers)
2. O que o backend vai retornar? (campos do JSON)
3. Quando retorna 200, 201, 400, 401, 404?

Criem um arquivo `API_CONTRACT.md` no repositório com essa documentação.
Esse arquivo vai ser a "fonte da verdade" durante o desenvolvimento.

> 💡 **Por que fazer isso juntos?**
> Se Gabriel construir a API retornando `{ "articleTitle": "..." }` e
> Breno escrever código esperando `{ "title": "..." }`, vão perder
> horas de integração. Definindo antes, cada um trabalha com segurança.

### ✅ Checklist de conclusão da T02

```
[ ] Os dois entendem o que cada endpoint faz
[ ] Os dois sabem o formato exato do JSON de cada resposta
[ ] API_CONTRACT.md criado e commitado na main (via PR)
[ ] Os dois sabem quais endpoints precisam de autenticação
```

---

## T03 — Scaffold Backend + Scaffold Frontend

> ⏱ **Duração:** Dia 3 · **Tipo:** Paralelo (cada um no seu)

### 📚 Antes de começar — o que estudar

**Gabriel — Spring Boot:**
- [ ] O que é um framework? Por que usar Spring Boot em vez de Java puro?
- [ ] O que faz `@SpringBootApplication`?
- [ ] O que é Maven e o que é `pom.xml`?
- [ ] 📺 [Vídeo PT-BR: Spring Boot em 1 hora — DevSuperior](https://www.youtube.com/watch?v=OHn1jLHGptw)

**Breno — React + TypeScript + Vite:**
- [ ] O que é um componente React? O que são props?
- [ ] O que é TypeScript e por que ele ajuda?
- [ ] O que é Vite e como ele substitui o CRA (Create React App)?
- [ ] 📺 [Vídeo PT-BR: React + TypeScript do zero — Rocketseat](https://www.youtube.com/watch?v=1bEbBkWc4-I)

### 🎯 O que vamos construir nesta task

Ao final, vocês terão dois projetos rodando localmente:
- Backend: Spring Boot respondendo `Hello World` na porta 8080
- Frontend: React + TypeScript rodando na porta 5173

### 👥 Como dividir

**🔵 Gabriel — criar o projeto Spring Boot:**

1. Acesse [start.spring.io](https://start.spring.io)

2. Configure assim:
   - Project: **Maven**
   - Language: **Java**
   - Spring Boot: **3.3.x** (versão estável mais recente)
   - Group: `dev.gblogs`
   - Artifact: `backend`
   - Packaging: **Jar**
   - Java: **21**

3. Dependências para adicionar:
   - `Spring Web`
   - `Spring Data JPA`
   - `Spring Security`
   - `PostgreSQL Driver`
   - `Flyway Migration`
   - `Lombok`
   - `Validation`
   - `Spring Boot DevTools`

4. Clique em **Generate**, descompacte e mova para `gb-logs/backend/`

5. Edite `src/main/resources/application.yml` (renomeie o `.properties` para `.yml`):

```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5432/gblogs}
    username: ${DB_USER:gblogs_user}
    password: ${DB_PASS:gblogs_pass}
  jpa:
    hibernate:
      ddl-auto: validate        # Flyway cuida do schema, não o Hibernate
    show-sql: true
  flyway:
    enabled: true
    locations: classpath:db/migration

server:
  port: 8080
```

> 💡 **O que é `${DB_URL:jdbc:...}`?**
> É uma variável de ambiente com valor padrão. Se a variável `DB_URL`
> existir no sistema, usa ela. Se não existir, usa o valor depois dos `:`.
> Em produção, definiremos a variável com o banco de verdade.

6. Criar um controller de teste em `src/main/java/dev/gblogs/`:

```java
// arquivo: src/main/java/dev/gblogs/HelloController.java
package dev.gblogs;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/api/hello")
    public String hello() {
        return "GB Logs API funcionando!";
    }
}
```

7. Rodar com `./mvnw spring-boot:run` e verificar `http://localhost:8080/api/hello`

8. Commitar tudo na branch `feat/backend-scaffold` e abrir PR

---

**🟣 Breno — criar o projeto React + TypeScript:**

1. Na pasta `gb-logs/`, rodar:

```bash
npm create vite@latest frontend -- --template react-ts
cd frontend
npm install
```

2. Instalar as dependências do projeto:

```bash
npm install react-router-dom axios react-markdown
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

3. Configurar Tailwind — editar `tailwind.config.js`:

```js
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        'bg-primary':   '#0A0E1A',
        'bg-surface':   '#111827',
        'bg-border':    '#1E293B',
        'accent-cyan':  '#22D3EE',
        'accent-blue':  '#3B82F6',
        'text-primary': '#F1F5F9',
        'text-secondary': '#94A3B8',
        'code-bg':      '#0F172A',
      },
      fontFamily: {
        mono: ['"JetBrains Mono"', 'monospace'],
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
    },
  },
  plugins: [],
}
```

4. Editar `src/index.css`:

```css
@import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600;700&family=Inter:wght@400;500;600;700&display=swap');

@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  background-color: #0A0E1A;
  color: #F1F5F9;
  font-family: 'Inter', system-ui, sans-serif;
}
```

5. Criar arquivo `.env.example` na pasta `frontend/`:

```
VITE_API_URL=http://localhost:8080
```

6. Criar arquivo `.env` (mesma coisa — não commitar, já está no `.gitignore`)

7. Rodar `npm run dev` e verificar `http://localhost:5173`

8. Commitar tudo na branch `feat/frontend-scaffold` e abrir PR

---

**🤝 Revisão cruzada:**
- Gabriel: revisa o PR do Breno (confere se Tailwind está configurado, se roda sem erro)
- Breno: revisa o PR do Gabriel (confere se o `/api/hello` responde, se application.yml faz sentido)
- Os dois aprovam e fazem merge

### ✅ Checklist de conclusão da T03

```
[ ] Backend: localhost:8080/api/hello retorna a mensagem
[ ] Frontend: localhost:5173 abre sem erro
[ ] Tailwind configurado com as cores do GB Logs
[ ] Fontes JetBrains Mono e Inter carregando
[ ] .env.example commitado, .env no .gitignore
[ ] Dois PRs revisados e mergeados na main
```

---

## T04 — Banco de Dados e Migrations

> ⏱ **Duração:** Dias 3–4 · **Tipo:** Gabriel implementa, Breno acompanha e entende

### 📚 Antes de começar — o que estudar

**Os dois:**
- [ ] O que é um banco de dados relacional?
- [ ] O que são tabelas, colunas, chaves primárias e estrangeiras (FK)?
- [ ] O que são migrations e por que não deixamos o Hibernate criar o schema?
- [ ] 📺 [Vídeo PT-BR: Banco de dados relacional — Curso em Vídeo](https://www.youtube.com/watch?v=Ofktsne-utM)

**Gabriel — JPA e Flyway:**
- [ ] O que é JPA/Hibernate? O que é um ORM?
- [ ] O que são `@Entity`, `@Id`, `@Column`, `@ManyToOne`?
- [ ] 📺 [Vídeo PT-BR: JPA e Hibernate — DevSuperior](https://www.youtube.com/watch?v=rM4LkCE7RRs)
- [ ] 📄 [Documentação Flyway: Getting Started](https://documentation.red-gate.com/fd/quickstart-how-flyway-works-184127223.html)

### 🎯 O que vamos construir nesta task

As entidades Java que representam o banco de dados e os scripts SQL
que criam as tabelas automaticamente via Flyway quando o backend sobe.

### 👥 Como dividir

**🔵 Gabriel — implementar as entidades e migrations:**

1. Criar a pasta `src/main/resources/db/migration/`

2. Criar os scripts SQL conforme o [Modelo de Dados](#modelo-de-dados) deste documento
   (V1, V2, V3, V4 — na ordem correta)

3. Criar a entidade `Author.java`:

```java
package dev.gblogs.author;

import jakarta.persistence.*;
import lombok.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "authors")
@Getter @Setter @Builder @NoArgsConstructor @AllArgsConstructor
public class Author {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(name = "password_hash", nullable = false)
    private String passwordHash;

    @Column(nullable = false)
    private String role;          // "ADMIN" ou "AUTHOR"

    @Column(name = "avatar_url")
    private String avatarUrl;

    private String bio;

    @Column(name = "created_at")
    private LocalDateTime createdAt;
}
```

4. Criar a entidade `Article.java` (vocês fazem juntos — Gabriel digita, Breno acompanha e faz perguntas)

5. Gerar o hash BCrypt das senhas para o seed:

```java
// Criar uma classe temporária Main ou um teste:
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;

public class GenerateHash {
    public static void main(String[] args) {
        BCryptPasswordEncoder encoder = new BCryptPasswordEncoder(12);
        System.out.println(encoder.encode("senha_do_gabriel"));
        System.out.println(encoder.encode("senha_do_breno"));
    }
}
```

Copiar os hashes gerados para o `V4__seed_data.sql`.

> ⚠️ **NUNCA commitar senhas reais.** Usem uma senha de desenvolvimento
> agora e mudem antes de ir para produção.

6. Subir o backend — o Flyway roda os scripts automaticamente.
   Verificar no Adminer (localhost:8081) se as tabelas foram criadas.

---

**🟣 Breno — acompanhar e entender:**

Enquanto Gabriel implementa, Breno deve:

1. Abrir o Adminer (localhost:8081) e explorar o banco depois que Gabriel subir
2. Ler cada script SQL e entender o que cada coluna significa
3. Fazer perguntas: "Por que essa coluna é TEXT e não VARCHAR?"
4. Abrir a documentação do Flyway e ler como ele numera as versões
5. Criar o arquivo `src/types/Article.ts` no frontend com os tipos TypeScript
   que espelham a estrutura da tabela:

```typescript
// src/types/Article.ts
export interface Author {
  id: number;
  name: string;
  avatarUrl: string | null;
  bio: string | null;
}

export interface Tag {
  id: number;
  name: string;
  slug: string;
}

export interface Article {
  id: number;
  title: string;
  slug: string;
  summary: string | null;
  content: string;
  coverImageUrl: string | null;
  status: 'DRAFT' | 'PUBLISHED';
  readingTimeMinutes: number | null;
  publishedAt: string | null;
  createdAt: string;
  author: Author;
  tags: Tag[];
}

// Versão resumida para listagem (sem o content completo)
export interface ArticlePreview extends Omit<Article, 'content'> {}
```

> 💡 **Por que criar os tipos agora?**
> TypeScript vai garantir que quando Breno usar os dados da API no frontend,
> vai saber exatamente quais campos existem e qual o tipo de cada um.
> Erros aparecem no editor, não em produção.

### ✅ Checklist de conclusão da T04

```
[ ] Migrations V1, V2, V3, V4 criadas na pasta correta
[ ] Backend sobe sem erro e Flyway executa as migrations
[ ] Tabelas authors, articles, tags, article_tags existem no banco
[ ] Autores Gabriel e Breno existem na tabela (com hash BCrypt)
[ ] Tags iniciais existem na tabela
[ ] Breno: tipos TypeScript criados em src/types/
[ ] Verificado no Adminer que está tudo correto
[ ] PR revisado e mergeado
```

---

## T05 — CRUD de Artigos — Backend (API REST)

> ⏱ **Duração:** Dias 4–8 · **Tipo:** Gabriel implementa, Breno testa

### 📚 Antes de começar — o que estudar

**Gabriel:**
- [ ] O que é `@RestController` vs `@Controller`?
- [ ] O que fazem `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`?
- [ ] O que é um Repository no Spring Data JPA? O que é `JpaRepository`?
- [ ] O que é um Service e por que separamos Controller → Service → Repository?
- [ ] O que é um DTO e por que não devolvemos a entidade direto?
- [ ] 📺 [Vídeo PT-BR: CRUD Spring Boot completo — Fernanda Kipper](https://www.youtube.com/watch?v=tP6wtEaCnSI)

**Breno:**
- [ ] Como usar o Insomnia/Postman para testar uma API?
- [ ] O que é um endpoint? Como testar um GET vs POST?
- [ ] 📺 [Vídeo PT-BR: Como usar Postman — Programador BR](https://www.youtube.com/watch?v=op81bMbgZXs)

### 🎯 O que vamos construir nesta task

Uma API REST completa para artigos — sem autenticação ainda.
Breno vai conseguir criar, listar, editar e excluir artigos pelo Insomnia.

### 👥 Como dividir

**🔵 Gabriel — implementar camada a camada:**

Implementar nesta ordem (não pule):

**1. Repository:**
```java
// src/main/java/dev/gblogs/article/ArticleRepository.java
package dev.gblogs.article;

import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;
import java.util.Optional;

public interface ArticleRepository extends JpaRepository<Article, Long> {
    // Spring Data gera o SQL automaticamente pelo nome do método
    List<Article> findByStatusOrderByPublishedAtDesc(String status);
    Optional<Article> findBySlug(String slug);
}
```

**2. DTOs (objetos de transferência de dados):**

```java
// ArticleResponse.java — o que a API devolve
// ArticleRequest.java — o que a API recebe para criar/editar
// Usar record do Java 21 — mais limpo que classe com getters:

public record ArticleResponse(
    Long id,
    String title,
    String slug,
    String summary,
    String coverImageUrl,
    String status,
    Integer readingTimeMinutes,
    String publishedAt,
    AuthorResponse author,
    List<String> tags
) {}

public record ArticleRequest(
    @NotBlank String title,
    @NotBlank String content,
    String summary,
    String coverImageUrl,
    List<String> tagNames   // nomes das tags a associar
) {}
```

**3. Service:**

```java
// ArticleService.java — lógica de negócio
@Service
@RequiredArgsConstructor  // Lombok — gera o constructor com os campos final
public class ArticleService {

    private final ArticleRepository articleRepository;

    public List<ArticleResponse> findAllPublished() {
        return articleRepository
            .findByStatusOrderByPublishedAtDesc("PUBLISHED")
            .stream()
            .map(this::toResponse)
            .toList();
    }

    public ArticleResponse findBySlug(String slug) {
        Article article = articleRepository
            .findBySlug(slug)
            .orElseThrow(() -> new ResponseStatusException(
                HttpStatus.NOT_FOUND, "Artigo não encontrado"
            ));
        return toResponse(article);
    }

    // Criar, editar, excluir, publicar, despublicar...
    // (Gabriel implementa cada método com base no contrato da API)

    private ArticleResponse toResponse(Article article) {
        // mapeia entidade → DTO de resposta
    }
}
```

**4. Controller:**

```java
@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
public class ArticleController {

    private final ArticleService articleService;

    // PÚBLICOS
    @GetMapping("/articles")
    public List<ArticleResponse> listPublished() {
        return articleService.findAllPublished();
    }

    @GetMapping("/articles/{slug}")
    public ArticleResponse getBySlug(@PathVariable String slug) {
        return articleService.findBySlug(slug);
    }

    // ADMIN (sem segurança ainda — vem na T07)
    @GetMapping("/admin/articles")
    public List<ArticleResponse> listAll() { ... }

    @PostMapping("/admin/articles")
    @ResponseStatus(HttpStatus.CREATED)
    public ArticleResponse create(@Valid @RequestBody ArticleRequest request) { ... }

    @PutMapping("/admin/articles/{id}")
    public ArticleResponse update(@PathVariable Long id,
                                  @Valid @RequestBody ArticleRequest request) { ... }

    @DeleteMapping("/admin/articles/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) { ... }

    @PatchMapping("/admin/articles/{id}/publish")
    public ArticleResponse publish(@PathVariable Long id) { ... }

    @PatchMapping("/admin/articles/{id}/unpublish")
    public ArticleResponse unpublish(@PathVariable Long id) { ... }
}
```

> 💡 **Dica de slug automático:**
> Quando criar um artigo, o slug é gerado automaticamente a partir do título:
> `"Docker na prática"` → `"docker-na-pratica"`
>
> ```java
> private String generateSlug(String title) {
>     return title.toLowerCase()
>         .replaceAll("[^a-z0-9\\s-]", "")
>         .replaceAll("\\s+", "-")
>         .trim();
> }
> ```

---

**🟣 Breno — criar um artigo de teste e testar todos os endpoints:**

Com a API rodando (Gabriel sobe), Breno vai:

1. Abrir o Insomnia e criar uma coleção `GB Logs API`
2. Testar cada endpoint na ordem:

```
GET  http://localhost:8080/api/articles           → deve retornar []
POST http://localhost:8080/api/admin/articles     → cria um artigo
GET  http://localhost:8080/api/articles           → deve retornar o artigo criado
GET  http://localhost:8080/api/articles/meu-slug  → detalhe do artigo
PUT  http://localhost:8080/api/admin/articles/1   → edita o artigo
PATCH http://localhost:8080/api/admin/articles/1/publish → publica
DELETE http://localhost:8080/api/admin/articles/1        → exclui
```

3. Para cada resposta, verificar:
   - O status code está correto? (200, 201, 404...)
   - O JSON retornado tem os campos que o frontend vai precisar?
   - Conferir com o `API_CONTRACT.md`

4. Reportar qualquer discrepância para Gabriel via PR comment ou message

> 💡 **Isso é trabalho real de engenharia:** ter alguém testando a API
> enquanto ela é desenvolvida é como funciona em times profissionais.
> O Breno está atuando como QA (Quality Assurance) aqui.

### ✅ Checklist de conclusão da T05

```
[ ] GET /api/articles retorna lista de artigos publicados
[ ] GET /api/articles/:slug retorna 404 para slug inválido
[ ] POST /api/admin/articles cria artigo com slug automático
[ ] PUT /api/admin/articles/:id atualiza o artigo
[ ] DELETE /api/admin/articles/:id exclui e retorna 204
[ ] PATCH .../publish muda status para PUBLISHED
[ ] PATCH .../unpublish muda status para DRAFT
[ ] Tags são retornadas corretamente no JSON
[ ] Breno testou todos os endpoints no Insomnia com sucesso
[ ] PR revisado e mergeado
```

---

## T06 — Interface Pública — Frontend

> ⏱ **Duração:** Dias 4–8 · **Tipo:** Breno implementa, Gabriel revisa

### 📚 Antes de começar — o que estudar

**Breno:**
- [ ] React: `useState`, `useEffect`, componentes funcionais, props
- [ ] TypeScript: interfaces, tipos, generics básicos
- [ ] React Router v6: `<Routes>`, `<Route>`, `<Link>`, `useParams`
- [ ] Tailwind: como usar classes utilitárias? Diferença de flex e grid?
- [ ] 📺 [Vídeo PT-BR: React Router v6 — Mateus Müller](https://www.youtube.com/watch?v=2PEd8oHqCxs)
- [ ] 📄 [Tailwind CSS: Core Concepts](https://tailwindcss.com/docs/utility-first)

**Gabriel:**
- [ ] O que é uma SPA (Single Page Application)?
- [ ] O que é o DOM? Como React atualiza a tela?

### 🎯 O que vamos construir nesta task

As páginas públicas do blog (Home e detalhe do artigo) com dados mockados.
Breno constrói a interface sem precisar do backend pronto.

### 👥 Como dividir

**🟣 Breno — implementar as páginas:**

**1. Configurar React Router:**

```tsx
// src/main.tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

<BrowserRouter>
  <Routes>
    <Route path="/" element={<Home />} />
    <Route path="/articles/:slug" element={<ArticleDetail />} />
    <Route path="/about" element={<About />} />
    <Route path="/login" element={<Login />} />
    <Route path="/admin" element={<PrivateRoute><Dashboard /></PrivateRoute>} />
    <Route path="/admin/articles/new" element={<PrivateRoute><ArticleForm /></PrivateRoute>} />
    <Route path="/admin/articles/:id/edit" element={<PrivateRoute><ArticleForm /></PrivateRoute>} />
  </Routes>
</BrowserRouter>
```

**2. Criar dados mockados para desenvolvimento:**

```typescript
// src/mocks/articles.ts
import { ArticlePreview } from '../types/Article';

export const MOCK_ARTICLES: ArticlePreview[] = [
  {
    id: 1,
    title: "Docker na prática: containerizando nossa API Spring Boot",
    slug: "docker-na-pratica",
    summary: "Como criamos o Dockerfile multi-stage e o que aprendemos.",
    coverImageUrl: "https://images.unsplash.com/photo-1605745341112-85968b19335b",
    status: 'PUBLISHED',
    readingTimeMinutes: 7,
    publishedAt: "2026-06-20T14:30:00Z",
    createdAt: "2026-06-20T10:00:00Z",
    author: { id: 1, name: "Gabriel", avatarUrl: null, bio: null },
    tags: [{ id: 1, name: "Ambiente", slug: "ambiente" }, { id: 2, name: "Backend", slug: "backend" }]
  },
  // adicionar mais 4-5 artigos mockados
];
```

**3. Componente `ArticleCard`:**

```tsx
// src/components/ArticleCard.tsx
import { ArticlePreview } from '../types/Article';
import { Link } from 'react-router-dom';

interface Props {
  article: ArticlePreview;
}

export function ArticleCard({ article }: Props) {
  return (
    <Link to={`/articles/${article.slug}`}>
      <div className="bg-bg-surface border border-bg-border rounded-xl p-6
                      hover:border-accent-cyan transition-all duration-200
                      hover:-translate-y-1">

        {/* Tags */}
        <div className="flex gap-2 mb-3">
          {article.tags.map(tag => (
            <span key={tag.id}
                  className="text-xs font-semibold text-accent-cyan
                             bg-bg-border rounded-full px-3 py-1">
              {tag.name}
            </span>
          ))}
        </div>

        {/* Título */}
        <h3 className="font-mono font-semibold text-text-primary
                       text-sm leading-relaxed mb-2">
          {article.title}
        </h3>

        {/* Sumário */}
        <p className="text-text-secondary text-xs leading-relaxed mb-4">
          {article.summary}
        </p>

        {/* Rodapé do card */}
        <div className="flex items-center justify-between">
          <div className="flex items-center gap-2">
            <div className="w-6 h-6 rounded-full bg-accent-cyan
                            flex items-center justify-center
                            text-bg-primary text-xs font-bold">
              {article.author.name[0]}
            </div>
            <span className="text-xs text-text-secondary">{article.author.name}</span>
          </div>
          <span className="text-xs text-text-secondary">
            {article.readingTimeMinutes} min
          </span>
        </div>
      </div>
    </Link>
  );
}
```

**4. Página `Home`:**
- Hero com gradiente, tagline, tech badges
- Filtro de tags (horizontal, pílulas clicáveis)
- Grid de ArticleCards (3 colunas no desktop, 1 no mobile)
- Usando `MOCK_ARTICLES` por enquanto

**5. Página `ArticleDetail`:**
- Buscar o artigo pelo slug (no mock, filtrar por slug)
- Mostrar: tags, título, autor, data, tempo de leitura
- Renderizar o `content` com `react-markdown`

```tsx
import ReactMarkdown from 'react-markdown';

<ReactMarkdown
  components={{
    code: ({ children }) => (
      <code className="bg-code-bg text-accent-cyan px-2 py-0.5
                       rounded text-sm font-mono">
        {children}
      </code>
    ),
    pre: ({ children }) => (
      <pre className="bg-code-bg rounded-lg p-6 overflow-x-auto
                      text-text-primary text-sm font-mono my-4">
        {children}
      </pre>
    ),
  }}
>
  {article.content}
</ReactMarkdown>
```

---

**🔵 Gabriel — revisar e aprender:**

1. Abrir o frontend no browser e testar todas as páginas
2. Ler o código do Breno e fazer pelo menos 2 perguntas nos comentários do PR:
   - "Por que você usou `interface` aqui em vez de `type`?"
   - "O que é essa sintaxe `Omit<Article, 'content'>`?"
3. Verificar se os nomes de campos dos mocks batem com o que o backend vai retornar

### ✅ Checklist de conclusão da T06

```
[ ] Homepage exibe o hero corretamente
[ ] Filtro de tags filtra os artigos mockados
[ ] Cards de artigos com hover funcionando
[ ] Clicar em um card navega para a página de detalhe
[ ] Página de detalhe exibe o conteúdo Markdown renderizado
[ ] Página de detalhe tem código com estilo correto
[ ] Layout responsivo (funciona no mobile também)
[ ] Página About criada (pode ser simples por enquanto)
[ ] PR revisado e mergeado
```

---

## T07 — Autenticação — Backend (Spring Security + JWT)

> ⏱ **Duração:** Dias 9–11 · **Tipo:** Gabriel implementa, Breno entende

### 📚 Antes de começar — o que estudar

**Os dois precisam entender JWT antes de qualquer código:**
- [ ] O que é JWT (JSON Web Token)?
- [ ] Estrutura: `header.payload.signature` — o que tem em cada parte?
- [ ] Por que JWT é "stateless"? O que o servidor não precisa guardar?
- [ ] Qual a diferença entre autenticação e autorização?
- [ ] 📺 [Vídeo ENG (legendado): JWT explained — Web Dev Simplified](https://www.youtube.com/watch?v=7Q17ubqLfaM)
- [ ] 📄 [jwt.io — debugger interativo](https://jwt.io)

**Gabriel — Spring Security:**
- [ ] O que é um `Filter` no Java? Como ele intercepta requisições?
- [ ] O que é `SecurityFilterChain`?
- [ ] O que é `UserDetailsService`?
- [ ] 📺 [Vídeo PT-BR: Spring Security + JWT — Fernanda Kipper](https://www.youtube.com/watch?v=5w-YCcOjPD0)

### 🎯 O que vamos construir nesta task

O sistema de autenticação completo no backend:
- Login retorna um JWT
- Rotas `/api/admin/**` só funcionam com token válido no header
- Rotas `/api/**` (públicas) continuam sem autenticação

### 👥 Como dividir

**🔵 Gabriel — implementar a autenticação:**

Adicionar dependência no `pom.xml`:
```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.3</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
```

Implementar na ordem:

**1. `JwtService` — gera e valida tokens:**
```java
@Service
public class JwtService {

    @Value("${jwt.secret}")      // vem do application.yml
    private String secret;

    @Value("${jwt.expiration}")  // em milissegundos, ex: 86400000 (24h)
    private long expiration;

    public String generateToken(String email) {
        return Jwts.builder()
            .subject(email)
            .issuedAt(new Date())
            .expiration(new Date(System.currentTimeMillis() + expiration))
            .signWith(getKey())
            .compact();
    }

    public String extractEmail(String token) {
        return Jwts.parser().verifyWith(getKey()).build()
            .parseSignedClaims(token).getPayload().getSubject();
    }

    public boolean isTokenValid(String token) {
        try {
            Jwts.parser().verifyWith(getKey()).build().parseSignedClaims(token);
            return true;
        } catch (JwtException e) {
            return false;
        }
    }

    private SecretKey getKey() {
        return Keys.hmacShaKeyFor(Decoders.BASE64.decode(secret));
    }
}
```

Adicionar no `application.yml`:
```yaml
jwt:
  secret: ${JWT_SECRET:sua_chave_secreta_de_desenvolvimento_com_pelo_menos_256_bits}
  expiration: 86400000  # 24 horas em ms
```

**2. `JwtAuthFilter` — intercepta toda requisição:**
```java
@Component
@RequiredArgsConstructor
public class JwtAuthFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {

        String authHeader = request.getHeader("Authorization");

        // Se não tem Authorization ou não começa com "Bearer ", passa adiante
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            chain.doFilter(request, response);
            return;
        }

        String token = authHeader.substring(7); // Remove "Bearer "

        if (jwtService.isTokenValid(token)) {
            String email = jwtService.extractEmail(token);
            UserDetails userDetails = userDetailsService.loadUserByUsername(email);

            // Diz ao Spring Security que o usuário está autenticado
            UsernamePasswordAuthenticationToken auth =
                new UsernamePasswordAuthenticationToken(
                    userDetails, null, userDetails.getAuthorities()
                );
            auth.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
            SecurityContextHolder.getContext().setAuthentication(auth);
        }

        chain.doFilter(request, response);
    }
}
```

**3. `SecurityConfig` — define quais rotas precisam de autenticação:**
```java
@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final JwtAuthFilter jwtAuthFilter;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())         // JWT não precisa de CSRF
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()         // login: público
                .requestMatchers(HttpMethod.GET, "/api/articles/**").permitAll()  // leitura: pública
                .requestMatchers(HttpMethod.GET, "/api/tags").permitAll()
                .requestMatchers("/api/admin/**").authenticated()    // admin: protegido
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of(
            "http://localhost:5173",           // frontend local
            "https://gblogs.vercel.app"        // frontend em produção (adicionar depois)
        ));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);
        return source -> {
            UrlBasedCorsConfigurationSource s = new UrlBasedCorsConfigurationSource();
            s.registerCorsConfiguration("/**", config);
            return s.getCorsConfiguration(source);
        };
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }

    @Bean
    public AuthenticationManager authenticationManager(
        AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }
}
```

**4. `AuthController` — endpoint de login:**
```java
@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthenticationManager authManager;
    private final JwtService jwtService;

    @PostMapping("/login")
    public Map<String, String> login(@RequestBody LoginRequest request) {
        authManager.authenticate(
            new UsernamePasswordAuthenticationToken(request.email(), request.password())
        );
        // Se chegou aqui, email e senha estão corretos
        String token = jwtService.generateToken(request.email());
        return Map.of("token", token);
    }
}

public record LoginRequest(String email, String password) {}
```

---

**🟣 Breno — testar e entender:**

1. No Insomnia, testar o login:
```
POST http://localhost:8080/api/auth/login
Body (JSON):
{
  "email": "gabriel@gblogs.dev",
  "password": "sua_senha"
}
```

2. Copiar o token retornado e testar uma rota protegida:
```
GET http://localhost:8080/api/admin/articles
Header: Authorization: Bearer <token_copiado>
```
Deve funcionar. Sem o header, deve retornar 401 Unauthorized.

3. Ir em [jwt.io](https://jwt.io) e colar o token — ver o payload:
   - Quem é o `subject`?
   - Quando expira (`exp`)?
   - Quando foi gerado (`iat`)?

4. Anotar dúvidas no PR como comments — o processo de perguntar e explicar
   é parte do aprendizado dos dois.

### ✅ Checklist de conclusão da T07

```
[ ] POST /api/auth/login retorna token JWT com credenciais válidas
[ ] POST /api/auth/login retorna 401 com credenciais inválidas
[ ] GET /api/admin/articles sem token retorna 401
[ ] GET /api/admin/articles com token válido retorna os artigos
[ ] GET /api/articles (público) funciona SEM token
[ ] Token decodificado no jwt.io mostra o email e a expiração
[ ] PR revisado e mergeado
```

---

## T08 — Autenticação — Frontend (Context + Interceptor)

> ⏱ **Duração:** Dias 11–12 · **Tipo:** Breno implementa, Gabriel acompanha

### 📚 Antes de começar — o que estudar

**Breno:**
- [ ] O que é React Context? Quando usar vs props comuns?
- [ ] O que é `localStorage` e como guardar dados no browser?
- [ ] O que é um interceptor no Axios?
- [ ] 📺 [Vídeo PT-BR: React Context API — Matheus Battisti](https://www.youtube.com/watch?v=4KCBBzBuXN0)
- [ ] 📄 [Axios interceptors — documentação oficial](https://axios-http.com/docs/interceptors)

**Gabriel:**
- [ ] Como funciona localStorage? O que pode guardar lá?
- [ ] O que o frontend faz com o token depois de receber do backend?

### 🎯 O que vamos construir nesta task

O sistema de autenticação no frontend:
- `AuthContext`: estado global que guarda o token
- `api.ts`: instância Axios que anexa o token automaticamente
- Página de login funcional
- Rotas admin protegidas (redireciona para `/login` se não autenticado)

### 👥 Como dividir

**🟣 Breno — implementar:**

**1. Instância Axios com interceptor:**
```typescript
// src/services/api.ts
import axios from 'axios';

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:8080',
});

// Interceptor: antes de cada requisição, pega o token e coloca no header
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('gb_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Interceptor: se receber 401, limpa o token e redireciona para login
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('gb_token');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);
```

**2. AuthContext:**
```typescript
// src/context/AuthContext.tsx
import { createContext, useContext, useState, ReactNode } from 'react';
import { api } from '../services/api';

interface AuthContextType {
  isAuthenticated: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | null>(null);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [isAuthenticated, setIsAuthenticated] = useState(
    () => !!localStorage.getItem('gb_token')  // persiste entre reloads
  );

  async function login(email: string, password: string) {
    const response = await api.post('/api/auth/login', { email, password });
    const { token } = response.data;
    localStorage.setItem('gb_token', token);
    setIsAuthenticated(true);
  }

  function logout() {
    localStorage.removeItem('gb_token');
    setIsAuthenticated(false);
  }

  return (
    <AuthContext.Provider value={{ isAuthenticated, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth deve ser usado dentro de AuthProvider');
  return context;
}
```

**3. Página de Login:**
```tsx
// src/pages/Login.tsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

export function Login() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const { login } = useAuth();
  const navigate = useNavigate();

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setError('');
    try {
      await login(email, password);
      navigate('/admin');
    } catch {
      setError('E-mail ou senha incorretos');
    }
  }

  return (
    <div className="min-h-screen bg-bg-primary flex items-center justify-center">
      <div className="bg-bg-surface border border-bg-border rounded-2xl p-10 w-full max-w-sm">
        <h1 className="font-mono text-accent-cyan text-xl font-bold text-center mb-8">
          &gt; GB_
        </h1>
        <form onSubmit={handleSubmit} className="space-y-4">
          <input
            type="email"
            placeholder="E-mail"
            value={email}
            onChange={e => setEmail(e.target.value)}
            className="w-full bg-bg-primary border border-bg-border rounded-lg
                       px-4 py-3 text-text-primary placeholder-text-secondary
                       focus:outline-none focus:border-accent-cyan"
          />
          <input
            type="password"
            placeholder="Senha"
            value={password}
            onChange={e => setPassword(e.target.value)}
            className="w-full bg-bg-primary border border-bg-border rounded-lg
                       px-4 py-3 text-text-primary placeholder-text-secondary
                       focus:outline-none focus:border-accent-cyan"
          />
          {error && <p className="text-red-400 text-sm">{error}</p>}
          <button type="submit"
                  className="w-full bg-gradient-to-r from-accent-blue to-accent-cyan
                             text-bg-primary font-bold py-3 rounded-lg
                             hover:opacity-90 transition-opacity">
            Entrar
          </button>
        </form>
      </div>
    </div>
  );
}
```

**4. Componente `PrivateRoute`:**
```tsx
// src/components/PrivateRoute.tsx
import { Navigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

export function PrivateRoute({ children }: { children: React.ReactNode }) {
  const { isAuthenticated } = useAuth();
  return isAuthenticated ? <>{children}</> : <Navigate to="/login" replace />;
}
```

---

**🔵 Gabriel — revisar e testar:**
1. Verificar que o token está indo no header de cada requisição (pelo Network tab do browser)
2. Testar: fazer login → ir para `/admin` → funciona
3. Testar: sem fazer login → tentar acessar `/admin` → redireciona para `/login`
4. Testar: fazer logout → token some do localStorage

### ✅ Checklist de conclusão da T08

```
[ ] Login com credenciais corretas redireciona para /admin
[ ] Login com credenciais erradas mostra mensagem de erro
[ ] Token salvo no localStorage após login
[ ] Axios envia o header Authorization em toda requisição admin
[ ] /admin sem autenticação redireciona para /login
[ ] Logout limpa o token e volta para /login
[ ] PR revisado e mergeado
```

---

## T09 — Integração e Debugging

> ⏱ **Duração:** Dias 12–13 · **Tipo:** JUNTOS — esta task é de call obrigatória

### 📚 Antes de começar — o que estudar

**Os dois:**
- [ ] O que é CORS? Por que o browser bloqueia requisições entre origens diferentes?
- [ ] Como inspecionar requisições de rede no browser? (DevTools → Network)
- [ ] 📺 [Vídeo ENG: CORS in 100 seconds — Fireship](https://www.youtube.com/watch?v=4KHiSt0oLJ0)

### 🎯 O que fazer nesta task

Substituir todos os dados mockados do frontend por chamadas reais à API.
Esta é a task mais propensa a travar — CORS vai dar problema,
campos de JSON podem não bater, datas podem ter formato diferente.
Reserve um tempo extra e façam juntos.

### 👥 Como dividir

**🤝 Juntos — ordem de execução:**

1. Subir o backend (Gabriel) e o frontend (Breno) ao mesmo tempo

2. Substituir o mock na Home pelo dado real:
```typescript
// src/pages/Home.tsx
import { useEffect, useState } from 'react';
import { api } from '../services/api';
import { ArticlePreview } from '../types/Article';

export function Home() {
  const [articles, setArticles] = useState<ArticlePreview[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    api.get('/api/articles')
      .then(res => setArticles(res.data.content))  // paginado!
      .catch(err => console.error(err))
      .finally(() => setLoading(false));
  }, []);

  // ...
}
```

3. Abrir o DevTools do browser → aba Network → tentar carregar a página
4. Olhar o erro que aparecer — provavelmente CORS. Debugar juntos.

**Problemas comuns e soluções:**

| Problema | Causa | Solução |
|---|---|---|
| `CORS error: No 'Access-Control-Allow-Origin'` | Backend não está liberando a origem do frontend | Verificar o `SecurityConfig.java` — a URL do frontend está na lista? |
| `401 Unauthorized` em rota pública | SecurityConfig errado | Checar se a rota pública está no `permitAll()` |
| `Cannot read property 'content' of undefined` | JSON retornado diferente do esperado | Abrir Network tab e ver o JSON real retornado |
| Frontend em branco sem erro | useEffect não está rodando | Verificar console.error — tem uma exceção sendo engolida? |

5. Conectar todos os outros endpoints:
   - `ArticleDetail.tsx`: buscar pelo slug real
   - `AdminDashboard.tsx` (ver T10): buscar todos os artigos
   - Formulário de criação/edição: `POST` e `PUT` reais

6. Testar o fluxo completo:
   ```
   Abrir o blog como visitante
   → Ver a lista de artigos (publicados)
   → Clicar em um artigo
   → Fazer login
   → Criar um novo artigo pelo admin
   → Voltar para a home e ver o artigo aparecendo
   ```

### ✅ Checklist de conclusão da T09

```
[ ] Home carrega artigos publicados da API real
[ ] Filtro de tags funciona com dados reais
[ ] Detalhe do artigo carrega da API real
[ ] Login consome /api/auth/login e salva o token
[ ] Admin carrega lista de todos os artigos (real)
[ ] Criar artigo pelo admin persiste no banco
[ ] Editar artigo pelo admin funciona
[ ] Excluir artigo funciona
[ ] Publicar/despublicar funciona
[ ] Fluxo completo testado do início ao fim
[ ] Sem erros de CORS no console do browser
```

---

## T10 — Painel Admin Completo

> ⏱ **Duração:** Dias 13–14 · **Tipo:** Breno implementa UI, Gabriel revisa

### 📚 Antes de começar

- [ ] Como criar formulários controlados no React?
- [ ] O que é `useNavigate` no React Router?
- [ ] Como funciona edição vs criação no mesmo componente?

### 🎯 O que construir

Um painel admin funcional com:
- Dashboard: lista de artigos com status (DRAFT/PUBLISHED) e ações
- Formulário único que serve para criar e editar artigo
- Botões de publicar/despublicar na lista

### 👥 Como dividir

**🟣 Breno — implementar o painel admin:**

**Dashboard (lista de artigos admin):**
```tsx
// src/pages/admin/Dashboard.tsx
// Mostrar: título, autor, data, status (badge colorido)
// Ações: Editar (link), Publicar/Despublicar (botão), Excluir (botão com confirm)
```

**Formulário de artigo (criar e editar):**
```tsx
// src/pages/admin/ArticleForm.tsx
// Se tem :id na URL → modo edição (busca o artigo e preenche os campos)
// Se não tem → modo criação (campos vazios)
// Campos: title, summary, content (textarea grande), coverImageUrl, tags (checkboxes)
// Submit → POST (criação) ou PUT (edição) na API
```

> 💡 **Dica:** use `useParams()` para pegar o id da URL e distinguir
> se está criando ou editando.

**🔵 Gabriel — revisar e adicionar sidebar de navegação admin:**
- Header diferente para área admin (com link "Voltar ao blog" e botão "Sair")
- Verificar que os botões de publicar/despublicar chamam os endpoints certos

### ✅ Checklist de conclusão da T10

```
[ ] Dashboard lista todos os artigos (rascunhos + publicados)
[ ] Status exibido com badge colorido (verde = publicado, amarelo = rascunho)
[ ] Botão "Publicar" muda o status e atualiza a lista
[ ] Botão "Editar" navega para o formulário preenchido
[ ] Formulário de edição preenche com os dados existentes
[ ] Botão "Salvar" em modo edição faz PUT e volta para dashboard
[ ] Botão "Novo artigo" abre formulário vazio
[ ] Formulário de criação faz POST e redireciona para dashboard
[ ] Botão "Excluir" pede confirmação antes de deletar
[ ] PR revisado e mergeado
```

---

## T11 — Docker + Deploy

> ⏱ **Duração:** Dias 14–17 · **Tipo:** Paralelo (Gabriel: backend, Breno: frontend)

### 📚 Antes de começar — o que estudar

**Os dois:**
- [ ] O que é Docker? Diferença entre imagem e container?
- [ ] O que é um `Dockerfile`? O que é multi-stage build?
- [ ] O que são variáveis de ambiente? Por que não commitamos senhas no código?
- [ ] 📺 [Vídeo PT-BR: Docker do zero — TechWorld com Nana (legendado)](https://www.youtube.com/watch?v=3c-iBn73dDE)

### 🎯 O que construir

- Backend: deployado no Render via Docker, apontando para banco no Supabase
- Frontend: deployado no Vercel, apontando para a URL do backend no Render
- Ambos acessíveis publicamente via link

### 👥 Como dividir

**🔵 Gabriel — Dockerfile + Render + Supabase:**

**1. Criar `Dockerfile` em `backend/`:**
```dockerfile
# Stage 1: compilação (imagem pesada, JDK completo)
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
# -DskipTests porque em produção já testamos no CI
RUN ./mvnw clean package -DskipTests

# Stage 2: execução (imagem mínima, só JRE)
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**2. Criar conta no Supabase** ([supabase.com](https://supabase.com)):
- Novo projeto → dar um nome → escolher região US East
- Ir em `Project Settings → Database` → copiar a Connection String (URI)
- Ela terá formato: `postgresql://postgres:[SENHA]@db.[ID].supabase.co:5432/postgres`

**3. Criar conta no Render** ([render.com](https://render.com)):
- `New → Web Service → Connect GitHub → gb-logs`
- Root Directory: `backend`
- Runtime: **Docker**
- Plan: **Free**

Variáveis de ambiente no Render (`Environment`):
```
DB_URL    = jdbc:postgresql://db.[ID].supabase.co:5432/postgres
DB_USER   = postgres
DB_PASS   = [senha do supabase]
JWT_SECRET = [gerar uma chave aleatória de 256 bits — usar openssl rand -base64 32]
```

- Fazer o deploy e aguardar a URL pública (ex: `https://gb-logs-api.onrender.com`)
- Testar: `https://gb-logs-api.onrender.com/api/articles` deve retornar `[]`

---

**🟣 Breno — Vercel:**

**1. Criar conta no Vercel** ([vercel.com](https://vercel.com)):
- `Add New → Project → Import Git Repository → gb-logs`
- Framework Preset: **Vite**
- Root Directory: `frontend`

Variável de ambiente no Vercel (`Environment Variables`):
```
VITE_API_URL = https://gb-logs-api.onrender.com
```

- Deploy → aguardar URL pública (ex: `https://gblogs.vercel.app`)

**2. Voltar pro Gabriel e adicionar a URL do Vercel no CORS:**
```java
// SecurityConfig.java — adicionar a URL de produção do Vercel
config.setAllowedOrigins(List.of(
    "http://localhost:5173",
    "https://gblogs.vercel.app"   // ← adicionar aqui
));
```

**3. Testar fluxo completo em produção:**
- Abrir `https://gblogs.vercel.app`
- Ir em `/login` e fazer login com as credenciais reais
- Criar um artigo pelo painel admin
- Voltar para a home e ver o artigo publicado

### ✅ Checklist de conclusão da T11

```
[ ] Dockerfile multi-stage criado e funcionando localmente
[ ] Banco de dados criado no Supabase
[ ] Backend deployado no Render e respondendo
[ ] Flyway rodou as migrations no banco de produção
[ ] Autores Gabriel e Breno existem no banco de produção
[ ] Frontend deployado no Vercel
[ ] URL do Render no CORS do backend
[ ] VITE_API_URL apontando para o Render no Vercel
[ ] Login funciona em produção
[ ] Artigos criados em produção aparecem na home
[ ] Variáveis de ambiente NUNCA commitadas no código
```

---

## T12 — CI/CD + Conteúdo + Finalização

> ⏱ **Duração:** Dias 18–20 · **Tipo:** Paralelo no começo, juntos no final

### 📚 Antes de começar — o que estudar

**Os dois:**
- [ ] O que é CI/CD? Qual a diferença entre Integração Contínua e Deploy Contínuo?
- [ ] O que é um workflow no GitHub Actions?
- [ ] 📄 [GitHub Actions: Quickstart](https://docs.github.com/en/actions/quickstart)

### 🎯 O que construir

- GitHub Actions rodando build e testes a cada push
- Pelo menos 3 artigos reais publicados no blog
- README profissional com link, prints e badge de CI
- Post no LinkedIn anunciando o lançamento

### 👥 Como dividir

**🔵 Gabriel — CI do backend:**

Criar `.github/workflows/backend-ci.yml`:
```yaml
name: Backend CI

on:
  push:
    paths: ['backend/**']
  pull_request:
    paths: ['backend/**']

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Java 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: 'maven'

      - name: Build and test
        working-directory: backend
        run: mvn clean verify
```

---

**🟣 Breno — CI do frontend:**

Criar `.github/workflows/frontend-ci.yml`:
```yaml
name: Frontend CI

on:
  push:
    paths: ['frontend/**']
  pull_request:
    paths: ['frontend/**']

jobs:
  lint-and-build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Install dependencies
        working-directory: frontend
        run: npm ci

      - name: Build
        working-directory: frontend
        run: npm run build
```

---

**🤝 Juntos — conteúdo e fechamento:**

**Artigos para publicar (cada um escreve o seu pelo painel admin):**
- Gabriel: "Docker na prática: como containerizamos a API do GB Logs"
- Breno: "React + TypeScript: como estruturamos o frontend do GB Logs"
- Juntos: "20 dias construindo o GB Logs: o que aprendemos"

**README.md final** (ver template na seção [GitHub e LinkedIn](#github-e-linkedin))

**GIF de demo:**
- Gravar 30 segundos: home → artigo → login → criar artigo → ver publicado
- Ferramentas gratuitas: [LICEcap](https://www.cockos.com/licecap/) (Windows) ou [Kap](https://getkap.co) (Mac)
- Colocar o GIF na pasta `docs/` e referenciar no README

**Tag de release:**
```bash
git tag v1.0.0
git push origin v1.0.0
```

**Post no LinkedIn** (ver seção [GitHub e LinkedIn](#github-e-linkedin))

### ✅ Checklist de conclusão da T12 (e da Sprint 1 inteira)

```
[ ] GitHub Actions rodando no backend (badge verde)
[ ] GitHub Actions rodando no frontend (badge verde)
[ ] Pelo menos 3 artigos reais publicados no blog
[ ] GIF de demo gravado e no repositório
[ ] README.md profissional com link, prints, badges e instruções de rodar
[ ] Tag v1.0.0 criada no repositório
[ ] Post no LinkedIn publicado (os dois marcados)
[ ] TODOS os checkboxes das tasks anteriores marcados
```

---

---

# SPRINT 2 — Produto Completo

> Período: após o recesso, fins de semana (~2-3 meses)
> Quando terminar a Sprint 1, sinalizem e recebem este guia detalhado.

**O que vamos fazer:**
- Busca textual por título e conteúdo (Postgres full-text search)
- Paginação de artigos na API e no frontend
- Roles diferenciados: ADMIN edita tudo, AUTHOR só os próprios artigos
- Rate limiting no endpoint de login (Bucket4j — brute force protection)
- Comentários moderados (sem cadastro, com sanitização XSS)
- Feed RSS automático (`/feed.xml`)
- `sitemap.xml` para SEO
- Preview do artigo antes de publicar
- Painel de métricas simples (views por artigo)
- Testes de integração com Testcontainers (banco real nos testes, não mock)

---

# SPRINT 3 — Platform Engineering

> Período: paralelo aos ciclos de estudo de AWS/K8s/Terraform
> Este sprint não tem prazo — cresce junto com o aprendizado de Gabriel.

**O que vamos fazer:**
- Docker avançado: otimizar imagem, `.dockerignore`, multi-stage melhorado
- AWS: redeployar container no App Runner ou ECS, banco no RDS
- Kubernetes: escrever manifests em `/k8s` (Deployment, Service, Ingress, Secret), testar com `kind` localmente
- Terraform: codificar a infra em `/infra` (VPC, instância, banco, IAM)
- CI/CD avançado: scan de vulnerabilidade de imagem com Trivy
- Observabilidade: Spring Boot Actuator → Prometheus → Grafana (via Docker Compose local)

---

# SPRINT 4 — Frontend Evoluído (Opcional)

> Sem prazo definido — entra quando fizer sentido.

**O que podemos fazer:**
- Painel admin reescrito com componentes mais ricos (editor Markdown visual, drag-and-drop de imagens)
- Dark/light mode toggle
- Animações de transição entre páginas
- Progressive Web App (PWA) — instalar o blog como app
- Compartilhar artigos para redes sociais com Open Graph correto

---

---

# GitHub e LinkedIn

## Estrutura do README.md

```markdown
# GB Logs

> Blog técnico construído por Gabriel e Breno, dois estudantes de Engenharia de Software.
> Documentamos o que aprendemos enquanto construímos a plataforma onde publicamos.

🔗 [Ver blog ao vivo](https://gblogs.vercel.app) · [API](https://gb-logs-api.onrender.com/api/articles)

![Backend CI](badge_url_aqui)
![Frontend CI](badge_url_aqui)

---

## Demo

![demo](docs/demo.gif)

---

## Stack

**Backend:** Java 21 · Spring Boot 3 · Spring Security + JWT · Flyway · PostgreSQL · Docker
**Frontend:** React 18 · TypeScript · Vite · Tailwind CSS · React Router · Axios
**Infra:** Docker Compose · Render · Vercel · Supabase · GitHub Actions

---

## Como rodar localmente

### Pré-requisitos
Java 21, Maven, Docker, Node.js 20

### Subir tudo com um comando
\```bash
# Na raiz do projeto:
docker compose up -d        # sobe o banco

# Backend (outro terminal):
cd backend && mvn spring-boot:run

# Frontend (outro terminal):
cd frontend && cp .env.example .env && npm install && npm run dev
\```

- Blog: http://localhost:5173
- API: http://localhost:8080
- Banco (Adminer): http://localhost:8081

---

## Arquitetura

[diagrama aqui]

---

## Funcionalidades

- [x] CRUD de artigos com status (rascunho / publicado)
- [x] Autenticação JWT
- [x] Filtro por categorias/tags
- [x] Markdown renderizado com syntax highlight
- [x] Deploy containerizado (Docker → Render + Vercel)
- [x] CI com GitHub Actions

---

## Time

| | Pessoa | GitHub |
|---|---|---|
| **Gabriel** | Backend, segurança, infraestrutura, Docker | @gabriel |
| **Breno** | Frontend, design system, experiência de leitura | @breno |

---

## Roadmap

- [x] v1.0 — Fundação (Sprint 1)
- [ ] v2.0 — Produto completo
- [ ] v3.0 — Platform Engineering
```

## Boas práticas de Git

- **Conventional Commits:** `feat: add article CRUD endpoint`, `fix: cors config`, `chore: update deps`
- **Pull Requests mesmo sendo dois:** registra que o código foi revisado. Recrutador vê isso.
- **Issues linkadas:** escrever `Closes #12` no body do PR fecha a issue automaticamente
- **Tags de release:** `git tag v1.0.0 && git push origin v1.0.0`

## Posts no LinkedIn

**Post 1 — Dia 1 (anúncio):**
```
Começamos.

Eu e o Breno (@tag) acabamos de dar o primeiro commit no GB Logs —
um blog técnico que estamos construindo do zero.

A ideia: em vez de só consumir conteúdo técnico, vamos produzir.
Cada tecnologia estudada vira um artigo publicado lá.

Stack: Java 21 + Spring Boot · React + TypeScript · PostgreSQL · Docker

20 dias de recesso, 1h30 por dia cada.

→ Repositório: [link]

#Java #SpringBoot #React #TypeScript #EngenhariaDeSoftware #Portfolio
```

**Post 2 — Dia 10-12 (progresso):**
```
10 dias construindo o GB Logs. O que fizemos:

✅ API REST em Java + Spring Boot com CRUD completo
✅ Banco de dados com migrations versionadas (Flyway)
✅ Frontend em React + TypeScript com as páginas principais
✅ Login + JWT funcionando ponta a ponta

O maior aprendizado até agora: CORS. Configurar o Spring Security
para aceitar requisições do frontend foi um rito de passagem.
Passamos.

Próximos 10 dias: Docker e o blog no ar.

[print da home ou do painel]

#Java #SpringBoot #React #Backend
```

**Post 3 — Dia 20 (lançamento):**
```
O GB Logs está no ar.

Em 20 dias (1h30/dia cada), eu e o Breno (@tag) construímos
do zero um blog técnico full stack.

Não foi um tutorial. Fomos nós dois projetando, errando e
consertando cada peça.

O que tem por baixo:
→ Backend: Java 21 + Spring Boot 3 + Spring Security + JWT
→ Banco: PostgreSQL + Flyway
→ Frontend: React 18 + TypeScript + Tailwind CSS
→ Deploy: Docker → Render + Vercel + Supabase
→ CI: GitHub Actions a cada push

[GIF de demo]

O maior aprendizado: segurança não é feature que você adiciona
no fim. Integrar JWT + CORS + Spring Security foi nossa aula
mais valiosa.

→ Blog: [link]
→ Repositório: [link]

Já tem 3 artigos publicados sobre o que aprendemos construindo isso.

#Java #SpringBoot #React #TypeScript #Docker #PostgreSQL #FullStack
```

---

*Documento mantido por Gabriel e Breno · Última atualização: junho de 2026*
*Quando terminar a Sprint 1, sinalize para receber o guia detalhado da Sprint 2.*
