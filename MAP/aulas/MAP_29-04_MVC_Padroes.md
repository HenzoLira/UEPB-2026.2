# MVC e Padrões de Projeto
**Cadeira:** Métodos Avançados em Programação  
**Data:** 29/04/2025 | **Presença:** sim  
**Tags:** `#MAP` `#MVC` `#padroes-de-projeto` `#observer` `#strategy` `#composite`

---

> [!warning] Contexto da aula anterior
> Professor mencionou que já havia discutido refatoramento e padrões de projeto em aula anterior. Esta aula conecta MVC com os padrões Observer, Strategy e Composite.  
> **Pesquise:** `"livro Design Patterns Gang of Four"` — o livro clássico de padrões de projeto que o professor referenciou. Tem versão em português.

---

## Conceitos-base reativados

> [!tip] Padrões de projeto
> Soluções reutilizáveis para problemas recorrentes no desenvolvimento de software. Vêm de experiência acumulada e generalização de soluções. Organizados em três categorias: **criacionais**, **estruturais** e **comportamentais**.

> [!tip] Refatoração
> Melhorar o código sem alterar sua funcionalidade externa. O sistema continua fazendo a mesma coisa, mas fica mais fácil de manter e mais flexível.

> [!tip] Acoplamento
> Grau de dependência entre classes. Alto acoplamento = mudança em uma classe afeta muitas outras. Padrões de projeto ajudam a reduzir acoplamento.

---

## MVC — Model-View-Controller

Padrão **arquitetural** — opera em nível mais alto que padrões de projeto comuns. Divide o sistema em três camadas com responsabilidades bem definidas.

```
┌─────────────────────────────────────────────────────┐
│                    USUÁRIO                          │
└──────────────────────┬──────────────────────────────┘
                       │ interage
                       ▼
┌─────────────────────────────────────────────────────┐
│                     VIEW                            │
│         Apresentação — interface com usuário        │
│         Não tem lógica de negócio                   │
└──────────────────────┬──────────────────────────────┘
                       │ envia requisição
                       ▼
┌─────────────────────────────────────────────────────┐
│                  CONTROLLER                         │
│         Orquestração — direciona requisições        │
│         Define quem responde quem                   │
└──────────────────────┬──────────────────────────────┘
                       │ solicita/atualiza dados
                       ▼
┌─────────────────────────────────────────────────────┐
│                    MODEL                            │
│         Lógica de negócio + persistência de dados   │
│         Entidades do sistema                        │
└──────────────────────┬──────────────────────────────┘
                       │ consulta
                       ▼
┌─────────────────────────────────────────────────────┐
│                BANCO DE DADOS                       │
└─────────────────────────────────────────────────────┘
```

### Responsabilidades de cada camada

| Camada | Responsabilidade | No exemplo do iFood |
|---|---|---|
| **Model** | Lógica de negócio, entidades, persistência | Usuário, Pedido, Restaurante, Entregador, Avaliação |
| **View** | Apresentação de dados, sem lógica | Telas de cadastro, acompanhamento de pedido |
| **Controller** | Orquestração, direciona requisições | API — recebe requisição, aciona Model, responde View |

### Por que usar MVC?

Sem separação de camadas (sistema em bloco único):
- Interface acoplada à lógica de negócio
- Difícil manutenção — não se sabe onde fazer ajuste
- Código não reutilizável em outros contextos
- Mudança em um ponto quebra outros pontos

Com MVC:
- Mudança de interface → só mexe na View
- Mudança de regra de negócio → só mexe no Model
- Camadas independentes — uma não conhece os detalhes da outra

> [!tip] Independência das camadas
> View sabe que existe Model, mas Model **não sabe** que existe View. Controller faz a ponte. Essa independência é o que garante flexibilidade.

---

## MVC como composição de padrões

O professor deixou claro: MVC não está sozinho. Ele é potencializado por padrões de projeto internos a cada camada:

```mermaid
classDiagram
    class MVC {
        <<arquitetura>>
    }
    class Observer {
        <<comportamental>>
        Notifica mudanças de estado
    }
    class Strategy {
        <<comportamental>>
        Troca algoritmos dinamicamente
    }
    class Composite {
        <<estrutural>>
        Compõe objetos em estrutura de árvore
    }

    MVC --> Observer : usa na View/Model
    MVC --> Strategy : usa no Controller
    MVC --> Composite : usa na View
```

---

## Padrão Observer

**Intenção:** Model não conhece a View diretamente. Quando o estado do Model muda, os observadores (Views) são **notificados automaticamente**.

**Analogia do professor:** Uma loja que manda e-mail para todos os clientes quando um produto chega. A loja não precisa ligar para cada cliente — manda para todos de uma vez. Quem se inscreveu recebe a notificação.

**Aplicação no iFood:**

```
Estado do Pedido muda
        ↓
Notifica automaticamente:
    ├── Usuário     → "Seu pedido foi aceito"
    ├── Restaurante → "Novo pedido recebido"
    └── Entregador  → "Pedido disponível para coleta"
```

**Outro exemplo — mesmo dado, múltiplas visualizações:**

```
Saldo bancário muda: R$ 1.000 → R$ 1.100
        ↓
Notifica todas as Views:
    ├── Gráfico de barras    → atualiza
    ├── Gráfico de dispersão → atualiza
    └── Exibição em texto    → atualiza
```

O dado é **um só**. As visualizações são **múltiplas e independentes**.

> [!info] Pesquise
> `"Padrão Observer publicador assinante"` — variação muito usada em sistemas modernos de mensageria e eventos.

---

## Padrão Strategy

**Intenção:** Encapsular algoritmos em classes separadas e permitir **troca dinâmica** de comportamento sem alterar o código que o usa.

**Analogia do professor:** Ir ao aeroporto. A ação é sempre a mesma — chegar ao aeroporto. Mas a estratégia muda: bicicleta (barato, lento), ônibus (médio), táxi (caro, rápido). Você escolhe na hora, sem mudar o destino.

**Problema que resolve — sem Strategy:**

```java
// Sem Strategy — condicional gigante, difícil de estender
if (pagamento == "PIX") {
    // lógica do PIX
} else if (pagamento == "cartao") {
    // lógica do cartão
} else if (pagamento == "dinheiro") {
    // lógica do dinheiro
}
// Novo método? Mexe aqui, quebra tudo
```

**Com Strategy:**

```java
// Interface comum
interface EstrategiaPagamento {
    void pagar(double valor);
}

// Cada estratégia em sua própria classe
class PagamentoPIX implements EstrategiaPagamento { ... }
class PagamentoCartao implements EstrategiaPagamento { ... }
class PagamentoDinheiro implements EstrategiaPagamento { ... }

// Controller usa a estratégia — não sabe qual é
class Pedido {
    private EstrategiaPagamento estrategia;
    // troca a estratégia sem mudar o Pedido
}
```

**Novo método de pagamento?** Cria uma nova classe. Não mexe em nada existente.

> [!tip] Relação com Open/Closed
> Strategy respeita o Princípio Open/Closed — aberto para extensão (nova estratégia = nova classe), fechado para modificação (código existente não muda).

**Aplicação no iFood:** Formas de pagamento — PIX, cartão crédito, cartão débito, carteira digital, dinheiro na entrega. Cada uma é uma estratégia independente.

---

## Padrão Composite

**Intenção:** Tratar objetos simples e compostos de forma **uniforme**. Cria uma estrutura em árvore onde um objeto pode conter outros do mesmo tipo.

**Analogia do professor:** Sistema de arquivos — pasta contém arquivos e outras pastas. A pasta e o arquivo têm a mesma interface (abrir, fechar, ver permissões), mas pasta pode conter outros elementos.

**Aplicação no iFood — interface:**

```
PainelPrincipal (Composite)
    ├── HeaderView (Leaf)
    ├── ListaRestaurantes (Composite)
    │     ├── CardRestaurante (Leaf)
    │     ├── CardRestaurante (Leaf)
    │     └── CardRestaurante (Leaf)
    └── FooterView (Leaf)
```

Cada restaurante tem o **mesmo padrão de interface** — muda só o conteúdo (nome, avaliação, tempo de entrega). A estrutura da View é reutilizável.

> [!info] Pesquise
> `"Padrão Composite estrutura de árvore"` — muito usado em interfaces gráficas, menus hierárquicos e sistemas de arquivos.

---

## Diagrama de Classes — MVC + Padrões

```mermaid
classDiagram
    class View {
        +exibir()
        +atualizar()
    }
    class Controller {
        -estrategia: EstrategiaPagamento
        +processarRequisicao()
        +setEstrategia()
    }
    class Model {
        -observers: List
        +addObserver()
        +notificarObservers()
        +getEstado()
    }
    class Observer {
        <<interface>>
        +atualizar()
    }
    class EstrategiaPagamento {
        <<interface>>
        +pagar(valor: double)
    }
    class PagamentoPIX {
        +pagar(valor: double)
    }
    class PagamentoCartao {
        +pagar(valor: double)
    }

    View ..|> Observer : implements
    Model --> Observer : notifica
    Controller --> EstrategiaPagamento : usa
    PagamentoPIX ..|> EstrategiaPagamento : implements
    PagamentoCartao ..|> EstrategiaPagamento : implements
    Controller --> Model : acessa
    Controller --> View : atualiza
```

---

## Resumo — quando usar cada padrão

| Padrão | Problema que resolve | Sinal de uso |
|---|---|---|
| **Observer** | Múltiplos objetos precisam reagir à mudança de um | "Quando X mudar, todos precisam saber" |
| **Strategy** | Vários algoritmos para a mesma ação | "Dependendo da situação, faço de formas diferentes" |
| **Composite** | Objetos simples e compostos tratados igual | "Uma parte pode conter outras partes iguais a ela" |

---

## Vantagens gerais dos padrões no MVC

- **Flexibilidade:** trocar View sem mexer no Model; trocar estratégia sem mexer no Controller
- **Manutenção:** cada classe tem responsabilidade única — sabe-se onde mexer
- **Reutilização:** interface Composite reutilizável em diferentes restaurantes
- **Extensibilidade:** nova forma de pagamento = nova classe, sem alterar existentes

> [!warning] Custo dos padrões
> Padrões aumentam o número de classes e a complexidade inicial. O professor foi claro: **só use quando faz sentido**. Sistema simples com padrão desnecessário fica mais complexo sem ganho real.

---

## Flashcards

**P:** Qual a diferença entre MVC e um padrão de projeto como Strategy?  
**R:** MVC é um padrão arquitetural — opera no nível de organização do sistema inteiro. Strategy é um padrão de projeto — opera no nível de uma responsabilidade específica dentro de uma camada.

---

**P:** Por que o Model não conhece a View no MVC?  
**R:** Para garantir independência entre camadas. Se Model conhecesse View, uma mudança na interface exigiria alterar a lógica de negócio. O Observer permite que a View seja notificada sem que o Model saiba quem está observando.

---

**P:** Qual problema o Strategy resolve que um conjunto de condicionais não resolve bem?  
**R:** Com condicionais, adicionar novo comportamento exige modificar o código existente (viola Open/Closed). Com Strategy, cada comportamento é uma classe independente — adicionar novo = criar nova classe sem mexer nas outras.

---

**P:** O que é Composite e onde se aplica na View?  
**R:** Padrão que trata objetos simples e compostos de forma uniforme, em estrutura de árvore. Na View, permite que painéis contenham outros painéis com a mesma interface — interface reutilizável independente do conteúdo.

---

## Questões

- [ ] **Q1:** No sistema do iFood, identifique pelo menos 3 situações onde o padrão Observer faria sentido além do rastreamento de pedido.
- [ ] **Q2:** Implemente a interface `EstrategiaPagamento` com dois métodos concretos (`PagamentoPIX` e `PagamentoCartao`). Como o Controller usaria essa interface sem conhecer a implementação concreta?
- [ ] **Q3:** Qual a diferença prática entre Strategy e um `if-else` que faz a mesma coisa? Em que ponto o `if-else` se torna problemático?
- [ ] **Q4:** Um sistema tem View, Controller e Model mas todo o código de uma funcionalidade está misturado nos três arquivos. Isso é MVC? Explique.

---

## Ligações
- [[Decorator]] — outro padrão comportamental visto na aula de 20/05
- [[Strategy]] — aprofundamento do padrão
- [[Observer]] — aprofundamento do padrão
- [[Princípio-Open-Closed]] — princípio respeitado pelo Strategy
- [[Acoplamento-Coesao]] — conceitos centrais para entender os benefícios dos padrões

---
*Gerado com Claude · MAP · 29/04/2025*
