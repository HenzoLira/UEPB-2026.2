# Questões — MVC e Padrões de Projeto
**Cadeira:** Métodos Avançados em Programação  
**Aula:** [[MAP_29-04_MVC_Padroes]]  
**Data:** 29/04/2025  
**Tags:** `#MAP` `#questoes` `#MVC` `#observer` `#strategy` `#composite`

---

## Questões objetivas

- [ ] Q1: No padrão MVC, qual camada é responsável pela lógica de negócio e persistência de dados? (a) View (b) Controller (c) Model (d) Observer
- [ ] Q2: Qual padrão de projeto permite trocar algoritmos dinamicamente sem alterar o código que os usa? (a) Observer (b) Composite (c) Strategy (d) Decorator
- [ ] Q3: O padrão Composite é classificado como: (a) Comportamental (b) Criacional (c) Arquitetural (d) Estrutural

---

## Questões dissertativas

- [ ] D1: No sistema do iFood, identifique pelo menos 3 situações onde o padrão Observer faria sentido além do rastreamento de pedido. Explique o que seria o "sujeito" (publisher) e quem seriam os "observadores" (subscribers) em cada caso.
- [ ] D2: Implemente em Java (ou pseudocódigo) a interface `EstrategiaPagamento` com dois métodos concretos: `PagamentoPIX` e `PagamentoCartao`. Mostre como uma classe `Pedido` usaria essa interface sem conhecer a implementação concreta.
- [ ] D3: Qual a diferença prática entre usar o padrão Strategy e usar um bloco `if-else` para o mesmo problema? Em que ponto o `if-else` se torna problemático à medida que o sistema cresce?
- [ ] D4: Um sistema tem arquivos separados chamados `View.java`, `Controller.java` e `Model.java`, mas dentro de cada um há mistura de lógica de apresentação, regras de negócio e acesso ao banco. Isso é MVC? Explique por quê.

---

## Gabarito

> [!note] Revelar apenas após tentar responder

**Q1:** (c) Model — o Model concentra lógica de negócio, entidades e persistência. A View apresenta dados e o Controller orquestra.  
**Q2:** (c) Strategy — encapsula algoritmos em classes separadas com interface comum, permitindo troca em tempo de execução.  
**Q3:** (d) Estrutural — Composite organiza objetos em estrutura de árvore, sendo um padrão estrutural. Observer e Strategy são comportamentais.

**D1:** Exemplos válidos: (1) Avaliação de entregador — sujeito: entrega concluída; observers: sistema de reputação, notificação ao restaurante, relatório da plataforma. (2) Promoção aplicada — sujeito: cupom ativado; observers: resumo do pedido, cálculo de frete, notificação ao usuário. (3) Restaurante abre/fecha — sujeito: status do restaurante; observers: listagem de disponíveis, notificação de favoritos, painel de analytics.  
**D2:** `interface EstrategiaPagamento { void pagar(double valor); }` — `PagamentoPIX implements EstrategiaPagamento { public void pagar(double valor) { /* chama API PIX */ } }` — `PagamentoCartao implements EstrategiaPagamento { public void pagar(double valor) { /* processa cartão */ } }` — `class Pedido { private EstrategiaPagamento estrategia; public void setEstrategia(EstrategiaPagamento e) { this.estrategia = e; } public void finalizar(double valor) { estrategia.pagar(valor); } }` — o Pedido só conhece a interface, não a implementação concreta.  
**D3:** Com `if-else`, adicionar novo comportamento exige abrir e modificar o código existente — viola o Princípio Open/Closed e aumenta o risco de regressão. Com Strategy, novo comportamento = nova classe que implementa a interface, sem tocar em nada existente. O `if-else` se torna problemático quando há mais de 3-4 casos e a tendência é crescer, pois o bloco cresce indefinidamente e cada modificação pode quebrar um caso já funcionando.  
**D4:** Não é MVC de fato — é apenas uma separação de arquivos sem separação de responsabilidades. MVC exige que cada camada tenha responsabilidade clara e isolada: View só apresenta (não contém lógica de negócio), Model só trata dados e regras (não sabe que a View existe), Controller apenas orquestra. Ter nomes separados sem respeitar as responsabilidades é "MVC cosmético", sem os benefícios reais do padrão.

---
*Gerado pelo agente Cowork · 21/05/2026*
