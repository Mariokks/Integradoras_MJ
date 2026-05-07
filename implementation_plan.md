# HelpDesk Interno — Sistema de Gestão de Chamados de TI

Desenvolvimento de um sistema web centralizado para abertura, acompanhamento e gerenciamento de chamados de suporte de TI internos. O sistema resolve o problema de desorganização causado pelo uso de canais informais (WhatsApp, e-mail, verbal), oferecendo rastreabilidade, priorização, métricas e base de conhecimento em um único ambiente.

---

## Visão Geral da Arquitetura

```mermaid
graph TD
    A[Colaborador / Usuário] -->|Abre/Acompanha Chamado| B[Front-end React.js]
    C[Técnico de TI] -->|Atende/Resolve Chamado| B
    D[Gestor de TI] -->|Visualiza Métricas e Relatórios| B
    B -->|Requisições HTTP/REST| E[Back-end Node.js + Express]
    E -->|ORM| F[(PostgreSQL)]
    E -->|JWT| G[Autenticação]
    E -->|SMTP| H[Notificações por E-mail]
    E -->|WebSocket| I[Notificações em Tempo Real]
```

---

## Stack Tecnológica Definida

| Camada | Tecnologia |
|---|---|
| Front-end | React.js + Vite |
| Estilização | Tailwind CSS |
| Back-end | Node.js + Express |
| Banco de Dados | PostgreSQL |
| ORM | Prisma |
| Autenticação | JWT (JSON Web Token) |
| Notificações | Nodemailer (SMTP) + Socket.io (WebSocket) |
| Hospedagem inicial | Local (desenvolvimento) |

---

## Módulos e Funcionalidades

### Módulo 1 — Autenticação e Gestão de Usuários
- Cadastro de usuários com papéis: `COLABORADOR`, `TECNICO`, `GESTOR`
- Login com e-mail e senha (JWT)
- Proteção de rotas por perfil de acesso

### Módulo 2 — Chamados (Colaborador)
- Abertura de chamado: título, descrição, categoria, anexos
- Acompanhamento de status: `ABERTO` → `EM_ANDAMENTO` → `RESOLVIDO` → `FECHADO`
- Notificação por e-mail ao mudar status
- Avaliação de atendimento (1–5 estrelas + comentário)

### Módulo 3 — Painel do Técnico
- Listagem de chamados com filtros (status, prioridade, categoria)
- Atribuição de chamado a si mesmo ou outro técnico
- Definição de prioridade: `BAIXA`, `MEDIA`, `ALTA`, `CRITICA`
- Registro de solução e encerramento do chamado
- Histórico do usuário solicitante

### Módulo 4 — Dashboard Gerencial
- KPIs em tempo real:
  - TMR — Tempo Médio de Resolução
  - Volume de chamados por período (diário/semanal/mensal)
  - Distribuição por categoria, prioridade e técnico
- Configuração de SLA por tipo/prioridade de chamado
- Alertas de chamados próximos ao vencimento do SLA
- Exportação de relatórios em PDF e Excel

### Módulo 5 — Base de Conhecimento
- Soluções registradas nos chamados tornam-se artigos consultáveis
- Busca por palavras-chave
- Categorização e tags

---

## Estrutura de Pastas do Projeto

```
helpdesk-ti/
├── backend/
│   ├── prisma/
│   │   └── schema.prisma          # Modelos do banco de dados
│   ├── src/
│   │   ├── controllers/           # Lógica de cada módulo
│   │   ├── middlewares/           # Auth, validação, erros
│   │   ├── routes/                # Definição das rotas REST
│   │   ├── services/              # Regras de negócio
│   │   ├── utils/                 # Email, helpers
│   │   └── app.js                 # Entry point Express
│   ├── .env                       # Variáveis de ambiente
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/            # Componentes reutilizáveis
│   │   ├── pages/                 # Páginas por módulo
│   │   │   ├── Auth/              # Login, Cadastro
│   │   │   ├── Chamados/          # Abertura, Lista, Detalhe
│   │   │   ├── Tecnico/           # Painel do técnico
│   │   │   ├── Dashboard/         # Painel gerencial
│   │   │   └── Conhecimento/      # Base de conhecimento
│   │   ├── contexts/              # Auth context, etc.
│   │   ├── services/              # Axios API calls
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

---

## Modelo de Dados (Principais Entidades)

```mermaid
erDiagram
    USUARIO {
        int id PK
        string nome
        string email
        string senha_hash
        enum papel
        datetime criado_em
    }
    CHAMADO {
        int id PK
        string titulo
        string descricao
        enum status
        enum prioridade
        string categoria
        int solicitante_id FK
        int tecnico_id FK
        string solucao
        datetime criado_em
        datetime resolvido_em
    }
    AVALIACAO {
        int id PK
        int chamado_id FK
        int nota
        string comentario
        datetime criado_em
    }
    SLA {
        int id PK
        string prioridade
        int prazo_horas
    }
    ARTIGO_KB {
        int id PK
        string titulo
        string conteudo
        string tags
        int chamado_origem_id FK
        datetime criado_em
    }
    USUARIO ||--o{ CHAMADO : "abre"
    USUARIO ||--o{ CHAMADO : "atende"
    CHAMADO ||--o| AVALIACAO : "recebe"
    CHAMADO ||--o| ARTIGO_KB : "gera"
```

---

## Fases de Desenvolvimento

### 🔵 Fase 1 — Fundação (Semana 1–2)
- [ ] Inicializar projeto backend (Node + Express + Prisma)
- [ ] Criar schema do banco de dados no Prisma
- [ ] Endpoints de autenticação (cadastro, login, JWT)
- [ ] Inicializar projeto frontend (React + Vite + Tailwind)
- [ ] Páginas de Login e Cadastro

### 🟡 Fase 2 — Módulo de Chamados (Semana 3–4)
- [ ] CRUD completo de chamados no backend
- [ ] Tela de abertura de chamado (colaborador)
- [ ] Tela de listagem com status e filtros
- [ ] Tela de detalhe do chamado
- [ ] Notificações por e-mail (Nodemailer)

### 🟠 Fase 3 — Painel do Técnico (Semana 5–6)
- [ ] Atribuição e priorização de chamados
- [ ] Registro de solução
- [ ] Histórico do solicitante
- [ ] Avaliação de atendimento pelo colaborador
- [ ] Notificações em tempo real (Socket.io)

### 🔴 Fase 4 — Dashboard e Relatórios (Semana 7–8)
- [ ] KPIs e métricas no painel gerencial
- [ ] Configuração de SLA
- [ ] Alertas de SLA
- [ ] Exportação PDF/Excel

### 🟢 Fase 5 — Base de Conhecimento e Ajustes Finais (Semana 9–10)
- [ ] Módulo de base de conhecimento
- [ ] Busca por palavras-chave
- [ ] Testes gerais e correções
- [ ] Documentação e README final

---

## Fora do Escopo (v1)

> [!NOTE]
> Os itens abaixo estão explicitamente excluídos da versão inicial conforme a proposta original.

- Integração com sistemas externos (ERP, Active Directory)
- Aplicativo mobile nativo (iOS/Android)
- Chatbot de atendimento automatizado

---

## Plano de Verificação

### Testes Automatizados
- Testes unitários das regras de negócio (Jest)
- Testes de integração das rotas REST (Supertest)

### Validação Manual
- Fluxo completo: Colaborador abre → Técnico atende → Gestor visualiza métricas
- Verificação de notificações por e-mail
- Validação dos alertas de SLA
- Exportação de relatórios PDF/Excel
