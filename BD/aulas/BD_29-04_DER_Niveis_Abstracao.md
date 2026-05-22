# DER e Níveis de Abstração
**Cadeira:** Banco de Dados  
**Data:** 29/04/2025 | **Presença:** sim  
**Tags:** `#BD` `#DER` `#niveis-de-abstracao` `#cardinalidade` `#entidade-relacionamento`

---

> [!warning] Contexto da aula
> Professor retomou definições de banco de dados e níveis de abstração da aula anterior antes de entrar no DER. O parêntese sobre internet vs web foi introdutório.
> **Pesquise:** `"Notação de Chen DER"` — o professor usa essa notação, a mais cobrada em provas de BD.

---

## Conceitos-base reativados

> [!tip] SGBD
> Software que gerencia o banco de dados. Resolve acesso concorrente, organiza filas de requisições, controla permissões. Exemplos: MySQL, PostgreSQL, SQL Server.

> [!tip] BD vs busca na web
> **Consulta em BD:** comprometida com completude — traz *todos* os registros que atendem ao critério, sintaticamente exatos.  
> **Busca na web:** não comprometida com completude — traz os *mais relevantes*, com preocupação semântica.

---

## Níveis de Abstração

```
┌──────────────────────────────────┐
│         NÍVEL DE VISÃO           │  ← usuários enxergam subconjuntos
│  (externo / visão do usuário)    │     independente de SGBD
├──────────────────────────────────┤
│        NÍVEL CONCEITUAL          │  ← entidades, relacionamentos,
│    (independente de SGBD)        │     atributos — o "quê" armazenar
├──────────────────────────────────┤  ← linha: acima independente,
│         NÍVEL LÓGICO             │     abaixo dependente do SGBD
│      (modelo relacional)         │  ← tabelas, chaves, álgebra relacional
├──────────────────────────────────┤
│         NÍVEL FÍSICO             │  ← SGBD real, estruturas de dados,
│      (dependente de SGBD)        │     índices, tipos
└──────────────────────────────────┘
```

| Nível | Pergunta | Ferramenta |
|---|---|---|
| Conceitual | O *quê* armazenar? | DER |
| Lógico | *Como* organizar? | Tabelas, notação simplificada |
| Físico | *Onde* e com qual SGBD? | SQL, CREATE TABLE, índices |

> [!warning] Importante para o projeto
> A **primeira entrega** é o nível conceitual: DER + Dicionário de Dados. Sem SQL ainda.

---

## Diagrama de Entidade e Relacionamento (DER)

Ferramenta para capturar *o que* será implementado, sem preocupação com tecnologia. Usada para conversar com clientes e coletar requisitos.

> [!tip] Minimundo
> Parte do problema que você vai resolver. Você recebe um texto descrevendo a empresa e os processos. A partir dele identifica entidades, atributos e relacionamentos.

### Elementos do DER

| Elemento | Símbolo | Descrição |
|---|---|---|
| Entidade | Retângulo | Objeto do mundo real com existência independente |
| Atributo | Elipse | Propriedade de uma entidade ou relacionamento |
| Atributo identificador | Elipse **sublinhada** | Identifica unicamente cada instância — obrigatório |
| Relacionamento | Losango | Associação entre entidades |
| Entidade fraca | Retângulo duplo | Depende de outra entidade para existir |

---

## Diagrama de Classes do DER

```mermaid
classDiagram
    class Funcionario {
        matricula
        nome
        salario
    }

    class Departamento {
        codigo
        nome
        local
    }

    class Projeto {
        numero
        nome
        local
    }

    Funcionario "1,N" --> "1,1" Departamento : trabalha para
    Departamento "1,1" --> "1,N" Projeto : controla
    Funcionario "0,N" --> "1,N" Projeto : trabalha em
    Funcionario "0,N" --> "0,1" Funcionario : supervisiona
    Funcionario "0,1" --> "1,1" Departamento : gerencia
```

---

## Cardinalidade — o coração do DER

> [!warning] Atenção máxima — vale nota
> Não colocar cardinalidade = zero na prova. Notação correta é com **mínimo e máximo**: `(1,N)` e não apenas `N`.

### Como ler a cardinalidade

Leitura sempre no **singular**, da entidade onde você está em direção à outra. **Ignore a cardinalidade do seu próprio lado** e leia a do outro.

**Exemplo:** `Funcionário (1,N) — trabalha para — (1,1) Departamento`

- De Funcionário → "Um funcionário trabalha para **um** departamento" (lê lado Departamento: máx 1)
- De Departamento → "Um departamento tem **vários** funcionários" (lê lado Funcionário: máx N)
- Mínimo 1 nos dois lados = presença obrigatória nos dois lados

### Tipos de relacionamento

| Tipo | Exemplo | Regra no projeto lógico |
|---|---|---|
| **1 para 1** | Funcionário gerencia Departamento | Chave estrangeira no lado "fraco" (duplo contorno) |
| **1 para N** | Departamento controla Projetos | Chave estrangeira sempre no lado N — regra fixa |
| **N para N** | Funcionário trabalha em Projetos | Gera **terceira tabela** no projeto lógico |

> [!tip] Duplo contorno em 1:1
> Indica o lado fraco — onde vai a chave estrangeira no projeto lógico. Mensagem direta para quem implementa.

---

## Atributos em relacionamentos

Relacionamentos também podem ter atributos:

```
Funcionário ──── trabalha em ──── Projeto
                      │
                 num_horas     ← pertence ao relacionamento, não às entidades
```

Se um funcionário trabalha em vários projetos com horas diferentes, esse atributo pertence ao **relacionamento**, não à entidade.

---

## Autorrelacionamento

Quando uma entidade se relaciona consigo mesma:

```
           supervisiona
Funcionário ─────────── Funcionário
 (supervisor)             (supervisionado)
   (0,N)                    (0,1)
```

- Um funcionário supervisiona zero ou vários outros
- Um funcionário é supervisionado por zero ou um
- Os **papéis** ficam indicados nas linhas

> [!info] Pesquise
> `"Autorrelacionamento banco de dados"` — comum em redes sociais, hierarquias organizacionais, categorias de produtos.

---

## Processo de projeto

```
Texto do minimundo (requisitos)
        ↓
Análise de requisitos
        ↓
Projeto conceitual → DER + Dicionário de Dados   ← primeira entrega
        ↓
Projeto lógico → tabelas, chaves (algoritmo de mapeamento)
        ↓
Projeto físico → SQL, CREATE TABLE, SGBD escolhido
```

> [!warning] Processo reverso — normalização
> Quando o cliente entrega planilhas prontas (CSV, Excel), você faz o processo inverso com **normalização** — organiza em projeto lógico correto. Haverá aulas específicas.

---

## Checklist da primeira entrega

- [ ] DER completo com cardinalidades mínimo e máximo em todos os relacionamentos
- [ ] Todo atributo identificador sublinhado
- [ ] Dicionário de dados (entidade, atributo, tipo, PK/FK, obrigatoriedade)

---

## Flashcards

**P:** Qual a diferença entre consulta em BD e busca na web?  
**R:** Consulta em BD é comprometida com completude — traz todos os registros exatos. Busca na web traz os mais relevantes com preocupação semântica, sem garantia de completude.

---

**P:** O que é o minimundo no contexto de BD?  
**R:** A parte do problema que será automatizada, descrita em texto com processos da empresa, do qual se extraem entidades, atributos e relacionamentos.

---

**P:** Como ler a cardinalidade em um DER?  
**R:** Da entidade onde você está em direção à outra, no singular, ignorando a cardinalidade do seu próprio lado. Sempre mínimo e máximo: (0,N), (1,1), etc.

---

**P:** Quando um relacionamento N:N gera uma terceira tabela?  
**R:** Sempre. Todo relacionamento muitos para muitos gera uma nova tabela com as chaves estrangeiras das duas entidades.

---

**P:** Relacionamentos podem ter atributos?  
**R:** Sim. Quando um dado não pertence a nenhuma entidade isolada, mas à associação entre elas. Ex: num_horas em "Funcionário trabalha em Projeto".

---

## Questões

- [ ] **Q1:** Desenhe o DER de um sistema simples: Aluno, Disciplina e Turma. Defina cardinalidades e atributos identificadores.
- [ ] **Q2:** Por que um relacionamento N:N gera uma terceira tabela no projeto lógico? Explique com exemplo.
- [ ] **Q3:** Um funcionário pode trabalhar em zero projetos (0,N) mas um projeto precisa de pelo menos um funcionário (1,N). O que isso significa semanticamente?
- [ ] **Q4:** Qual a diferença entre entidade fraca e o "lado fraco" de um relacionamento 1:1?

---

## Ligações
- [[Normalização]] — processo inverso: partir de planilhas e organizar em projeto lógico
- [[Modelo-Relacional]] — nível lógico: tabelas, chaves, álgebra relacional
- [[Dicionário-de-Dados]] — segundo artefato da primeira entrega
- [[Cardinalidade-DER]] — aprofundamento das notações

---
*Gerado com Claude · BD · 29/04/2025*
