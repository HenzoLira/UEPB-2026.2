# Questões — Escopo do Projeto — Plano de Trabalho, Backlog e Termo de Abertura
**Cadeira:** Gerência de Projetos  
**Aula:** [[GP_12-05_Escopo_Artefatos]]  
**Data:** 12/05/2025  
**Tags:** `#GP` `#questoes` `#escopo` `#backlog` `#termo-de-abertura` `#drivers-arquiteturais`

---

## Questões objetivas

- [ ] Q1: Quantos drivers arquiteturais são necessários por projeto (3 membros, 3 atributos de qualidade)? (a) 3 (b) 6 (c) 9 (d) 12
- [ ] Q2: Qual é o formato correto de especificação de um driver arquitetural? (a) Título + descrição + prioridade (b) Contexto + estímulo + resposta + medida de reação (c) User story + critérios de aceitação (d) Nome + responsável + prazo
- [ ] Q3: O que NÃO é necessário nas User Stories no momento do backlog inicial? (a) Título (b) Descrição no formato Como/Quero/Para (c) Responsável e estimativa de horas (d) Critérios de aceitação
- [ ] Q4: O Termo de Abertura difere do Plano de Trabalho porque: (a) O Termo é enviado ao professor; o Plano fica interno (b) O Termo é o contrato formal consolidado, com seções adicionais de qualidade, risco e infraestrutura (c) O Termo é feito antes do Plano (d) São a mesma coisa com nomes diferentes
- [ ] Q5: O que é rastreabilidade no contexto do projeto? (a) Monitorar a localização dos membros da equipe (b) Capacidade de conectar um requisito especificado à sua implementação no código (c) Registrar impedimentos na lista de bloqueios (d) Documentar o histórico de commits

---

## Questões dissertativas

- [ ] D1: Seu sistema precisa garantir que o tempo de resposta de qualquer consulta seja inferior a 2 segundos para 99% das requisições. Escreva um driver arquitetural completo (AD) com os 4 campos obrigatórios: contexto, estímulo, resposta e medida de reação.
- [ ] D2: Qual a diferença prática entre critério de aceitação de uma User Story e a medida de reação de um driver arquitetural? Por que os drivers precisam ter responsável desde o backlog, enquanto as US funcionais não?

---

## Gabarito

> [!note] Tente responder antes de revelar

**Q1:** (c) 9 drivers — 3 atributos × 3 membros. Cada membro especifica 1 driver por atributo de qualidade e é responsável por implementá-lo.  
**Q2:** (b) Contexto (situação que dispara), estímulo (evento específico), resposta (comportamento esperado do sistema) e medida de reação (como verificar quantitativamente). É o formato do método ADD.  
**Q3:** (c) Responsável e estimativa de horas não são necessários nas US funcionais nesta fase — serão definidos no refinamento sprint a sprint. Exceção: drivers arquiteturais (AD) já exigem responsável desde o backlog.  
**Q4:** (b) O Termo de Abertura é o contrato formal que consolida tudo, com seções adicionais que serão preenchidas ao longo das aulas de qualidade e risco. O Plano de Trabalho é a proposta inicial enviada para aprovação.  
**Q5:** (b) Rastreabilidade é a capacidade de conectar requisito à implementação — você consegue apontar no código exatamente qual trecho implementa qual US ou AD. Essencial para auditoria e para o professor verificar a entrega.

**D1:** `AD01 — Atributo: Desempenho` / `Contexto:` Usuário autenticado realiza consulta de dados em horário de pico do sistema (entre 12h e 14h) com 50 usuários simultâneos. / `Estímulo:` Requisição HTTP GET para rota de consulta com parâmetros de busca. / `Resposta:` O sistema processa a consulta e retorna os dados solicitados com status 200. / `Medida de reação:` 99% das requisições retornam em menos de 2 segundos, medido por ferramenta de monitoramento (JMeter ou similar) durante teste de carga. / `Responsável: [nome do membro]`.  
**D2:** Critério de aceitação valida o comportamento funcional — "o sistema deve permitir que o usuário cadastre um produto com nome, preço e categoria". Medida de reação valida atributo de qualidade de forma mensurável — "100% das rotas protegidas retornam 401 em menos de 200ms". Os ADs têm responsável desde o início porque cada membro precisa projetar e implementar os mecanismos arquiteturais correspondentes desde a primeira sprint; a rastreabilidade entre o AD especificado e o código implementado é obrigatória e verificada ao longo de todas as releases.

---
*Gerado pelo agente Cowork · GP · 21/05/2026*
