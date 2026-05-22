# Questões — Consistência na Modelagem — Entidades Implícitas e Relacionamentos Ternários
**Cadeira:** Banco de Dados  
**Aula:** [[BD_13-05_Consistencia_Modelagem]]  
**Data:** 13/05/2025  
**Tags:** `#BD` `#questoes` `#modelagem` `#consistencia` `#entidade-associativa` `#relacionamento-ternario`

---

## Questões objetivas

- [ ] Q1: Por que relacionar o médico diretamente ao bebê (sem entidade Parto) gera inconsistência? (a) Viola a 1ª Forma Normal (b) Perde o vínculo do médico com o evento do parto, permitindo associações impossíveis (c) Cria um relacionamento N:N indevido (d) Impede o uso de chave estrangeira
- [ ] Q2: O que caracteriza uma entidade implícita no minimundo? (a) Entidade mencionada no texto mas sem atributos definidos (b) Entidade não mencionada explicitamente, mas necessária para garantir consistência do modelo (c) Entidade que só existe em relacionamentos N:N (d) Entidade que herda de outra
- [ ] Q3: Quando um ciclo no DER é problemático? (a) Sempre que há mais de 3 entidades relacionadas (b) Quando cria um caminho redundante para a mesma informação (c) Quando usa cardinalidade (0,N) (d) Quando há herança entre entidades
- [ ] Q4: A data de nascimento do bebê e a data do parto podem ser diferentes porque: (a) O banco não sincroniza os dois valores automaticamente (b) Partos podem começar num dia e o nascimento ocorrer no dia seguinte (c) São atributos de entidades diferentes e independentes (d) O médico pode registrar datas diferentes
- [ ] Q5: No modelo com entidade Parto, como se garante que gêmeos estão associados ao mesmo parto? (a) Criando um relacionamento direto entre os bebês (b) Ambos os bebês referenciam o mesmo cod_parto pela FK (c) Usando herança entre bebê e parto (d) Atributo multivalorado em Mãe

---

## Questões dissertativas

- [ ] D1: Se a maternidade precisar registrar uma equipe médica (vários médicos) em vez de um único médico por parto, como o modelo precisaria ser alterado? Quais entidades e relacionamentos seriam necessários?
- [ ] D2: Um texto descreve: "clientes fazem pedidos em restaurantes e cada pedido é preparado por um chef". Existe uma entidade implícita aqui? Qual seria? Modele com esquema lógico básico.

---

## Gabarito

> [!note] Tente responder antes de revelar

**Q1:** (b) Sem a entidade Parto, o médico se relaciona diretamente ao bebê — o banco aceita associar qualquer médico a qualquer bebê, inclusive médicos que nunca participaram do parto. Gêmeos do mesmo parto também poderiam ter médicos diferentes.  
**Q2:** (b) Entidade implícita não aparece no texto, mas é necessária para modelar corretamente. Sinal: quando um relacionamento precisa ter atributos próprios ou quando as cardinalidades geram situações impossíveis.  
**Q3:** (b) Um ciclo é problemático quando cria redundância — mais de um caminho para chegar à mesma informação, o que pode gerar inconsistência quando os caminhos divergem.  
**Q4:** (b) Um parto pode durar mais de 24 horas — começa num dia e o bebê nasce no dia seguinte. `Parto.data_inicio` e `Bebe.data_nasc` são atributos distintos com semânticas diferentes.  
**Q5:** (b) Ambos os bebês referenciam o mesmo `cod_parto` via FK. A consulta `SELECT * FROM Bebe WHERE cod_parto = X` retorna todos os bebês do mesmo parto, garantindo o vínculo.

**D1:** Seria necessário criar um relacionamento N:N entre Parto e Médico, gerando tabela intermediária: `Equipe_Parto(#cod_parto*, #cod_medico*, papel)` — papel podendo ser "obstetra", "anestesista", etc. A entidade Parto continuaria existindo; o relacionamento direto Parto→Médico (1:N) seria substituído por Parto→Equipe_Parto←Médico (N:N).  
**D2:** A entidade implícita é **Pedido**. O evento "cliente faz pedido em restaurante com chef" tem propriedades próprias (data, hora, itens, total) que não pertencem ao cliente, restaurante ou chef isoladamente. Esquema: `Cliente(cod_cliente, nome*)`, `Restaurante(cod_rest, nome*)`, `Chef(cod_chef, nome*, #cod_rest*)`, `Pedido(cod_pedido, data*, total, #cod_cliente*, #cod_rest*, #cod_chef*)`.

---
*Gerado pelo agente Cowork · BD · 21/05/2026*
