# Proposta de Projeto de Tecnologia
## Sistema de Help Desk Interno para Gestão de Chamados de TI

---

## 1. Identificação do Problema

### Contexto

Empresas de diversos portes enfrentam dificuldades na gestão de solicitações internas de suporte de TI. Na ausência de um sistema centralizado, as solicitações chegam por canais informais como WhatsApp, e-mail ou de forma verbal, tornando o processo desorganizado e ineficiente.

### Problema

A **gestão caótica de chamados internos de TI** é um dos problemas mais recorrentes em ambientes corporativos. Sem uma ferramenta adequada, os principais impactos são:

- **Falta de rastreabilidade:** chamados se perdem entre mensagens e e-mails, sem registro formal do que foi solicitado ou resolvido.
- **Ausência de priorização:** todos os problemas parecem urgentes, sem critério claro de atendimento.
- **Sem métricas de desempenho:** o gestor de TI não consegue medir tempo médio de resolução, volume de chamados ou eficiência da equipe.
- **Retrabalho:** a mesma solução é buscada repetidamente, pois não há histórico ou base de conhecimento.
- **Insatisfação dos colaboradores:** sem visibilidade do andamento do chamado, os usuários ficam sem retorno e perdem produtividade.

### Impacto Estimado

A falta de um sistema estruturado de chamados pode gerar perda de produtividade, aumento do tempo médio de resolução de incidentes e sobrecarga desnecessária na equipe de TI.

---

## 2. Proposta de Solução

### Nome do Sistema

**HelpDesk Interno — Sistema de Gestão de Chamados de TI**

### Descrição

Desenvolvimento de um **software web de abertura e gerenciamento de chamados de TI**, centralizado e acessível por todos os colaboradores da empresa. A ferramenta visa organizar, priorizar e rastrear todas as solicitações de suporte técnico em um único ambiente.

---

## 3. Funcionalidades

### 3.1 Para o Colaborador (Usuário Final)

- Abertura de chamados com descrição do problema e categoria
- Acompanhamento do status em tempo real: *Aberto*, *Em Andamento*, *Resolvido*, *Fechado*
- Recebimento de notificações por e-mail ou no sistema
- Avaliação do atendimento recebido

### 3.2 Para a Equipe de TI (Atendente / Técnico)

- Painel centralizado com todos os chamados recebidos
- Definição de prioridade: Baixa, Média, Alta e Crítica
- Atribuição de chamados para técnicos específicos
- Registro da solução aplicada para cada chamado
- Acesso ao histórico de chamados anteriores do usuário

### 3.3 Para o Gestor de TI

- Dashboard com métricas e indicadores:
  - Tempo médio de resolução (TMR)
  - Volume de chamados por período
  - Distribuição por categoria e prioridade
  - Carga de trabalho por técnico
- Relatórios exportáveis em PDF e Excel
- Configuração de SLA (Acordo de Nível de Serviço) por tipo de chamado

---

## 4. Diferenciais da Solução

- **Categorização automática:** classificação do chamado por palavras-chave inseridas na descrição.
- **Base de conhecimento integrada:** soluções registradas ficam disponíveis para consulta, reduzindo retrabalho.
- **Alertas de SLA:** notificações automáticas quando um chamado está próximo de estourar o prazo de atendimento.
- **Histórico completo:** todos os chamados são armazenados e consultáveis, formando um registro institucional.

---

## 5. Arquitetura Técnica

| Camada | Tecnologia Sugerida |
|---|---|
| Front-end | React.js ou Vue.js |
| Back-end | Node.js (Express) ou Python (Django/Flask) |
| Banco de Dados | PostgreSQL ou MySQL |
| Autenticação | JWT (JSON Web Token) ou OAuth 2.0 |
| Notificações | E-mail via SMTP / Notificações em tempo real (WebSocket) |
| Hospedagem | Servidor local (on-premise) ou nuvem (AWS, Azure, GCP) |

---

## 6. Escopo do Projeto

### Dentro do Escopo

- Cadastro e autenticação de usuários (colaboradores e técnicos)
- Módulo de abertura e acompanhamento de chamados
- Módulo de atendimento e resolução (painel do técnico)
- Dashboard gerencial com métricas
- Sistema de notificações por e-mail
- Base de conhecimento básica

### Fora do Escopo (versão inicial)

- Integração com sistemas externos (ERP, AD, etc.)
- Aplicativo mobile nativo
- Chatbot de atendimento automatizado

---

## 7. Benefícios Esperados

- Centralização de todas as solicitações de suporte em um único canal
- Redução do tempo médio de resolução de chamados
- Maior visibilidade e controle para o gestor de TI
- Aumento da satisfação dos colaboradores com o suporte técnico
- Criação de histórico e base de conhecimento institucional

---

## 8. Conclusão

O desenvolvimento de um sistema de Help Desk Interno representa uma solução direta e de alto impacto para um dos problemas mais comuns enfrentados pelas equipes de TI. Com uma ferramenta centralizada, a empresa ganha em organização, produtividade e qualidade no atendimento interno, transformando um processo informal e reativo em um fluxo estruturado e mensurável.

---

*Documento elaborado como proposta de projeto de tecnologia.*
