# Questões — Modelo Relacional — Fundamentos e Integridade
**Cadeira:** Banco de Dados  
**Aula:** [[BD_06-05_Modelo_Relacional]]  
**Data:** 06/05/2025  
**Tags:** `#BD` `#questoes` `#modelo-relacional` `#chave-primaria` `#integridade`

---

## Questões objetivas

- [ ] Q1: No modelo relacional, o que significa "relação"? (a) Associação entre entidades, como no DER (b) Tabela — estrutura que armazena dados (c) Chave estrangeira entre duas tabelas (d) Relacionamento N:N
- [ ] Q2: Qual regra de integridade garante que nenhum valor de chave primária pode ser nulo? (a) Integridade referencial (b) Integridade de chave (c) Integridade de entidade (d) Integridade de domínio
- [ ] Q3: Por que evitar CPF como chave primária? (a) CPF é muito longo para índice (b) CPF tem domínio externo ao SGBD e pode mudar por decisão externa (c) CPF não é único entre pessoas (d) SGBD não suporta CHAR(11) como PK
- [ ] Q4: Qual é a diferença entre superchave e chave candidata? (a) Superchave é chave de tabela secundária; candidata é a principal (b) Superchave pode ter atributos redundantes; candidata é mínima (c) Superchave identifica tuplas; candidata não (d) São sinônimos
- [ ] Q5: O comportamento `ON DELETE CASCADE` deve ser usado com cautela porque: (a) Causa lentidão no SGBD (b) Impede deleção de registros (c) Pode apagar dados em cadeia sem o desenvolvedor perceber (d) Não é suportado por todos os SGBDs

---

## Questões dissertativas

- [ ] D1: Uma tabela de Pedidos tem chave estrangeira para a tabela Cliente. Se você deletar um Cliente que possui pedidos associados, o que acontece com cada comportamento: RESTRICT, CASCADE e SET NULL? Qual seria mais apropriado semanticamente nesse caso?
- [ ] D2: Crie o esquema lógico (notação `NomeDaRelacao(atributos)`) para as entidades Produto e Categoria, onde um produto pertence a uma categoria. Defina chaves primárias, chave estrangeira e indique quais atributos são obrigatórios.

---

## Gabarito

> [!note] Tente responder antes de revelar

**Q1:** (b) No modelo relacional, "relação" é sinônimo de tabela — conceito matemático da teoria de conjuntos. Não confundir com "relacionamento" do DER.  
**Q2:** (c) Integridade de entidade — garante que a PK nunca é nula. A PK identifica tuplas, portanto não pode ser indefinida.  
**Q3:** (b) CPF tem domínio externo — uma mudança no formato pelo governo poderia quebrar todas as chaves primárias do banco. Melhor criar código próprio com AUTO_INCREMENT.  
**Q4:** (b) Superchave é qualquer conjunto de atributos que identifica tuplas univocamente, podendo ter atributos desnecessários. Chave candidata é a superchave mínima — sem atributos redundantes.  
**Q5:** (c) CASCADE propaga deleções em cadeia. Se você deletar um registro pai, todos os filhos que referenciam são deletados automaticamente, o que pode causar perda acidental de dados.

**D1:** RESTRICT (padrão) bloqueia a deleção — o Cliente não pode ser removido enquanto existirem pedidos associados. CASCADE deleta automaticamente todos os pedidos do cliente junto com ele. SET NULL seta `cod_cliente` nos pedidos como nulo (só funciona se a coluna for nullable). Para Pedidos, semanticamente RESTRICT faz mais sentido — um pedido sem cliente perde rastreabilidade; CASCADE seria perigoso por apagar histórico de compras.  
**D2:** `Categoria(cod_categoria, nome*)` — cod_categoria PK, nome obrigatório. `Produto(cod_produto, nome*, preco*, cod_categoria*)` — cod_produto PK com AUTO_INCREMENT, nome e preco obrigatórios, cod_categoria FK obrigatória para Categoria. A restrição `NOT NULL` na FK garante que todo produto tenha categoria.

---
*Gerado pelo agente Cowork · BD · 21/05/2026*
