# Padrão Decorator
**Cadeira:** Métodos Avançados em Programação  
**Data:** 20/05/2025 | **Presença:** sim  
**Tags:** `#MAP` `#padroes-de-projeto` `#decorator` `#composição` `#herança`

---

> [!warning] Contexto da aula anterior
> Professor mencionou "o problema que a gente viu na aula passada" com analogia a prédios/Strategy. Provavelmente cobriu o **Padrão Strategy**.  
> **Pesquise:** `"Padrão Strategy vs Decorator"` — diferença de intenção entre os dois.

---

## Conceitos-base reativados

> [!tip] Herança
> Classe filha herda da pai. Comportamento fixo em **tempo de compilação**. Cada nova combinação = nova subclasse.

> [!tip] Composição
> Objeto *tem* outro objeto como atributo. Permite combinar em **tempo de execução**. Base do Decorator.

> [!tip] Polimorfismo
> Tratar objetos de tipos diferentes de forma uniforme via interface comum. Aqui: `ConcreteComponent` e `BaseDecorator` são ambos `Component`.

> [!tip] Injeção de dependência
> Passar o objeto do qual você depende pelo construtor. É o que permite compor os decoradores livremente.

---

## O problema — Explosão de Classes

Com **n funcionalidades**, herança gera até **2^n subclasses**:

| Funcionalidades | Com Herança | Com Decorator |
|---|---|---|
| 1 (Log) | 2 | 2 |
| 2 (Log + Criptografia) | 4 | 3 |
| 3 (Log + Criptografia + Retry) | 8 | 4 |
| **n** | **2^n** | **n + 1** |

---

## Diagrama de Classes

```mermaid
classDiagram
    class Notificador {
        <<interface>>
        +enviar(mensagem: String)
    }

    class EmailNotificador {
        +enviar(mensagem: String)
    }

    class NotificadorDecorator {
        <<abstract>>
        #notificador: Notificador
        +NotificadorDecorator(n: Notificador)
        +enviar(mensagem: String)
    }

    class LogDecorator {
        +enviar(mensagem: String)
        -registrarLog(mensagem: String)
    }

    class CriptografiaDecorator {
        +enviar(mensagem: String)
        -criptografar(mensagem: String) String
    }

    Notificador <|.. EmailNotificador : implements
    Notificador <|.. NotificadorDecorator : implements
    NotificadorDecorator <|-- LogDecorator : extends
    NotificadorDecorator <|-- CriptografiaDecorator : extends
    NotificadorDecorator o-- Notificador : composição
```

---

## Os 4 participantes

| Participante | Papel | No exemplo |
|---|---|---|
| **Component** | Interface comum, define o contrato | `Notificador` |
| **ConcreteComponent** | Objeto base, funcionalidade real | `EmailNotificador` |
| **BaseDecorator** | Abstrata, *tem* e *é* um Component | `NotificadorDecorator` |
| **ConcreteDecorator** | Adiciona comportamento específico | `LogDecorator`, `CriptografiaDecorator` |

---

## Implementação comentada

```java
// ① INTERFACE — contrato comum
public interface Notificador {
    void enviar(String mensagem);
}

// ② CONCRETE COMPONENT — funcionalidade base real
public class EmailNotificador implements Notificador {
    @Override
    public void enviar(String mensagem) {
        System.out.println("Enviando email: " + mensagem);
    }
}

// ③ BASE DECORATOR — abstrata, estrutura de encadeamento
public abstract class NotificadorDecorator implements Notificador {
    protected Notificador notificador; // TEM UM (composição)

    public NotificadorDecorator(Notificador notificador) {
        this.notificador = notificador; // injeção de dependência
    }

    @Override
    public void enviar(String mensagem) {
        notificador.enviar(mensagem); // delega ao próximo
    }
}

// ④ CONCRETE DECORATOR — adiciona log
public class LogDecorator extends NotificadorDecorator {
    public LogDecorator(Notificador notificador) { super(notificador); }

    @Override
    public void enviar(String mensagem) {
        System.out.println("[LOG] " + mensagem); // comportamento ANTES
        notificador.enviar(mensagem);             // delega ao próximo
    }
}

// ④ CONCRETE DECORATOR — adiciona criptografia
public class CriptografiaDecorator extends NotificadorDecorator {
    public CriptografiaDecorator(Notificador notificador) { super(notificador); }

    @Override
    public void enviar(String mensagem) {
        String cifrada = "[CIFRADO] " + mensagem; // transforma dado
        notificador.enviar(cifrada);               // delega com dado modificado
    }
}
```

### Montando a cadeia

```java
// Sem decoração
Notificador simples = new EmailNotificador();

// Com log
Notificador comLog = new LogDecorator(new EmailNotificador());

// Com log + criptografia — ordem importa!
Notificador completo = new LogDecorator(               // 1. executa primeiro
                           new CriptografiaDecorator(  // 2. executa segundo
                               new EmailNotificador()  // 3. executa por último
                           ));

completo.enviar("Olá");
// → [LOG] Olá                      (LogDecorator logou a mensagem ORIGINAL)
// → Enviando email: [CIFRADO] Olá  (Criptografia agiu antes do EmailNotificador)
```

> [!warning] A ordem importa
> `Log(Criptografia(...))` loga a mensagem original.  
> `Criptografia(Log(...))` loga a mensagem já criptografada.

---

## Herança vs Decorator

| | Herança | Decorator |
|---|---|---|
| Quando define comportamento | Compilação | Execução |
| Nova combinação | Nova subclasse | Nova instância |
| Crescimento | Exponencial 2^n | Linear n |
| Acoplamento | Forte | Fraco |
| Open/Closed | Viola | Respeita |

> [!tip] Princípio Open/Closed
> Classes abertas para extensão, fechadas para modificação. Decorator adiciona comportamento sem tocar no código existente.

---

## Exemplo real — Java IO Streams

> [!info] Pesquise
> `"Java IO Streams padrão Decorator"` — `BufferedReader`, `InputStreamReader` e `FileInputStream` são decoradores encadeados na biblioteca padrão do Java.

```java
new BufferedReader(
    new InputStreamReader(
        new FileInputStream("arquivo.txt")
    )
)
// Isso é Decorator em produção
```

---

## Flashcards

**P:** O que é explosão de subclasses?  
**R:** Com n funcionalidades via herança, precisamos de até 2^n classes — uma para cada combinação possível.

---

**P:** Por que BaseDecorator tem relação dupla com Component?  
**R:** *Implementa* → polimorfismo (pode substituir Component). *Tem* → composição (pode encadear decoradores).

---

**P:** Diferença entre Strategy e Decorator?  
**R:** Strategy troca o algoritmo inteiro. Decorator adiciona comportamento antes/depois sem substituir.

---

**P:** O que é composição recursiva no Decorator?  
**R:** Um objeto contém referência para outro do mesmo tipo lógico, criando uma cadeia. Cada elo executa e passa para o próximo.

---

## Questões

- [ ] **Q1:** Se adicionar `RetryDecorator`, o que ele precisa obrigatoriamente para o padrão funcionar?
- [ ] **Q2:** Por que `new Criptografia(new Log(...))` pode ter comportamento diferente de `new Log(new Criptografia(...))`? Dê um exemplo concreto.
- [ ] **Q3:** `BaseDecorator` poderia ser eliminado? Qual seria a consequência prática?

---

## Ligações
- [[Strategy]] — similar na estrutura, diferente na intenção
- [[Princípio-Open-Closed]] — princípio que o Decorator respeita
- [[Composição-vs-Herança]] — decisão central por trás do padrão
- [[Java-IO-Streams]] — exemplo real na stdlib

---
*Gerado com Claude · MAP · 20/05/2025*
