# Questões — DER Avançado — Atributos, Herança e Agregação
**Cadeira:** Banco de Dados  
**Aula:** [[BD_04-05_DER_Avancado]]  
**Data:** 04/05/2025  
**Tags:** `#BD` `#questoes` `#DER` `#atributos` `#heranca` `#agregacao`

---

## Questões objetivas

- [ ] Q1: Um atributo tracejado no DER representa: (a) Atributo multivalorado (b) Atributo derivado (c) Atributo composto (d) Atributo identificador
- [ ] Q2: Qual notação é usada no DER para indicar que uma herança é disjunta? (a) Letra `o` no círculo (b) Letra `d` no círculo (c) Retângulo duplo (d) Elipse sublinhada
- [ ] Q3: Quando usar agregação no DER em vez de um relacionamento simples? (a) Quando há atributos no relacionamento (b) Quando uma entidade precisa se relacionar com um relacionamento (c) Quando a cardinalidade é N:N (d) Quando há herança entre entidades

---

## Questões dissertativas

- [ ] D1: Um funcionário pode ter vários telefones e cada telefone é composto por DDD e número. Como representar isso corretamente no DER? Como ficaria no projeto lógico relacional?
- [ ] D2: No projeto da agência de turismo, pontos turísticos só podem ser Igreja, Casa de Shows ou Museu — todo ponto é exatamente um dos três tipos e não pode ser dois ao mesmo tempo. Qual tipo de herança (completa/parcial + disjunta/sobreposição) deve ser usado? Justifique.
- [ ] D3: Por que a prescrição médica exige agregação e não apenas um relacionamento ternário entre Médico, Paciente e Prescrição? Qual é a diferença semântica entre as duas abordagens?
- [ ] D4: Qual a diferença prática entre `ON DELETE CASCADE` e `ON DELETE SET NULL` em SQL? Dê um exemplo de situação do DER que justifica cada um.

---

## Gabarito

> [!note] Revelar apenas após tentar responder

**Q1:** (b) Atributo derivado — elipse tracejada indica que o valor é calculado a partir de outros atributos, não deve ser armazenado como coluna.  
**Q2:** (b) Letra `d` no círculo — `d` de *disjoint* (disjunta), significando que cada instância pertence a no máximo um subtipo. `o` seria sobreposição (*overlap*).  
**Q3:** (b) Quando uma entidade precisa se relacionar com um relacionamento — a agregação "embrulha" o relacionamento tornando-o tratável como entidade.

**D1:** No DER: telefone é atributo **multivalorado** (elipse dupla) **e composto** (sub-elipses DDD e número). No projeto lógico: vira tabela separada `Telefone(matricula_func FK, ddd, numero)`, com a chave estrangeira do funcionário. A chave primária dessa tabela seria `(matricula_func, ddd, numero)` ou um id gerado.  
**D2:** Herança **completa** (todo ponto turístico é obrigatoriamente um dos três tipos — não pode existir ponto genérico) e **disjunta** (não pode ser Igreja e Museu ao mesmo tempo). Notação no DER: círculo com `d` (disjoint) e linha dupla indicando completude.  
**D3:** No relacionamento ternário, Prescrição seria uma entidade que se conecta diretamente a Médico e Paciente — semanticamente diz que a prescrição envolve médico e paciente separadamente. Com agregação, a Prescrição se conecta à *consulta* (o evento que envolve médico e paciente juntos) — semanticamente correto, pois a prescrição nasce desse encontro específico, não de médico ou paciente isoladamente.  
**D4:** `CASCADE`: quando o pai é deletado, os filhos também são deletados automaticamente. Aplica-se quando o filho é entidade fraca — ex: deletar Funcionário deleta seus Dependentes (dependente não existe sem o funcionário). `SET NULL`: quando o pai é deletado, a chave estrangeira do filho vira NULL. Aplica-se quando o filho tem existência independente — ex: deletar o Gerente de um Departamento não deleta o Departamento, apenas remove a referência ao gerente.

---
*Gerado pelo agente Cowork · 21/05/2026*
