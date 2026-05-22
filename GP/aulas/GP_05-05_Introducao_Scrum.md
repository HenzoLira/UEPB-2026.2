# Introdução à Gerência de Projetos — Scrum e Estrutura da Disciplina
**Cadeira:** Gerência de Projetos  
**Data:** 05/05/2025 | **Presença:** sim  
**Tags:** `#GP` `#scrum` `#sprint` `#product-owner` `#scrum-master` `#QA` `#gestao-projetos`

---

> [!warning] Contexto da aula
> Primeira aula de conteúdo da disciplina — apresentação da dinâmica do curso, papéis do Scrum e estrutura de avaliação. Próxima aula: definição detalhada dos projetos e formação de equipes.
>
> **Pesquise:** `"Scrum Guide 2020"` — documento oficial do Scrum, gratuito, em português. É a base teórica da disciplina.

---

## Conceitos-base reativados

> [!tip] Scrum
> Framework ágil de gestão de projetos. Divide o desenvolvimento em ciclos curtos chamados sprints, com papéis definidos, cerimônias fixas e artefatos específicos. Focado em entrega contínua de valor e adaptação rápida a mudanças.

> [!tip] Backlog
> Lista priorizada de tudo que precisa ser feito no projeto. O **Product Backlog** é o backlog geral do produto. O **Sprint Backlog** é o subconjunto selecionado para aquela sprint específica.

> [!tip] User Story (US)
> Forma de descrever requisitos do ponto de vista do usuário. Formato típico: "Como [tipo de usuário], quero [funcionalidade] para [benefício]." Acompanhada de critérios de aceitação.

---

## Estrutura de avaliação da disciplina

```
4 NOTAS (uma por release)
         │
         ├── Nota do Papel    → 2 pontos  (COMO você executou seu papel)
         └── Nota do Produto  → 8 pontos  (O QUE foi entregue)
```

### Sprints e Releases

```
Release 1 ──── Sprint 1 + Sprint 2
Release 2 ──── Sprint 3 + Sprint 4
Release 3 ──── Sprint 5 + Sprint 6
```

- Cada sprint dura aproximadamente **10 dias**
- Papéis **rotativos a cada release** — todo mundo passa por todos os papéis
- **Sprint 1 é a única** onde não precisa apresentar código funcional
- A partir da Sprint 2: código funcional obrigatório em todo Sprint Review

> [!warning] Regra absoluta
> **Toda apresentação exige a equipe completa.** Se um membro faltar, a equipe não apresenta. Sem exceções — nem Sprint Planning, nem Sprint Review, nem Release.

---

## Os 3 papéis do Scrum

### Product Owner (PO)
**Responsável por tudo relacionado ao produto.**

| Responsabilidade | Detalhes |
|---|---|
| Definir User Stories | Especifica os requisitos do sistema |
| Arquitetura do sistema | Define como o sistema será estruturado |
| Comunicação com cliente | Entende e traduz necessidades do cliente |
| Apresentar o produto | Lidera apresentações de Release |

> [!tip] PO não é gerente de projeto
> O professor fez questão de distinguir: PO (Product Owner) é o dono do produto — conhece o que precisa ser feito. Gerente de projeto é mais amplo — envolve RH, financeiro, contratos, infraestrutura. Na disciplina, o PO faz o papel de gerente de projeto de forma simplificada.

### Scrum Master (SM)
**Responsável por tudo relacionado ao processo.**

| Responsabilidade | Detalhes |
|---|---|
| Organizar Jira/Azure | Garante que ferramentas estão configuradas e preenchidas |
| Coordenar Sprint Planning | Garante que o planejamento está organizado para apresentar |
| Gerir impedimentos | Lista e documenta o que está bloqueando o time |
| Lista de impedimentos | Documenta por que algo não foi feito |

> [!warning] Responsabilidade do SM
> Se na apresentação faltou associar uma tarefa, ou a lista de impedimentos está vazia — a culpa é do SM. Mesmo que todos devam contribuir, o SM é o responsável por garantir que está tudo preenchido.

### QA (Quality Assurance)
**Responsável por garantir qualidade em tudo que é entregue.**

| Responsabilidade | Detalhes |
|---|---|
| Verificar especificações | US seguem o template correto com critérios de aceitação |
| Validar documentação | Arquitetura documentada com todas as informações necessárias |
| Avaliar qualidade do código | Evitar código monolítico, seguir boas práticas |
| Métricas de qualidade | Define e acompanha métricas ao longo das sprints |
| Apresentar riscos | No Sprint Review: quais riscos foram mitigados e quais não foram |

---

## Cerimônias do Scrum na disciplina

### Sprint Planning
**Quem apresenta:** Scrum Master  
**O que apresenta:** planejamento completo da sprint

Conteúdo obrigatório:
- Quais US foram selecionadas do backlog
- Estimativa de esforço para cada US
- Quem vai fazer o quê

### Desenvolvimento (~10 dias)
- Período sem aulas presenciais
- Equipe se organiza de forma autônoma
- Reuniões semanais recomendadas para acompanhar progresso

### Sprint Review
**Quem apresenta cada parte:**

| Parte | Responsável |
|---|---|
| O que foi feito / não foi feito (produto) | PO |
| Jira/Azure, processo, impedimentos | Scrum Master |
| Riscos mitigados, métricas de qualidade | QA |

### Retrospectiva
Acontece junto com o Sprint Review (por limitação de tempo da disciplina).

Três perguntas que a equipe responde:
1. **O que deu certo** nessa sprint?
2. **O que deu errado** e por que?
3. **O que pode ser melhorado** na próxima sprint?

> [!warning] Retrospectiva não é opcional
> "Deu tudo certo" não é resposta aceitável. Sempre existe algo a melhorar. O professor vai cobrar reflexão real sobre o processo.

---

## Artefatos do Scrum na disciplina

### Definition of Done (Definição de Feito)
Contrato entre equipe e cliente — o que será entregue ao final da sprint.

- Elaborado pelo **SM junto com o PO**
- Não é só lista de funcionalidades — inclui critérios de qualidade, documentação, testes
- Apresentado no Sprint Planning
- Revisado no Sprint Review (o que foi feito vs o que foi planejado)

### Backlog da Sprint
- Subconjunto do Product Backlog selecionado para aquela sprint
- Deve estar organizado no Jira ou Azure DevOps
- Responsabilidade do SM garantir que está preenchido e priorizado

### Lista de Impedimentos
- Registrada no Jira/Azure
- Para cada item não feito: qual foi o impedimento real
- Desculpas inaceitáveis: "não tive tempo", "estava estudando outra matéria", "estava trabalhando"
- Impedimentos válidos: tecnologia causou atrasos, membro saiu da equipe, divisão de tarefas mal feita

---

## Diagrama de fluxo — uma sprint completa

```mermaid
graph LR
    A[Product Backlog] --> B[Sprint Planning]
    B --> C[Sprint Backlog]
    C --> D[Desenvolvimento ~10 dias]
    D --> E[Sprint Review]
    E --> F[Retrospectiva]
    F --> G{Última sprint?}
    G -- Não --> B
    G -- Sim --> H[Release Final]
```

---

## Gerenciamento de Risco e Qualidade

O professor mencionou que haverá aulas específicas sobre cada área. Por ora:

**Áreas que serão gerenciadas:**
- **Escopo** → saída: Termo de Abertura + Product Backlog
- **Risco** → identificar, classificar e mitigar riscos ao longo das sprints
- **Qualidade** → atributos de qualidade definidos pelo QA com métricas acompanhadas sprint a sprint

> [!info] Pesquise
> `"Termo de abertura de projeto PMBOK"` — documento que formaliza o início do projeto, define escopo macro, entregas e partes envolvidas. Será o primeiro artefato entregue.

**Atributos de qualidade** serão os mesmos estudados em Engenharia de Software (disponibilidade, desempenho, segurança, etc.) — mas aplicados do ponto de vista de gerência, não de arquitetura.

---

## Tecnologias permitidas

| Permitido | Não permitido |
|---|---|
| Java | Node.js |
| Python | — |
| JavaScript (front) | — |
| Banco de dados relacional | Banco NoSQL |
| Spring Boot, Flask, Express | — |

---

## Termo de Abertura do Projeto

Substituiu o tradicional Documento de Visão (usado em metodologias clássicas). Funciona como um contrato com o cliente.

Deve conter:
- User Stories macro (épicos)
- Escopo do projeto
- Cronograma de entregas (releases)
- Forma de entrega
- Equipe e papéis

---

## Flashcards

**P:** Qual a diferença entre Product Owner e Scrum Master?  
**R:** PO é responsável pelo produto — define o que será feito (requisitos, arquitetura, comunicação com cliente). SM é responsável pelo processo — garante que o framework Scrum está sendo seguido corretamente (ferramentas, cerimônias, impedimentos documentados).

---

**P:** O que é Definition of Done?  
**R:** Contrato entre equipe e cliente definindo o que será entregue ao final da sprint — inclui funcionalidades, qualidade, documentação e testes. Elaborado pelo SM com o PO no Sprint Planning e revisado no Sprint Review.

---

**P:** Por que os papéis rotacionam a cada release?  
**R:** Para que todos os membros da equipe desenvolvam experiência em todas as responsabilidades — PO, SM e QA. A avaliação individual depende do desempenho em cada papel.

---

**P:** Quais são as três perguntas da retrospectiva?  
**R:** O que deu certo? O que deu errado e por quê? O que pode ser melhorado na próxima sprint?

---

**P:** A partir de qual sprint é obrigatório apresentar código funcional?  
**R:** A partir da Sprint 2. A Sprint 1 é a única onde não há obrigação de código funcionando.

---

## Questões

- [ ] **Q1:** Um membro da equipe não preencheu suas tarefas no Jira antes do Sprint Review. Quem é o responsável por isso formalmente? O que deveria ter acontecido para evitar?
- [ ] **Q2:** Qual a diferença prática entre Sprint Review e Retrospectiva? Por que são dois momentos diferentes na teoria mas um só na disciplina?
- [ ] **Q3:** Por que "estava estudando para outra disciplina" não é um impedimento válido no contexto de gerência de projetos?
- [ ] **Q4:** Se a equipe tem 3 pessoas e 3 releases, como ficaria a rotação de papéis para garantir que todos passem por todos os papéis?

---

## Checklist — próximas ações

- [ ] Formar equipe de 3 pessoas
- [ ] Definir ideia de projeto (sugestões: sistema para academia, PDV para loja)
- [ ] Criar conta no Jira ou Azure DevOps
- [ ] Compartilhar acesso com o professor e monitores
- [ ] Aguardar cronograma detalhado com datas das sprints

---

## Ligações
- [[Scrum]] — framework completo: papéis, cerimônias, artefatos
- [[Azure-DevOps]] — ferramenta de gestão usada na disciplina
- [[Jira]] — ferramenta alternativa ao Azure
- [[Termo-de-Abertura]] — primeiro artefato a ser entregue
- [[Definition-of-Done]] — artefato central de cada sprint
- [[ES2_05-05_Introducao_EngSoft]] — ES2 também usa Scrum — conteúdos se complementam

---
*Gerado com Claude · GP · 05/05/2025*
