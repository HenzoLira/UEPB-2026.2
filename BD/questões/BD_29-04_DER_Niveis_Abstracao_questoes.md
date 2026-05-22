# Questões — DER e Níveis de Abstração
**Cadeira:** Banco de Dados  
**Aula:** [[BD_29-04_DER_Niveis_Abstracao]]  
**Data:** 29/04/2025  
**Tags:** `#BD` `#questoes` `#DER` `#niveis-de-abstracao`

---

## Questões objetivas

- [ ] Q1: Qual nível de abstração é responsável por representar o "quê" armazenar, independente do SGBD? (a) Físico (b) Lógico (c) Conceitual (d) Visão
- [ ] Q2: Qual ferramenta é usada no nível conceitual do projeto de banco de dados? (a) SQL (b) DER (c) Tabelas relacionais (d) Índices
- [ ] Q3: O que diferencia uma entidade fraca de uma entidade comum no DER? (a) Não possui atributos (b) Não tem existência independente — depende de outra entidade (c) Possui cardinalidade N:N (d) É representada por um losango

---

## Questões dissertativas

- [ ] D1: Desenhe o DER de um sistema simples com as entidades Aluno, Disciplina e Turma. Defina cardinalidades (mínimo e máximo) e identifique os atributos identificadores de cada entidade.
- [ ] D2: Por que um relacionamento N:N gera obrigatoriamente uma terceira tabela no projeto lógico? Explique com um exemplo concreto e mostre como ficaria essa tabela.
- [ ] D3: Um funcionário pode trabalhar em zero projetos `(0,N)` mas um projeto precisa de pelo menos um funcionário `(1,N)`. O que isso significa semanticamente para o sistema? Qual a implicação prática no projeto lógico?
- [ ] D4: Qual a diferença entre entidade fraca e o "lado fraco" de um relacionamento 1:1? Em que situação cada um aparece?

---

## Gabarito

> [!note] Revelar apenas após tentar responder

**Q1:** (c) Conceitual — o nível conceitual captura *o quê* armazenar por meio do DER, sem preocupação com tecnologia.  
**Q2:** (b) DER — Diagrama de Entidade e Relacionamento é a ferramenta do nível conceitual.  
**Q3:** (b) Entidade fraca não tem existência independente — sua identidade depende de outra entidade (a forte). É representada por retângulo duplo.

**D1:** DER deve conter Aluno (matricula sublinhada, nome), Disciplina (codigo sublinhado, nome, carga_horaria), Turma (codigo sublinhado, semestre) com relacionamentos: Aluno `(0,N)` matriculado em `(1,N)` Turma; Turma `(1,1)` referente a `(1,1)` Disciplina. O relacionamento Aluno-Turma é N:N e gerará tabela intermediária no projeto lógico.  
**D2:** No N:N, cada registro de A pode se associar a vários de B e vice-versa. Uma chave estrangeira em qualquer dos lados geraria redundância e violação de 1FN. A terceira tabela (tabela de junção) registra cada par (A, B) individualmente. Ex: Funcionário ↔ Projeto gera tabela `trabalha_em(matricula_func, num_projeto, num_horas)`.  
**D3:** Semanticamente: todo projeto precisa de ao menos um responsável (mínimo 1 do lado Projeto), mas um funcionário pode estar sem projeto (mínimo 0 do lado Funcionário). No projeto lógico, a restrição `(1,N)` do lado Projeto implica que não se pode inserir um projeto sem associá-lo a pelo menos um funcionário — restrição de integridade a ser garantida pela aplicação ou trigger.  
**D4:** Entidade fraca é uma entidade que não possui chave própria suficiente para se identificar — depende da chave da entidade forte (ex: Dependente depende de Funcionário). O "lado fraco" do 1:1 é apenas o lado onde a chave estrangeira será inserida no projeto lógico, sem implicar dependência existencial — a entidade continua existindo sem o relacionamento.

---
*Gerado pelo agente Cowork · 21/05/2026*
