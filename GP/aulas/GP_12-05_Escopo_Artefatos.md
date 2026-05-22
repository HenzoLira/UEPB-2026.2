# Escopo do Projeto — Plano de Trabalho, Backlog e Termo de Abertura
**Cadeira:** Gerência de Projetos  
**Data:** 12/05/2025 | **Presença:** sim  
**Tags:** `#GP` `#escopo` `#plano-de-trabalho` `#backlog` `#termo-de-abertura` `#drivers-arquiteturais` `#user-story`

---

> [!warning] Contexto da aula
> Aula de definição do projeto A3. Professor detalhou os três artefatos obrigatórios do escopo e como produzi-los. Prazos imediatos — leia o checklist no final.
>
> **Pesquise:** `"drivers arquiteturais ADD método"` — o formato de especificação de driver que o professor mencionou (contexto, estímulo, resposta, medida de reação) vem do método ADD (Attribute-Driven Design).

---

## Conceitos-base reativados

> [!tip] User Story
> Forma ágil de descrever requisitos. Formato: "Como [tipo de usuário], quero [ação] para [benefício]." Deve ter título, descrição, prioridade e critérios de aceitação.

> [!tip] Atributos de qualidade
> Características não funcionais do sistema — segurança, desempenho, usabilidade, disponibilidade, etc. No método ADD, cada atributo é especificado por drivers arquiteturais com contexto, estímulo, resposta e medida.

> [!tip] Rastreabilidade
> Capacidade de conectar um requisito especificado à sua implementação no código. Essencial para auditoria e manutenção — você consegue dizer "esse trecho de código implementa esse requisito".

---

## Os 3 artefatos do escopo — visão geral

```
1. Plano de Trabalho ──────► enviado ao professor (cliente) para aprovação
        ↓ aprovado
2. Backlog do Produto ──────► cadastrado no Jira/Azure DevOps
        ↓ completo
3. Termo de Abertura ──────► contrato formal consolidando tudo
```

---

## Artefato 1 — Plano de Trabalho

Documento livre (Word, Google Docs, qualquer formato) enviado ao professor para aprovação. Funciona como proposta inicial para o cliente.

### Estrutura obrigatória

| Seção | Conteúdo |
|---|---|
| **Nome do projeto** | Identificação |
| **Equipe e papéis** | Quem é PO, SM, QA em cada release |
| **Objetivo** | O que se espera alcançar ao final |
| **Funcionalidades de alto nível** | Lista macro — cadastro, relatórios, pagamento, etc. |
| **Atributos de qualidade** | 3 atributos + drivers de cada membro |
| **Releases** | Macro-entregas agrupando funcionalidades |
| **Cronograma** | Datas das entregas alinhadas ao calendário da disciplina |
| **Restrições** | Limitações técnicas, de escopo ou de equipe |

> [!warning] Atributos de qualidade no plano de trabalho
> Listar os 3 atributos escolhidos e os drivers arquiteturais de cada membro. **Não derivar métricas aqui** — métricas são para a etapa de qualidade. Aqui é só especificação dos drivers.

---

## Atributos de qualidade e drivers arquiteturais

### Estrutura por projeto

- **3 atributos de qualidade** por projeto (ex: segurança, usabilidade, desempenho)
- **Cada membro** especifica **1 driver por atributo** = 3 drivers por pessoa = **9 drivers total**
- O membro que especifica o driver é o **responsável por implementá-lo**
- Rastreabilidade obrigatória: código deve referenciar o driver correspondente

### Nomenclatura

```
US → User Story funcional (ex: US01, US02)
AD → Architectural Driver (ex: AD01, AD02)
```

### Formato de um driver arquitetural

```
AD01 — Atributo: Segurança
Contexto: usuário tenta acessar área restrita sem autenticação
Estímulo: requisição HTTP para rota protegida sem token válido
Resposta: sistema rejeita a requisição com código 401
Medida de reação: 100% das rotas protegidas retornam 401 em < 200ms
Responsável: [nome do membro]
```

### Exemplo com 3 membros e 3 atributos

| | Segurança | Usabilidade | Desempenho |
|---|---|---|---|
| **Membro 1** | AD01 | AD04 | AD07 |
| **Membro 2** | AD02 | AD05 | AD08 |
| **Membro 3** | AD03 | AD06 | AD09 |

> [!tip] Cada driver deve ser implementável
> O professor foi claro: não especifique algo que você não consegue implementar. Pense na viabilidade técnica antes de escrever o driver.

---

## Artefato 2 — Backlog do Produto

Cadastrado diretamente no Jira ou Azure DevOps. Organizado em features/épicos.

### Hierarquia

```
Feature: Usuário
    └── US01: Cadastro de paciente
    └── US02: Cadastro de funcionário
    └── US03: Cadastro de coordenador

Feature: Pagamento
    └── US04: Pagamento com cartão
    └── US05: Pagamento via PIX

Requisitos Arquiteturais (pode ser feature separada)
    └── AD01: Driver de segurança — autenticação
    └── AD02: Driver de segurança — autorização
    └── ...
```

### Template obrigatório por User Story

Cada US precisa ter **minimamente**:

```
Título: US01 — Cadastro de paciente
Descrição: Como [tipo de usuário], quero [ação] para [benefício]
Prioridade: Alta / Média / Baixa
Critérios de aceitação:
  - CA01: [condição verificável]
  - CA02: [condição verificável]
  - CA03: [condição verificável]  ← mínimo 3 por US
```

> [!warning] Neste momento NÃO é necessário
> - Associar responsável a cada US funcional
> - Estimar horas de cada US
> - Definir complexidade (story points)
>
> Isso será feito durante o refinamento, sprint a sprint.
>
> **Exceção:** os drivers arquiteturais (AD) já devem ter responsável associado desde o backlog.

### Como organizar no Jira/Azure

O professor permitiu liberdade na nomenclatura. Opções:
- **Azure DevOps:** Epic → Feature → User Story → Task
- **Jira:** Epic → Story → Sub-task

Escolha uma estrutura e mantenha consistente ao longo do projeto.

---

## Artefato 3 — Termo de Abertura

Documento formal — o "contrato" com o cliente. Consolida tudo que foi feito no plano de trabalho e no backlog, com seções adicionais.

### Estrutura

| Seção | O que contém |
|---|---|
| **Objetivo e escopo** | Reaproveitado do plano de trabalho |
| **Funcionalidades** | Lista das US em formato de tabela |
| **Atributos de qualidade** | Drivers especificados com contexto/estímulo/resposta/medida |
| **Releases e cronograma** | Macro-entregas com datas |
| **Métricas de qualidade** | Adicionadas após aula de qualidade |
| **Análise de riscos** | Adicionada após aula de risco |
| **Infraestrutura necessária** | Ambiente de produção, servidores, etc. |
| **Perfis de RH** | Quais especialistas o projeto demandaria (DevOps, DBA, etc.) |

> [!tip] Termo de abertura é incremental
> Você não precisa completar o termo de abertura de uma vez. Ele é atualizado à medida que as aulas de qualidade e risco acontecem. O que já foi definido (escopo, funcionalidades, drivers) já pode entrar agora.

---

## Wiki do projeto

Documentação no Jira/Azure visível para o cliente e para o time. Deve conter:

- Plano de trabalho (estrutura resumida)
- Requisitos funcionais (tabela de US)
- Requisitos não funcionais (tabela de drivers AD)
- Links externos (documento do cliente, Figma com telas, etc.)
- Links de validação (telas aprovadas pelo cliente associadas às US)

> [!info] Para que serve o link de tela no wiki?
> Rastreabilidade visual — você associa uma US a uma tela do Figma/protótipo que o cliente validou. Isso prova que o requisito foi entendido e aprovado pelo cliente antes da implementação.

---

## Prazos — checklist urgente

> [!warning] Datas importantes
> - **Plano de trabalho:** pode começar agora. Enviar ao professor via e-mail para aprovação assim que possível.
> - **Backlog:** após aprovação do plano de trabalho.
> - **Termo de abertura:** sexta-feira (professor confirmará).
> - **Wiki:** atualização contínua ao longo do projeto.

- [ ] Definir tema/projeto da equipe
- [ ] Redigir plano de trabalho com todos os campos obrigatórios
- [ ] Definir 3 atributos de qualidade
- [ ] Cada membro especifica 1 driver por atributo (3 drivers por pessoa)
- [ ] Enviar plano de trabalho ao professor para aprovação
- [ ] Criar estrutura de features no Jira/Azure
- [ ] Cadastrar todas as US com título, descrição, prioridade e 3+ critérios de aceitação
- [ ] Cadastrar os 9 drivers arquiteturais com responsáveis associados
- [ ] Iniciar Wiki do projeto com estrutura básica
- [ ] Montar Termo de Abertura (seções de escopo já possíveis agora)

---

## Flashcards

**P:** Qual a diferença entre plano de trabalho e termo de abertura?  
**R:** Plano de trabalho é a proposta inicial enviada ao cliente — documento livre para aprovação. Termo de abertura é o contrato formal consolidado, com seções adicionais de qualidade, risco, infraestrutura e RH.

---

**P:** Quantos drivers arquiteturais são necessários por projeto e como se distribuem?  
**R:** 9 drivers no total — 3 atributos × 3 membros. Cada membro especifica 1 driver por atributo e é responsável por implementá-lo. A rastreabilidade entre especificação e código é obrigatória.

---

**P:** O que é obrigatório em cada User Story do backlog nesta fase?  
**R:** Título, descrição (formato Como/Quero/Para), prioridade e mínimo de 3 critérios de aceitação. Responsável e estimativa de horas NÃO são necessários agora — apenas para os drivers arquiteturais.

---

**P:** Qual o formato de especificação de um driver arquitetural?  
**R:** Contexto (situação), estímulo (evento que dispara), resposta (comportamento esperado do sistema) e medida de reação (como verificar quantitativamente que a resposta foi adequada).

---

## Questões

- [ ] **Q1:** Seu sistema precisa garantir que o tempo de resposta de qualquer consulta seja inferior a 2 segundos. Escreva um driver arquitetural completo para o atributo de desempenho com contexto, estímulo, resposta e medida.
- [ ] **Q2:** Qual a diferença entre critério de aceitação de uma US e uma métrica de qualidade de um driver arquitetural?
- [ ] **Q3:** Por que os drivers arquiteturais precisam ter responsável definido desde o backlog, enquanto as US funcionais não precisam?

---

## Ligações
- [[GP_05-05_Introducao_Scrum]] — estrutura da disciplina, papéis e sprints
- [[ES2_05-05_Introducao_EngSoft]] — atributos de qualidade também aparecem em ES2
- [[Drivers-Arquiteturais-ADD]] — método ADD e formato de especificação
- [[User-Story]] — template completo de US com critérios de aceitação
- [[Termo-de-Abertura]] — documento formal de abertura de projeto
- [[Rastreabilidade]] — como conectar requisito a implementação

---
*Gerado com Claude · GP · 12/05/2025*
