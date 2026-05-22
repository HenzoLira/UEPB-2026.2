# Questões — Introdução à Engenharia de Software
**Cadeira:** Engenharia de Software 2  
**Aula:** [[ES2_05-05_Introducao_EngSoft]]  
**Data:** 05/05/2025  
**Tags:** `#ES2` `#questoes` `#engenharia-de-software` `#shift-left` `#trade-offs` `#manutencao`

---

## Questões objetivas

- [ ] Q1: Qual é a principal diferença entre programação e engenharia de software, segundo a aula? (a) A linguagem utilizada (b) A adição da dimensão do tempo — criação de soluções que evoluem (c) O tamanho da equipe (d) O uso de padrões de projeto
- [ ] Q2: O conceito de "Shift Left" se refere a: (a) Mover o deploy para servidores à esquerda geograficamente (b) Resolver problemas o mais cedo possível no processo de desenvolvimento (c) Priorizar funcionalidades do lado esquerdo da interface (d) Reduzir o número de testes em produção
- [ ] Q3: Qual das 6 dimensões de custo representa "o que você deixa de fazer ao escolher uma opção"? (a) Custo social (b) Custo pessoal (c) Custo de oportunidade (d) Custo de transação

---

## Questões dissertativas

- [ ] D1: Dê um exemplo real (pode ser de notícia ou de alguém que você conhece) onde a ausência de testes automáticos causou um problema sério em produção. O que poderia ter sido feito de forma diferente?
- [ ] D2: Um cliente pede uma funcionalidade que vai levar 3 meses e custar R$50k. Outra abordagem resolve 80% da necessidade em 3 semanas por R$10k. Como você apresentaria esse trade-off para o cliente, considerando as 6 dimensões de custo da aula?
- [ ] D3: O que significa na prática "herdar um código de outra equipe"? Quais são os maiores desafios técnicos e humanos dessa situação? Como a disciplina de ES2 vai simular isso no projeto?
- [ ] D4: Por que a "lei de dependências" (atualização de bibliotecas pode quebrar o sistema) é um problema crescente em sistemas de longa duração? Que prática discutida na aula ajuda a mitigar esse risco?

---

## Gabarito

> [!note] Revelar apenas após tentar responder

**Q1:** (b) A dimensão do tempo — engenharia de software adiciona o tempo como terceira dimensão. Programação resolve um problema; ES cria soluções que precisam evoluir, ser mantidas e escaladas.  
**Q2:** (b) Shift Left é a prática de resolver problemas o mais cedo possível — quanto mais à esquerda no pipeline (requisitos, desenvolvimento), mais barato e mais fácil é corrigir.  
**Q3:** (c) Custo de oportunidade — o que você abre mão ao fazer uma escolha. Se você investe 3 meses em uma funcionalidade, o custo de oportunidade são todas as outras coisas que não foram feitas nesse período.

**D1:** Resposta pessoal — exemplos válidos incluem o bug do iOS 6 Maps (apple lançou sem testes suficientes em produção), falhas em deploys de bancos, sistemas hospitalares. O ponto central: testes automáticos detectariam o problema antes de chegar aos usuários. Com CI/CD, cada mudança seria validada antes do deploy.  
**D2:** Apresentar as duas opções com suas implicações em cada dimensão: (financeiro) R$50k vs R$10k; (transação) 3 meses vs 3 semanas de time-to-market; (oportunidade) o que mais pode ser feito com os 2 meses e R$40k restantes; (social) a solução de 80% impacta negativamente algum grupo de usuários? A decisão é do cliente — o engenheiro mostra as consequências, não decide.  
**D3:** Desafios técnicos: entender código sem documentação, dependências não documentadas, padrões diferentes do que você usaria. Desafios humanos: não criticar decisões passadas, entender o contexto em que foram tomadas. Na ES2: na última release, equipes trocam de projeto — a Equipe A pega o projeto da Equipe B para continuar desenvolvendo. Simula exatamente essa situação real.  
**D4:** Sistemas com muitas dependências acumulam "dívida de atualização" — cada biblioteca tem sua própria versão e ciclo de vida. Ao ficar anos sem atualizar, uma mudança forçada (como trocar o compilador) exige atualizar tudo de uma vez, causando conflitos em cadeia. A prática que mitiga: mudanças pequenas e frequentes — atualizar dependências gradualmente, com testes automáticos validando cada passo.

---
*Gerado pelo agente Cowork · 21/05/2026*
