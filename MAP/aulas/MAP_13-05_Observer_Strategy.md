# Padrões Observer e Strategy — Implementação e Desacoplamento
**Cadeira:** Métodos Avançados em Programação  
**Data:** 13/05/2025 | **Presença:** sim  
**Tags:** `#MAP` `#padroes-de-projeto` `#observer` `#strategy` `#acoplamento` `#interface` `#polimorfismo`

---

> [!warning] Contexto da aula
> Revisão do Observer (aula anterior teve problema técnico com data show) + implementação completa em Java. Em seguida, introdução ao Strategy com exemplo prático de cálculo de notas.
> Professor disponibilizará material e implementação no AVA.
>
> **Pesquise:** `"Head First Design Patterns"` — o livro que o professor referenciou várias vezes. Tem exemplos muito parecidos com os da aula (WeatherData, Duck, etc.).

---

## Conceitos-base reativados

> [!tip] Acoplamento
> Grau de dependência entre classes. Alto acoplamento = mudança em uma classe quebra outras. Baixo acoplamento = classes evoluem independentemente.

> [!tip] Polimorfismo
> Capacidade de usar objetos de classes diferentes de forma intercambiável, desde que implementem a mesma interface. É o mecanismo que torna os padrões de projeto possíveis.

> [!tip] Interface em Java
> Define um contrato — a assinatura dos métodos que uma classe deve implementar. Não tem corpo de método. Uma classe pode implementar várias interfaces (solução para herança múltipla em Java).

> [!tip] Herança vs Interface
> Em Java, herança simples (`extends`) — só pode herdar de uma classe. Interfaces (`implements`) — pode implementar várias. Use herança para "é um". Use interface para "se comporta como".

---

## O problema do acoplamento — motivação

O professor mostrou um exemplo onde `GeradorNotaFiscal` depende diretamente de classes concretas:

```java
// ❌ Acoplamento problemático
public class GeradorNotaFiscal {
    private EnviadorDeEmail email;      // acoplado à classe concreta
    private NotaFiscalDAO dao;          // acoplado à classe concreta

    public void gerar(NotaFiscal nota) {
        // gera a nota...
        email.enviar(nota);  // se EnviadorDeEmail mudar, isso quebra
        dao.salvar(nota);    // se NotaFiscalDAO mudar, isso quebra
    }
}
```

**Problema:** qualquer mudança em `EnviadorDeEmail` ou `NotaFiscalDAO` pode quebrar o `GeradorNotaFiscal`.

### Acoplamento seguro vs problemático

| Tipo | Exemplo | Problema? |
|---|---|---|
| **Seguro** | `List<>`, `Stream` da API Java | Não — API Java não muda comportamentos existentes |
| **Seguro** | Interfaces que você controla | Não — você define o contrato |
| **Problemático** | Classes concretas instáveis | Sim — mudanças propagam para quem depende delas |

**Solução:** acoplar com interfaces, não com classes concretas.

```java
// ✅ Acoplamento com interface
public interface AcaoAposGerarNotaFiscal {
    void executar(NotaFiscal nota);
}

public class GeradorNotaFiscal {
    private AcaoAposGerarNotaFiscal acao; // acoplado à interface

    public void gerar(NotaFiscal nota) {
        // gera a nota...
        acao.executar(nota);  // não importa qual implementação
    }
}
```

---

## Padrão Observer — implementação completa

### Intenção

> Definir uma dependência um-para-muitos entre objetos. Quando o estado de um objeto muda, todos os seus dependentes são notificados automaticamente.

### Estrutura — interfaces

```java
// Interface dos Observadores
public interface Observer {
    void update(Subject subject);  // recebe quem mudou
}

// Interface do Observado (Subject)
public interface Subject {
    void addObserver(Observer o);
    void removeObserver(Observer o);
    void notifyObservers();
}
```

### Implementação — WeatherData (observado)

```java
public class WeatherData implements Subject {

    private List<Observer> observers;  // lista de observadores
    private float temperature;
    private float humidity;
    private float pressure;

    public WeatherData() {
        observers = new ArrayList<>();
    }

    // ── Métodos da interface Subject ──────────────────────
    @Override
    public void addObserver(Observer o) {
        observers.add(o);
    }

    @Override
    public void removeObserver(Observer o) {
        observers.remove(o);
    }

    @Override
    public void notifyObservers() {
        for (Observer o : observers) {
            o.update(this);  // notifica cada observador
        }
    }

    // ── Mudança de estado ─────────────────────────────────
    public void measurementsChanged() {
        notifyObservers();  // estado mudou → notifica todos
    }

    // Setters que disparam a notificação
    public void setMeasurements(float temp, float humidity, float pressure) {
        this.temperature = temp;
        this.humidity = humidity;
        this.pressure = pressure;
        measurementsChanged();  // ← aqui a mágica acontece
    }

    // Getters para os observadores lerem o estado
    public float getTemperature() { return temperature; }
    public float getHumidity() { return humidity; }
    public float getPressure() { return pressure; }
}
```

### Implementação — Observadores concretos

```java
// Observador 1: exibe temperatura, umidade e pressão
public class WeatherDisplay implements Observer {

    @Override
    public void update(Subject subject) {
        if (subject instanceof WeatherData wd) {
            System.out.println("Temp: " + wd.getTemperature()
                + " | Umidade: " + wd.getHumidity()
                + " | Pressão: " + wd.getPressure());
        }
    }
}

// Observador 2: calcula estatísticas de temperatura
public class StatisticsDisplay implements Observer {

    private float minTemp = Float.MAX_VALUE;
    private float maxTemp = Float.MIN_VALUE;
    private List<Float> temps = new ArrayList<>();

    @Override
    public void update(Subject subject) {
        if (subject instanceof WeatherData wd) {
            float temp = wd.getTemperature();
            temps.add(temp);
            minTemp = Math.min(minTemp, temp);
            maxTemp = Math.max(maxTemp, temp);
            float avg = temps.stream()
                             .reduce(0f, Float::sum) / temps.size();
            System.out.println("Min: " + minTemp
                + " | Max: " + maxTemp
                + " | Média: " + avg);
        }
    }
}
```

### Uso na classe Main

```java
public class Main {
    public static void main(String[] args) {

        WeatherData wd = new WeatherData();  // o observado

        // Criando observadores — ambos são do tipo Observer
        Observer display = new WeatherDisplay();
        Observer stats   = new StatisticsDisplay();

        // Registrando no observado
        wd.addObserver(display);
        wd.addObserver(stats);

        // Mudança de estado → notifica automaticamente os dois
        wd.setMeasurements(25f, 70f, 1011f);
        // → WeatherDisplay recebe e exibe
        // → StatisticsDisplay recebe e calcula

        wd.setMeasurements(32f, 65f, 1008f);
        // → ambos notificados novamente com novos valores
    }
}
```

> [!tip] Por que usar `List<Observer>` e não `List<WeatherDisplay>`?
> Porque assim você pode adicionar qualquer tipo de observador — `WeatherDisplay`, `StatisticsDisplay`, qualquer classe futura que implemente `Observer`. Isso é polimorfismo em ação.

### Diagrama de classes — Observer

```mermaid
classDiagram
    class Observer {
        <<interface>>
        +update(subject: Subject)
    }

    class Subject {
        <<interface>>
        +addObserver(o: Observer)
        +removeObserver(o: Observer)
        +notifyObservers()
    }

    class WeatherData {
        -observers: List~Observer~
        -temperature: float
        -humidity: float
        -pressure: float
        +setMeasurements(t, h, p)
        +measurementsChanged()
        +notifyObservers()
    }

    class WeatherDisplay {
        +update(subject: Subject)
    }

    class StatisticsDisplay {
        -minTemp: float
        -maxTemp: float
        -temps: List~Float~
        +update(subject: Subject)
    }

    Subject <|.. WeatherData : implements
    Observer <|.. WeatherDisplay : implements
    Observer <|.. StatisticsDisplay : implements
    WeatherData o-- Observer : mantém lista
```

---

## Padrão Strategy

### Problema motivador

Um sistema de cálculo de notas tem diferentes formas de calcular a média dependendo da universidade:

```java
// ❌ Sem Strategy — if/else gigantesco
public float calcularNota(float n1, float n2, String tipo) {
    if (tipo.equals("simples")) {
        return (n1 + n2) / 2;
    } else if (tipo.equals("ponderada")) {
        return (n1 * 0.4f + n2 * 0.6f);
    } else if (tipo.equals("nova_regra")) {
        // sempre que surgir nova regra, mexe aqui → frágil
    }
    return 0;
}
```

**Problemas:**
- Toda nova regra exige alterar a classe → viola Open/Closed
- Classe cresce indefinidamente
- Alto acoplamento entre lógica de negócio e classe principal

### Solução — Strategy

```java
// Interface da estratégia
public interface CalculoNota {
    float calcular(float nota1, float nota2);
}

// Estratégia 1: média simples
public class MediaSimples implements CalculoNota {
    @Override
    public float calcular(float n1, float n2) {
        return (n1 + n2) / 2;
    }
}

// Estratégia 2: média ponderada
public class MediaPonderada implements CalculoNota {
    @Override
    public float calcular(float n1, float n2) {
        return (n1 * 0.4f + n2 * 0.6f);
    }
}

// Nova regra? Só criar nova classe — sem mexer em nada existente ✅
public class MediaComBonus implements CalculoNota {
    @Override
    public float calcular(float n1, float n2) {
        return Math.min(((n1 + n2) / 2) + 1f, 10f);
    }
}
```

### Contexto — classe que usa a estratégia

```java
public class Participacao {

    private CalculoNota estrategia;  // composta por uma estratégia

    public Participacao(CalculoNota estrategia) {
        this.estrategia = estrategia;  // injeção de dependência
    }

    // Trocar estratégia em tempo de execução
    public void setEstrategia(CalculoNota estrategia) {
        this.estrategia = estrategia;
    }

    // Delega o cálculo para a estratégia atual
    public float calcularResultado(float n1, float n2) {
        return estrategia.calcular(n1, n2);  // não sabe qual estratégia é
    }
}
```

### Uso

```java
public class Main {
    public static void main(String[] args) {

        // Usando média ponderada
        Participacao p = new Participacao(new MediaPonderada());
        System.out.println(p.calcularResultado(8f, 6f));  // 6.8

        // Troca para média simples em tempo de execução
        p.setEstrategia(new MediaSimples());
        System.out.println(p.calcularResultado(8f, 6f));  // 7.0

        // Nova estratégia → só cria a classe, não mexe em Participacao
        p.setEstrategia(new MediaComBonus());
        System.out.println(p.calcularResultado(8f, 6f));  // 8.0
    }
}
```

### Diagrama de classes — Strategy

```mermaid
classDiagram
    class CalculoNota {
        <<interface>>
        +calcular(n1: float, n2: float) float
    }

    class MediaSimples {
        +calcular(n1: float, n2: float) float
    }

    class MediaPonderada {
        +calcular(n1: float, n2: float) float
    }

    class MediaComBonus {
        +calcular(n1: float, n2: float) float
    }

    class Participacao {
        -estrategia: CalculoNota
        +setEstrategia(e: CalculoNota)
        +calcularResultado(n1, n2) float
    }

    CalculoNota <|.. MediaSimples : implements
    CalculoNota <|.. MediaPonderada : implements
    CalculoNota <|.. MediaComBonus : implements
    Participacao o-- CalculoNota : usa
```

---

## Observer vs Strategy — diferença de intenção

| | Observer | Strategy |
|---|---|---|
| **Problema** | Múltiplos objetos precisam reagir à mudança de estado de outro | Múltiplos algoritmos para a mesma operação |
| **Mecanismo** | Observado notifica lista de observadores | Contexto delega operação para objeto estratégia |
| **Quando usar** | "Quando X mudar, todos precisam saber" | "Dependendo da situação, calculo de formas diferentes" |
| **Relação no MVC** | View ← Model (Observer) | Controller → Strategy de processamento |

---

## A regra de ouro dos padrões

O professor deixou claro: **o mecanismo é sempre o mesmo** — interfaces para desacoplar. O que muda é o problema que cada padrão resolve.

```
Acoplamento com interface → polimorfismo → flexibilidade

Observer:  Subject tem lista de Observer
Strategy:  Context tem atributo Strategy
Decorator: Decorator tem atributo Component  ← visto em 20/05
```

> [!tip] Pulo do gato
> "Uma vez que vocês entendam isso, os outros padrões vão ser bem parecidos na forma de trabalho. Vai ser sempre você usando abstrações para manipular objetos de classes diferentes porque eles compartilham, em determinados pontos, o mesmo comportamento."

---

## Flashcards

**P:** Por que acoplar com `List` do Java não é problema, mas acoplar com `EnviadorDeEmail` pode ser?  
**R:** `List` faz parte da API Java — não muda comportamentos existentes entre versões. `EnviadorDeEmail` é uma classe do seu projeto, pode mudar a qualquer momento, e essa mudança se propagaria para quem depende dela.

---

**P:** No Observer, por que a lista de observadores é `List<Observer>` e não `List<WeatherDisplay>`?  
**R:** Para trabalhar com polimorfismo — qualquer classe que implemente `Observer` pode ser adicionada, inclusive classes futuras ainda não existentes. Se fosse `List<WeatherDisplay>`, só aquele tipo específico poderia ser observador.

---

**P:** Qual a diferença entre Observer e Strategy?  
**R:** Observer resolve o problema de notificar múltiplos objetos sobre mudança de estado. Strategy resolve o problema de múltiplos algoritmos para a mesma operação, permitindo trocar o algoritmo em tempo de execução.

---

**P:** No Strategy, por que a classe `Participacao` não precisa saber qual estratégia está usando?  
**R:** Porque ela trabalha com a interface `CalculoNota`, não com as implementações concretas. O polimorfismo faz com que `estrategia.calcular()` execute a implementação correta automaticamente.

---

**P:** Como adicionar uma nova estratégia de pagamento sem alterar o código existente?  
**R:** Criar uma nova classe que implementa a interface `Strategy` (ou `CalculoNota`). Não precisa tocar em nenhuma classe existente — isso é o Princípio Open/Closed em ação.

---

## Questões

- [ ] **Q1:** No exemplo do WeatherData, por que `notifyObservers()` é chamado dentro de `measurementsChanged()` e não diretamente nos setters?
- [ ] **Q2:** Se você quisesse que apenas alguns observadores recebessem notificações de temperatura (e não de umidade), como modificaria a interface Observer?
- [ ] **Q3:** Implemente um `RetryStrategy` que tenta executar o pagamento até 3 vezes em caso de falha. Como ele se encaixaria no padrão Strategy existente?
- [ ] **Q4:** No contexto do MVC visto em 29/04, identifique onde Observer e Strategy se encaixam nas camadas Model, View e Controller.

---

## Ligações
- [[MAP_29-04_MVC_Padroes]] — aula onde Observer e Strategy foram introduzidos no contexto do MVC
- [[MAP_20-05_Decorator]] — mesmo mecanismo (interface + composição), intenção diferente
- [[Principio-Open-Closed]] — Strategy respeita: aberto para extensão, fechado para modificação
- [[Polimorfismo]] — mecanismo central de todos os padrões de projeto
- [[Acoplamento-Coesao]] — por que reduzir acoplamento melhora o código

---
*Gerado com Claude · MAP · 13/05/2025*
