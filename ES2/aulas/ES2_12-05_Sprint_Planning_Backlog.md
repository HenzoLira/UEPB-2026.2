# Sprint Planning na Prática — Backlog, Tarefas e Burndown
**Cadeira:** Engenharia de Software II  
**Data:** 12/05/2025 | **Presença:** sim  
**Tags:** `#ES2` `#scrum` `#sprint-planning` `#backlog` `#burndown` `#estimativa`

---

> [!warning] Contexto da aula
> Aula prática — professor demonstrou ao vivo o sistema de gestão (Wave/Azure DevOps). Pouco conteúdo teórico, muito hands-on. Transcrição com muitos loops de áudio — o resumo do Granola é mais confiável aqui.
>
> **Ação imediata:** cadastrar equipe, criar backlog e estimar tarefas no sistema antes da primeira sprint.

---

## Conceitos-base reativados

> [!tip] PBI — Product Backlog Item
> Item do backlog do produto. Representa uma funcionalidade ou requisito do sistema. Deve ser quebrado em tarefas menores e estimáveis para entrar no Sprint Backlog.

> [!tip] Sprint Backlog
> Subconjunto do Product Backlog selecionado para uma sprint específica. Contém os PBIs que a equipe se comprometeu a entregar naquele ciclo.

> [!tip] Burndown Chart
> Gráfico que mostra o trabalho restante ao longo da sprint. Eixo X = dias, eixo Y = horas restantes. A linha ideal desce linearmente do total de horas até zero no último dia.

---

## Rotação de papéis por sprint

Na ES2, os papéis não são PO/SM/QA como em GP — são **Gerente, Desenvolvedor e Testador**.

| Sprint | Gerente | Observação |
|---|---|---|
| Sprint 1 | Gabriel (exemplo) | Monitora todo o progresso |
| Sprint 2 | Luiz Felipe (exemplo) | Rotaciona obrigatoriamente |
| Sprint 3 | próximo membro | Todos passam por todos |

**Responsabilidade do Gerente:**
- Atribuir PBIs aos membros
- Monitorar progresso diário
- É cobrado pelo professor pelo andamento da sprint
- O papel deve estar documentado na documentação do processo

> [!warning] Entregas obrigatórias por sprint
> Dois documentos ao final de cada sprint:
> 1. **Documento da sprint** — o que foi planejado vs o que foi feito
> 2. **Documentação do processo** — como a equipe trabalhou, rotação de papéis, impedimentos

---

## Estrutura do backlog — como organizar

```
Product Backlog
└── PBI 1: Cadastro e Autenticação
    ├── Tarefa 1: Cadastro de Professor (4h)
    ├── Tarefa 2: Cadastro de Aluno (4h)
    ├── Tarefa 3: Cadastro de Coordenador (3h)
    └── Tarefa 4: Login/Autenticação (5h)

└── PBI 2: Gestão de Turmas
    ├── Tarefa 1: Criar turma (3h)
    └── Tarefa 2: Matricular aluno (2h)
```

**Dica do professor:** foco no processo, não no produto. A interface e as funcionalidades técnicas não são o que será avaliado — a gestão das estimativas e o processo de sprint sim.

---

## Estimativa de tempo — aprendizado iterativo

O professor foi explícito: **você vai errar nas primeiras estimativas, e tudo bem.**

```
Sprint 1: estimou 4h para cadastro → levou 7h
Sprint 2: baseado na experiência, estima 7h para tarefa similar
Sprint 3: já tem histórico, estimativa mais precisa
```

**Quando a estimativa estiver muito errada:**
- Quebrar a tarefa em partes menores
- Rever o escopo da tarefa
- Documentar o impedimento no processo

---

## Fluxo de estados das tarefas

```
To Do ──────► In Progress ──────► Done
              (Doing)
```

**Responsabilidades por estado:**
- **To Do → In Progress:** o membro que vai executar move a tarefa ao começar
- **In Progress → Done:** move quando a tarefa estiver completa
- **Atualização de horas:** nas tarefas intermediárias, registrar horas trabalhadas até o momento

**No sistema (Wave/Azure DevOps):**
- Cada tarefa tem campo de horas estimadas e horas restantes
- Atualizar horas restantes diariamente alimenta o Burndown Chart automaticamente
- Associar links e artefatos (commits, documentos) às tarefas

---

## Burndown Chart — como funciona

```
Horas
  63 |*
     | \  ← linha ideal
     |  \
     |   \
     |    *
     |     \
     |      \
     |       *
   0 |________\_____ Dias
     1  2  3  ...  último
```

**Regras:**
- Todas as tarefas devem ser cadastradas **no primeiro dia da sprint**
- Se não cadastrar no primeiro dia, o gráfico começa errado e não reflete a realidade
- O objetivo é que o gráfico siga próximo à linha ideal
- Gráfico "flat" (horizontal) significa que ninguém está trabalhando ou registrando progresso

> [!warning] Cadastrar tudo no dia 1
> Se as tarefas não estiverem cadastradas no primeiro dia, o Burndown não decrementa corretamente e o professor não consegue acompanhar o progresso. Isso impacta a avaliação.

---

## Como usar o sistema na prática

### Criar um PBI
1. Entrar no projeto no Wave/Azure DevOps
2. Acessar a aba Sprints
3. Criar novo PBI (ex: "Cadastro e Autenticação")
4. Definir sprint de início

### Criar tarefas dentro do PBI
1. Dentro do PBI, criar tarefas filhas
2. Para cada tarefa: definir nome, horas estimadas, responsável
3. Atribuir ao membro que vai executar
4. Atribuir monitoramento ao gerente da sprint

### Acompanhar progresso
1. Mover tarefa para "In Progress" ao começar
2. Atualizar horas restantes diariamente
3. Mover para "Done" ao concluir
4. Adicionar links de artefatos (commits, PRs, documentos)

---

## Flashcards

**P:** O que é um Burndown Chart e para que serve?  
**R:** Gráfico que mostra o trabalho restante ao longo da sprint. Eixo X = dias, eixo Y = horas restantes. Permite visualizar se a equipe está no ritmo certo para entregar tudo no prazo.

---

**P:** Por que todas as tarefas devem ser cadastradas no primeiro dia da sprint?  
**R:** Porque o Burndown Chart só funciona corretamente se todas as horas estiverem registradas desde o início. Cadastrar depois distorce o gráfico e impede o acompanhamento real do progresso.

---

**P:** O que é avaliado no projeto de ES2 — o produto ou o processo?  
**R:** O processo. O professor não avalia interface ou qualidade técnica das funcionalidades. O foco é na gestão das estimativas, rotação de papéis, documentação do processo e uso correto do sistema.

---

**P:** Como funciona a estimativa iterativa de tarefas?  
**R:** Você estima nas primeiras sprints e inevitavelmente erra. Com base no histórico, as estimativas ficam mais precisas ao longo do tempo. Se uma tarefa levou mais tempo do que o estimado, ajusta-se nas próximas ou quebra-se em partes menores.

---

## Questões

- [ ] **Q1:** Se uma tarefa foi estimada em 4 horas mas já levou 6 horas e ainda não terminou, o que você deve fazer? Qual o impacto no Burndown?
- [ ] **Q2:** Qual a diferença entre PBI e tarefa no backlog? Em que nível cada um é gerenciado?
- [ ] **Q3:** Se o Burndown Chart está "flat" (horizontal) nos primeiros dias, o que isso indica? Quais as possíveis causas?

---

## Checklist — ações imediatas

- [ ] Formar equipe de 3 pessoas e definir papel do primeiro gerente
- [ ] Criar projeto no Wave/Azure DevOps e compartilhar com professor
- [ ] Cadastrar Product Backlog completo com PBIs
- [ ] Quebrar PBIs em tarefas com estimativas de horas
- [ ] Atribuir tarefas aos membros da equipe
- [ ] Configurar primeira sprint com datas corretas
- [ ] Verificar se Burndown Chart está configurado e funcionando

---

## Ligações
- [[ES2_05-05_Introducao_EngSoft]] — aula anterior: fundamentos de ES, shift left, trade-offs
- [[GP_05-05_Introducao_Scrum]] — GP também usa Scrum — papéis e cerimônias se complementam
- [[Azure-DevOps]] — ferramenta usada na disciplina
- [[Burndown-Chart]] — aprofundamento do gráfico de acompanhamento
- [[Estimativa-Agil]] — técnicas de estimativa em projetos ágeis

---
*Gerado com Claude · ES2 · 12/05/2025*
