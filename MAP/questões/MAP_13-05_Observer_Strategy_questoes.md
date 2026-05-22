# Questões — Padrões Observer e Strategy — Implementação e Desacoplamento
**Cadeira:** Métodos Avançados em Programação  
**Aula:** [[MAP_13-05_Observer_Strategy]]  
**Data:** 13/05/2025  
**Tags:** `#MAP` `#questoes` `#observer` `#strategy` `#acoplamento` `#interface`

---

## Questões objetivas

- [ ] Q1: Por que acoplar com `List<Observer>` é seguro, mas acoplar com `List<WeatherDisplay>` limita a flexibilidade? (a) `List` é mais eficiente que tipos específicos (b) `List<Observer>` aceita qualquer implementação de Observer via polimorfismo; `List<WeatherDisplay>` aceita apenas aquele tipo concreto (c) `WeatherDisplay` não implementa a interface correta (d) Java não permite listas de classes concretas
- [ ] Q2: No padrão Observer, o que dispara a notificação para todos os observadores? (a) O observador chama `update()` periodicamente (b) O Subject chama `notifyObservers()` quando seu estado muda (c) A classe Main chama `update()` em cada observador diretamente (d) Um timer externo dispara as notificações
- [ ] Q3: Qual princípio de design o padrão Strategy respeita ao permitir adicionar novas estratégias sem alterar o código existente? (a) Princípio da Responsabilidade Única (b) Princípio da Substituição de Liskov (c) Princípio Open/Closed (d) Princípio da Segregação de Interfaces
- [ ] Q4: No exemplo da aula, `Participacao` usa `CalculoNota` via composição. Isso significa: (a) `Participacao` herda de `CalculoNota` (b) `Participacao` tem um atributo do tipo `CalculoNota` e delega o cálculo para ele (c) `CalculoNota` é uma classe abstrata de `Participacao` (d) Ambas implementam a mesma interface
- [ ] Q5: Qual a diferença de intenção entre Observer e Strategy? (a) Observer é comportamental; Strategy é estrutural (b) Observer resolve notificação de múltiplos objetos sobre mudança de estado; Strategy resolve troca dinâmica de algoritmos (c) Strategy usa interfaces; Observer usa herança (d) São o mesmo padrão com nomes diferentes

---

## Questões dissertativas

- [ ] D1: No exemplo do `WeatherData`, por que `notifyObservers()` é chamado dentro de `measurementsChanged()` e não diretamente nos setters de temperatura, umidade e pressão? Qual seria o problema de chamar no setter de cada atributo individualmente?
- [ ] D2: Implemente um `RetryStrategy` em Java que tenta executar um pagamento até 3 vezes em caso de falha (lançando `RuntimeException`). Mostre como ele se encaixaria na interface `CalculoNota` ou em uma interface de pagamento adequada.

---

## Gabarito

> [!note] Tente responder antes de revelar

**Q1:** (b) `List<Observer>` trabalha com polimorfismo — qualquer classe que implemente `Observer` (presente ou futura) pode ser adicionada. `List<WeatherDisplay>` só aceita aquele tipo específico, impedindo reutilização e extensão.  
**Q2:** (b) O Subject chama `notifyObservers()` ao detectar mudança de estado (via `measurementsChanged()`). Cada observador na lista recebe `update(this)` automaticamente.  
**Q3:** (c) Princípio Open/Closed — o código existente (`Participacao`, `MediaSimples`, `MediaPonderada`) não é alterado. Nova estratégia = nova classe que implementa `CalculoNota`. Aberto para extensão, fechado para modificação.  
**Q4:** (b) Composição — `Participacao` tem um atributo `private CalculoNota estrategia` e delega `calcularResultado()` para `estrategia.calcular()`. Não há herança entre elas.  
**Q5:** (b) Observer resolve o problema de notificar N objetos quando o estado de um muda ("quando X mudar, todos precisam saber"). Strategy resolve o problema de múltiplos algoritmos para a mesma operação ("dependendo do contexto, calculo de formas diferentes").

**D1:** Se `notifyObservers()` fosse chamado em cada setter individualmente, um único `setMeasurements(25, 70, 1011)` dispararia 3 notificações separadas — uma para temperatura, uma para umidade, uma para pressão. Os observadores receberiam 3 atualizações com estado incompleto (ex: na primeira notificação, temperatura já mudou mas umidade ainda é a anterior). `measurementsChanged()` garante que a notificação acontece uma única vez, após todos os valores estarem atualizados — o observador sempre recebe o estado consistente e completo.  
**D2:** Interface adequada: `interface EstrategiaPagamento { void pagar(double valor); }`. Implementação: `class RetryStrategy implements EstrategiaPagamento { private EstrategiaPagamento estrategia; private int maxTentativas = 3; public RetryStrategy(EstrategiaPagamento e) { this.estrategia = e; } @Override public void pagar(double valor) { for (int i = 1; i <= maxTentativas; i++) { try { estrategia.pagar(valor); return; } catch (RuntimeException e) { if (i == maxTentativas) throw e; System.out.println("Tentativa " + i + " falhou. Tentando novamente..."); } } } }`. Uso: `new Pedido(new RetryStrategy(new PagamentoPIX()))` — o Pedido não sabe que há retry; o RetryStrategy envolve outra estratégia (Decorator sobre Strategy).

---
*Gerado pelo agente Cowork · MAP · 21/05/2026*
