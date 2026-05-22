# Introdução à Engenharia de Software
**Cadeira:** Engenharia de Software II  
**Data:** 05/05/2025 | **Presença:** sim  
**Tags:** `#ES2` `#engenharia-de-software` `#manutencao` `#trade-offs` `#shift-left` `#scrum`

---

> [!warning] Contexto da aula
> Primeira aula de conteúdo da disciplina — aula introdutória sobre o que diferencia Engenharia de Software de programação simples. Professor usou o livro como base (link será disponibilizado). Próxima aula: definição detalhada do projeto.
>
> **Pesquise:** `"Software Engineering at Google"` — provável livro de referência da disciplina, dado o conteúdo discutido (shift left, trade-offs, pipelines CI/CD).

---

## Conceitos-base reativados

> [!tip] Refatoração
> Melhorar o código sem alterar sua funcionalidade externa. Mencionado como exemplo de decisão técnica que impacta mais em sistemas de longa duração do que em projetos pequenos.

> [!tip] Padrões de projeto
> Decisões de design (como os vistos em MAP) têm impacto muito maior em sistemas que vão escalar e durar anos do que em projetos de curta duração. A escolha de um padrão hoje afeta a manutenção nos próximos anos.

---

## Programação vs Engenharia de Software

A distinção central da aula — e provavelmente da disciplina inteira:

| | Programação | Engenharia de Software |
|---|---|---|
| Escopo | Resolver um problema específico | Criar solução que evolui no tempo |
| Quem | Individual | Equipe |
| Dimensão | Espaço (2D — como um quadrado) | Espaço + **Tempo** (3D — como um cubo) |
| Foco | Fazer funcionar | Fazer funcionar, manter, escalar |
| Experiência | Resolver o problema | Acompanhar o sistema em produção por anos |

> [!tip] A dimensão do tempo
> O professor usou a analogia do quadrado vs cubo. Programação tem duas dimensões. Engenharia de Software adiciona o **tempo** como terceira dimensão — e isso muda tudo. Decisões tomadas hoje têm consequências que crescem ao longo do tempo.

### Experiência real não é anos de carreira — é exposição

Um desenvolvedor com 10 anos pode ter **menos** experiência real do que um com 2 anos, se o de 10 anos nunca acompanhou um sistema em produção durante anos — com bugs, refatorações, mudanças de requisitos, atualizações de bibliotecas.

Experiência real vem de:
- Manter um sistema que está sendo usado por pessoas reais
- Resolver bugs em produção
- Fazer refatorações sem quebrar o que funciona
- Ver o sistema mudar de cara ao longo do tempo

---

## Dinâmica da disciplina

### Estrutura

- **Metodologia:** Scrum + Azure DevOps
- **Equipes:** 3 pessoas, 7 equipes (~21 alunos)
- **Avaliação:** Projetos + Seminários

### Projeto

- **3 releases** por projeto
- Na **última release**, as equipes trocam de projeto — Equipe A pega o projeto da Equipe B para continuar

> [!tip] Por que trocar de projeto?
> Simula o ambiente real: desenvolvedores frequentemente herdam código de outros. Você precisa entender um código que não escreveu, mantê-lo e evoluí-lo. É uma das experiências mais formativas da área.

### Seminários

- Por capítulos do livro
- Apresentação por equipe sorteada **na hora**
- Quem apresentou **sai do sorteio** da próxima rodada
- Todo mundo estuda — qualquer equipe pode ser chamada

> [!warning] Atenção
> Formação de equipes até **sexta-feira**. Grupos de exatamente 3 pessoas.

---

## Manutenção e custo ao longo do tempo

### Quanto mais tarde, mais caro

```
Custo de corrigir um bug:
                                        ████████ produção
                              ████ testes de integração
                    ████ testes unitários
          ██ desenvolvimento
  █ requisitos

←──────────────────────────────────────────────────→
   mais barato                              mais caro
   (mais cedo)                             (mais tarde)
```

**Lei de dependências (mencionada pelo professor):** uma atualização de biblioteca pode quebrar funcionalidades que dependem dela. Sistemas de longa duração acumulam muitas dependências — gerenciar isso é parte da engenharia.

**Exemplo da aula:** sistema com 5 anos sem mudanças. Quando foi necessário atualizar o compilador, virou um caos — precisou de muita gente, demorou muito. Lição: **mudanças pequenas e frequentes** são melhores do que uma mudança grande e rara.

### Shift Left

Conceito central: resolver problemas o mais cedo possível no processo de desenvolvimento.

```
←──── Shift Left ────

Requisitos → Desenvolvimento → Testes → Integração → Produção
    ↑
Quanto mais à esquerda você resolver, mais barato e mais fácil
```

> [!info] Pesquise
> `"Shift Left testing DevOps"` — prática fundamental em times modernos de desenvolvimento.

---

## Aspectos humanos e comunicação

> [!tip] Soft skills em ES
> A maior causa de falha em projetos de software **não é técnica** — é comunicação. Requisito mal entendido, expectativa diferente entre cliente e equipe, decisão não documentada.

Competências não técnicas essenciais:
- Comunicação clara com clientes e equipe
- Saber explicar trade-offs para pessoas sem conhecimento técnico
- Estimar tempo e custo com honestidade
- Saber dizer "se for por esse caminho, vai custar X e demorar Y"

**Analogia do professor:** cliente de uma construção — o pai quer uma quantidade de quartos, a mãe quer outra. O engenheiro não decide — mas mostra as consequências de cada escolha. É exatamente assim com software.

---

## Trade-offs e tomada de decisão

Boa engenharia não é escolher a opção mais barata — é **mostrar as consequências de cada opção** e ajudar o cliente/equipe a decidir com informação.

### 6 dimensões de custo

| Dimensão | O que é |
|---|---|
| **Financeiro** | Dinheiro direto — infraestrutura, horas de trabalho |
| **Recursos** | CPU, memória, banda — capacidade computacional |
| **Pessoal** | Tempo humano — testes, manutenção, deploys |
| **Transação** | Time-to-market — quanto tempo para chegar ao usuário |
| **Oportunidade** | O que você deixa de fazer ao escolher essa opção |
| **Social** | Privacidade, segurança, impacto nos usuários |

> [!warning] Custos não mensuráveis
> Felicidade do engenheiro, qualidade de vida do time, moral da equipe — difíceis de medir, mas reais. O professor citou isso como exemplo de custo que existe mas não aparece em planilha.

### Revisitar decisões

Decisões tomadas hoje podem precisar ser revertidas daqui a 2 meses. Isso não é falha — é parte do processo. O importante é ter **pontos de checagem** ao longo do desenvolvimento para avaliar se as decisões ainda fazem sentido.

---

## Automação e testes contínuos

### Pipeline de integração contínua (CI)

> "Se isso importa, então coloca numa pipeline de integração contínua." — professor

O que uma pipeline faz: a cada mudança no código, roda automaticamente todos os testes. Se algum teste falha, a mudança não vai para produção.

**Benefícios:**
- Mudanças mais confiáveis — você sabe imediatamente se quebrou algo
- Menos tempo perdido testando manualmente
- Reduz risco de bugs chegarem aos usuários

> [!info] Pesquise
> `"CI/CD pipeline integração contínua entrega contínua"` — fundamento de DevOps, que será usado no projeto da disciplina com Azure DevOps.

### Mudanças pequenas e frequentes > mudanças grandes e raras

- Mais fácil de testar
- Mais fácil de reverter se der errado
- Feedback mais rápido
- Menos risco acumulado

---

## Escalabilidade

Software precisa escalar com:
- **Usuários** — mais pessoas usando, mais carga
- **Dados** — mais informação armazenada e processada
- **Equipe** — mais pessoas desenvolvendo ao mesmo tempo
- **Tempo** — mais funcionalidades sendo adicionadas

Um sistema pode cair tanto por **bug de desenvolvimento** quanto por **falta de infraestrutura** — o usuário final não distingue. A reputação do produto sofre nos dois casos.

**Exemplo da aula:** Amazon — décadas de transformações, múltiplas versões, sistemas completamente diferentes por baixo mas funcionando para o usuário. Isso é escalabilidade ao longo do tempo.

---

## Flashcards

**P:** Qual a diferença fundamental entre programação e engenharia de software?  
**R:** Programação resolve um problema específico. Engenharia de software cria soluções que evoluem ao longo do tempo, envolvendo equipes, manutenção, escalabilidade e a dimensão temporal como fator central.

---

**P:** O que é Shift Left?  
**R:** Prática de resolver problemas o mais cedo possível no processo de desenvolvimento. Quanto mais cedo um bug ou problema é encontrado, mais barato e fácil é corrigi-lo.

---

**P:** Por que mudanças pequenas e frequentes são melhores que mudanças grandes e raras?  
**R:** São mais fáceis de testar, mais fáceis de reverter, geram feedback mais rápido e acumulam menos risco. Uma mudança grande depois de 5 anos sem mexer pode virar um caos.

---

**P:** Quais são as 6 dimensões de custo em engenharia de software?  
**R:** Financeiro, recursos (computacionais), pessoal (tempo humano), transação (time-to-market), oportunidade e social (privacidade/segurança).

---

**P:** Por que um desenvolvedor com 2 anos pode ter mais experiência que um com 10?  
**R:** Experiência real vem de acompanhar sistemas em produção — bugs, refatorações, mudanças de requisitos, atualizações. Se os 10 anos foram em projetos curtos sem exposição a produção de longa duração, a experiência é limitada.

---

## Questões

- [ ] **Q1:** Dê um exemplo real (pode ser da vida de alguém que você conhece ou notícia) onde a falta de testes automáticos causou um problema sério em produção.
- [ ] **Q2:** Um cliente pede uma funcionalidade que vai levar 3 meses e custar R$50k. Outra abordagem resolve 80% da necessidade em 3 semanas por R$10k. Como você apresentaria esse trade-off para o cliente?
- [ ] **Q3:** O que significa "herdar um código de outra equipe" na prática? Quais são os maiores desafios dessa situação?
- [ ] **Q4:** Por que a lei de dependências (atualização de bibliotecas pode quebrar o sistema) é um problema crescente em sistemas de longa duração?

---

## Checklist — próximas ações

- [ ] Formar equipe de 3 pessoas até sexta-feira
- [ ] Aguardar link do livro pelo professor
- [ ] Próxima aula: definição detalhada do projeto, abertura de equipes no Azure DevOps

---

## Ligações
- [[Scrum]] — metodologia usada no projeto da disciplina
- [[Azure-DevOps]] — ferramenta de gestão do projeto
- [[CI-CD]] — pipeline de integração e entrega contínua
- [[Trade-offs-Engenharia]] — tomada de decisão com múltiplas variáveis
- [[MAP_29-04_MVC_Padroes]] — padrões de projeto têm impacto direto na manutenibilidade

---
*Gerado com Claude · ES2 · 05/05/2025*
