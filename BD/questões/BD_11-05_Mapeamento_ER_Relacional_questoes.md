# Questões — Mapeamento ER → Relacional — Algoritmo de Transformação
**Cadeira:** Banco de Dados  
**Aula:** [[BD_11-05_Mapeamento_ER_Relacional]]  
**Data:** 11/05/2025  
**Tags:** `#BD` `#questoes` `#mapeamento` `#modelo-relacional` `#algoritmo`

---

## Questões objetivas

- [ ] Q1: No algoritmo de mapeamento, como é tratado um atributo composto (ex: endereço = rua + cidade + CEP)? (a) Vira uma tabela separada (b) É ignorado no modelo relacional (c) Suas partes são "achatadas" como colunas na mesma tabela (d) Vira uma entidade fraca
- [ ] Q2: Em um relacionamento 1:N, onde sempre vai a chave estrangeira? (a) No lado 1 (b) No lado N (c) Em tabela intermediária (d) Depende da cardinalidade mínima
- [ ] Q3: Qual é a chave primária de uma entidade fraca no modelo relacional? (a) Apenas o atributo identificador próprio (b) Apenas a FK da entidade forte (c) FK da entidade forte + atributo identificador próprio (d) Uma nova PK gerada pelo SGBD
- [ ] Q4: Um relacionamento N:N entre Aluno e Disciplina com atributo `nota` gera quantas tabelas no modelo relacional? (a) 2 (b) 3 (c) 4 (d) Depende
- [ ] Q5: O que é o princípio da isolação em transações? (a) Cada tabela é isolada das outras por chaves estrangeiras (b) Cada transação executa como se o banco fosse exclusivo para ela (c) Transações não podem ser revertidas (d) Apenas um usuário pode acessar o banco por vez

---

## Questões dissertativas

- [ ] D1: Dado o DER: `Aluno (0,N) — se_matricula — (1,N) Turma` com atributo `data_matricula` no relacionamento. Mapeie para o modelo relacional com notação lógica, indicando PKs, FKs e obrigatoriedade.
- [ ] D2: Um departamento tem atributo multivalorado `telefone` e atributo composto `endereco (rua, numero, cidade)`. Mostre o mapeamento completo. Quantas tabelas são geradas e por quê?

---

## Gabarito

> [!note] Tente responder antes de revelar

**Q1:** (c) Atributo composto é "achatado" — cada parte vira uma coluna separada dentro da própria tabela da entidade. Não cria tabela nova.  
**Q2:** (b) No lado N — regra fixa, sem exceção. Em 1:N, a FK vai sempre para o lado "muitos".  
**Q3:** (c) PK composta: FK da entidade forte + atributo identificador próprio. O atributo sozinho não basta porque dois registros de entidades fortes diferentes podem ter entidades fracas com o mesmo identificador.  
**Q4:** (b) 3 tabelas: Aluno, Disciplina e a tabela intermediária (ex: Matricula) com FK para cada uma e o atributo `nota`.  
**Q5:** (b) Isolação garante que cada transação executa como se fosse a única no banco — outras transações não veem suas alterações até ela ser concluída (commit).

**D1:** `Aluno(cod_aluno, nome*, ...)` — cod_aluno PK. `Turma(cod_turma, semestre*, ...)` — cod_turma PK. `Se_Matricula(#cod_aluno*, #cod_turma*, data_matricula*)` — PK composta por cod_aluno FK obrigatória + cod_turma FK obrigatória; data_matricula obrigatória; cod_aluno pode ser (0,N) então a FK do lado Aluno é obrigatória na tabela intermediária, mas Aluno pode existir sem matrícula.  
**D2:** 3 tabelas geradas. (1) `Departamento(cod_depto, nome*, endereco_rua, endereco_numero, endereco_cidade)` — atributo composto endereço é achatado em colunas. (2) `Telefone(#cod_depto*, numero_tel*)` — atributo multivalorado vira tabela separada com FK obrigatória para Departamento; PK pode ser (cod_depto, numero_tel). O composto não vira tabela nova; o multivalorado sempre vira.

---
*Gerado pelo agente Cowork · BD · 21/05/2026*
