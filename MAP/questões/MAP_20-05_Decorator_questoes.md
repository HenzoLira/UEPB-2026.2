# Questões — Padrão Decorator
**Cadeira:** Métodos Avançados em Programação  
**Aula:** [[MAP_20-05_Decorator]]  
**Data:** 20/05/2025  
**Tags:** `#MAP` `#questoes` `#decorator`

---

## Questões objetivas

- [ ] **Q1:** O que o padrão Decorator resolve que a herança simples não consegue de forma eficiente?
- [ ] **Q2:** Por que o `BaseDecorator` precisa *tanto* implementar a interface `Component` *quanto* ter um `Component` como atributo?
- [ ] **Q3:** Em `new LogDecorator(new CriptografiaDecorator(new EmailNotificador()))`, qual decorador executa primeiro e por quê?
- [ ] **Q4:** Se você inverter a ordem para `new CriptografiaDecorator(new LogDecorator(new EmailNotificador()))`, o comportamento muda? Explique.
- [ ] **Q5:** Qual princípio SOLID o Decorator respeita que a herança com explosão de subclasses viola?

---

## Questões dissertativas

- [ ] **D1:** Implemente um `RetryDecorator` que tenta reenviar a mensagem até 3 vezes em caso de falha. O que ele precisa obrigatoriamente para se encaixar no padrão?
- [ ] **D2:** Explique a diferença de intenção entre o padrão Strategy e o padrão Decorator. Em que situação você escolheria cada um?

---

## Gabarito

> [!note] Tente responder antes de revelar

**Q1:** A herança gera explosão de subclasses (2^n classes para n funcionalidades) porque cada combinação exige uma nova classe. O Decorator permite combinar funcionalidades em tempo de execução com apenas n classes.

**Q2:** Implementar a interface garante polimorfismo — o decorador pode ser usado onde um `Component` é esperado. Ter um `Component` como atributo garante a composição — permite encadear decoradores e delegar chamadas ao próximo da cadeia.

**Q3:** `LogDecorator`, por ser o mais externo. A chamada `.enviar()` chega nele primeiro, ele executa sua lógica e então delega para o `CriptografiaDecorator`, que delega para o `EmailNotificador`.

**Q4:** Sim. Na ordem invertida, o `LogDecorator` recebe a mensagem já criptografada (vinda do `CriptografiaDecorator`), então o log registra `[CIFRADO] Olá` em vez de `Olá`.

**Q5:** Princípio Open/Closed — aberto para extensão, fechado para modificação. Com Decorator você adiciona comportamento sem alterar o código existente.

**D1:** O `RetryDecorator` precisa: (1) estender `BaseDecorator` ou implementar `Component`, (2) receber um `Component` no construtor, (3) chamar `notificador.enviar()` dentro de um loop com tratamento de exceção.

**D2:** Strategy troca *qual* algoritmo é usado — você escolhe uma estratégia no lugar de outra (ex: diferentes formas de ordenar). Decorator *adiciona* comportamento por cima do existente sem substituir (ex: adicionar log e criptografia ao envio). Use Strategy quando a variação é mutuamente exclusiva; use Decorator quando quer compor comportamentos independentes.

---
*Gerado pelo agente Cowork · MAP · 20/05/2025*
