# DER Avançado — Atributos, Herança e Agregação
**Cadeira:** Banco de Dados  
**Data:** 04/05/2025 | **Presença:** sim  
**Tags:** `#BD` `#DER` `#atributos` `#heranca` `#agregacao` `#entidade-fraca` `#cardinalidade`

---

> [!warning] Contexto da aula anterior
> Continuação direta da aula de 29/04. Professor retomou cardinalidade, notação pé de galinha e aprofundou tipos de atributos. Finalizou com DER Estendido (herança e agregação).
> **Pesquise:** `"DER Estendido EER banco de dados"` — Extended Entity-Relationship, que é exatamente o que o professor chamou de "diagrama de entidade e relacionamento estendido".

---

## Conceitos-base reativados

> [!tip] Entidade fraca
> Entidade que não tem existência independente — depende de outra para existir. Representada por retângulo duplo. Sua chave primária é formada pela chave estrangeira da entidade forte + algum atributo próprio.

> [!tip] Cardinalidade mínima e máxima
> Sempre representar os dois valores: `(0,N)`, `(1,1)`, etc. Mínimo = obrigatoriedade. Máximo = quantos podem se relacionar. Nunca colocar só `N` ou só `1`.

> [!tip] Chave primária vs atributo identificador
> No DER conceitual, você elege um **atributo identificador** — pode ser RG, CPF, matrícula. A chave primária de fato só é definida no projeto lógico relacional. No diagrama, o sublinhado indica o candidato.

---

## Notação pé de galinha vs notação de Chen

O professor apresentou as duas notações e posicionou:

| | Notação de Chen | Notação pé de galinha |
|---|---|---|
| Semântica | Rica — atributos, losangos, duplos contornos | Reduzida — mais enxuta |
| Uso acadêmico | Predominante | Raro |
| Uso em ferramentas | Raro | Quase universal |
| Atributos multivalorados | Representados | Difícil de representar |
| Recomendação do professor | Prefere Chen para o projeto | — |

> [!warning] Armadilha comum
> Muita gente no mercado já faz o diagrama no estilo pé de galinha misturado com projeto lógico, colocando chaves estrangeiras no DER. **Não faça isso.** Chave estrangeira não pertence ao DER — aparece só no projeto lógico relacional.

---

## Tipos de atributos — resumo completo

```mermaid
classDiagram
    class TiposDeAtributo {
        Simples: valor único, atômico
        Multivalorado: mais de um valor
        Composto: dividido em partes
        Derivado: calculado a partir de outros
        Identificador: chave candidata (sublinhado)
    }
```

### Detalhamento

| Tipo | Símbolo no DER | Exemplo | O que fazer no projeto lógico |
|---|---|---|---|
| **Simples** | Elipse normal | Nome, salário | Vira coluna normalmente |
| **Identificador** | Elipse sublinhada | CPF, matrícula | Vira chave primária |
| **Composto** | Elipse com sub-elipses | Endereço (rua, CEP, cidade) | Cada parte vira coluna separada |
| **Multivalorado** | Elipse com contorno duplo | Telefone, localização | Vira tabela separada |
| **Derivado** | Elipse tracejada | Número de funcionários, idade | **Não vira coluna** — calculado por função/método |

> [!warning] Atributo derivado — não materializar
> Se o atributo é calculado (ex: número de funcionários de um departamento), **não crie uma coluna** para ele. O próprio SGBD ou o programador implementa um método/função para calcular. O tracejado no DER é só para registrar que essa informação existe e precisa ser tratada.

### Atributo multivalorado + composto

Um atributo pode ser **os dois ao mesmo tempo**. Exemplo: um funcionário tem múltiplos endereços (multivalorado) e cada endereço é composto por rua, CEP e cidade (composto). No projeto lógico, vira uma tabela separada com a chave estrangeira do funcionário.

---

## Cascade — eliminação em cascata

Conceito mencionado pelo professor que conecta o DER com SQL:

```sql
-- Quando deletar funcionário, deletar dependentes automaticamente
ON DELETE CASCADE

-- Quando deletar funcionário que gerencia departamento,
-- não deletar o departamento — só remover a referência
ON DELETE SET NULL
```

A semântica do DER (entidade fraca, duplo contorno) guia essa decisão:
- **Dependente é entidade fraca de Funcionário** → CASCADE faz sentido
- **Departamento não depende do gerente para existir** → SET NULL faz sentido

> [!info] Pesquise
> `"ON DELETE CASCADE ON DELETE SET NULL SQL"` — regras de integridade referencial que implementam as decisões do DER no banco físico.

---

## DER Estendido (EER)

Três elementos adicionais ao DER original, surgidos com a orientação a objetos nos anos 90:

### 1. Herança (Generalização/Especialização)

Representa hierarquia entre entidades — como herança em orientação a objetos.

```
         FUNCIONÁRIO
              │
    ┌─────────┼─────────┐
    │         │         │
ENGENHEIRO PROGRAMADOR  ADM
```

#### Caracterizações da herança

| Característica | Significado |
|---|---|
| **Parcial** | Pode existir funcionário que não é nenhum dos tipos especializados |
| **Completa** | Todo funcionário obrigatoriamente pertence a um tipo especializado |
| **Disjunta** | Um funcionário só pode ser de UM tipo (engenheiro OU programador, não os dois) |
| **Sobreposição** | Um funcionário pode ser de MAIS DE UM tipo ao mesmo tempo |

#### Notação no diagrama

No círculo da herança:
- **`d`** (disjoint) = disjunta — um só tipo por vez
- **`o`** (overlap) = sobreposição — pode ter mais de um tipo

#### Combinações possíveis

- **Parcial + Sobreposição** → pode existir funcionário genérico E pode ser de vários tipos
- **Completa + Disjunta** → todo funcionário é exatamente um tipo, sem mistura
- **Completa + Sobreposição** → todo funcionário pertence a pelo menos um tipo, mas pode ser vários

> [!tip] Aplicação no projeto do professor
> O texto da agência de turismo menciona que pontos turísticos só podem ser de 3 tipos: Igreja, Casa de Shows e Museu. Isso é **herança completa e disjunta** — todo ponto turístico é exatamente um dos três tipos.

### 2. Agregação

Usada quando você precisa fazer um **relacionamento entre relacionamentos**.

**Quando usar:** quando uma entidade se relaciona com um relacionamento (e não com uma entidade simples).

**Exemplo clássico — Consulta médica:**

```
Paciente ──── consulta ──── Médico
                  │
             [Agregação]
                  │
             Prescrição
```

A prescrição não é gerada pelo médico sozinho nem pelo paciente sozinho. Ela nasce do **relacionamento de consulta** entre os dois. Por isso, a consulta é "embrulhada" em uma agregação, que se torna uma entidade que pode ter relacionamentos.

**Outros exemplos válidos:**
- Licitação entre Prefeitura e Empresa gera Contrato
- Matrícula de Aluno em Turma gera Histórico

> [!info] Pesquise
> `"Agregação DER banco de dados relacionamento ternário"` — a agregação é uma alternativa mais semântica ao relacionamento ternário.

---

## Diagrama de Classes — elementos do DER Estendido

```mermaid
classDiagram
    class Funcionario {
        matricula
        nome
        salario
        numDependentes
    }
    class Engenheiro {
        crea
        especialidade
    }
    class Programador {
        linguagens
        senioridade
    }
    class ADM {
        certificacoes
    }
    class Dependente {
        nome
        parentesco
        dataNascimento
    }

    Funcionario <|-- Engenheiro : herança
    Funcionario <|-- Programador : herança
    Funcionario <|-- ADM : herança
    Funcionario "1" --> "0..*" Dependente : possui
```

---

## Projeto — informações importantes

> [!warning] Atenção — entregas do projeto
> - Grupos de 1 a 3 pessoas
> - **10 temas disponíveis**, cada combinação tema + SGBD é única — primeiro a escolher fica com ela
> - **Primeira entrega:** DER (Milestone 1) + Dicionário de Dados (Milestone 2)
> - Entrega obrigatoriamente em PDF no Canvas
> - Existe uma rodada de revisão antes da entrega final

**Dicionário de dados deve conter:**
- Nome de cada entidade e atributo
- Tipo do atributo (domínio): VARCHAR, INT, NUMERIC, DATE, etc.
- Se é PK, FK, obrigatório ou opcional
- Descrição do que representa

> [!tip] Dica do professor para identificar entidades no texto
> Leia o minimundo e sublinhe os **substantivos relevantes** — aqueles que precisam de atributos para serem descritos. Se o professor cita algo com características próprias (código, nome, endereço), é candidato a entidade. Se só menciona de passagem sem detalhar, pode ser só atributo.

---

## Tipos de dados SQL — mencionados na aula

| Tipo | Uso |
|---|---|
| `VARCHAR(n)` | Strings de tamanho variável — nomes, descrições |
| `CHAR(n)` | Strings de tamanho fixo — siglas, UF (2 chars) |
| `INT` | Números inteiros |
| `NUMERIC(p, s)` | Números decimais com precisão — valores monetários |
| `DATE` / `DATETIME` | Datas e horas |
| `FLOAT` | Números de ponto flutuante |

> [!info] Pesquise
> `"tipos de dados MySQL PostgreSQL"` — cada SGBD tem variações. O professor recomendou escolher 2-3 SGBDs e estudar a fundo os tipos de cada um.

---

## Flashcards

**P:** Qual a diferença entre atributo multivalorado e atributo composto?  
**R:** Multivalorado pode ter mais de um valor (ex: vários telefones). Composto é dividido em partes menores (ex: endereço = rua + CEP + cidade). Um atributo pode ser os dois ao mesmo tempo.

**P:** Por que atributo derivado não vira coluna no banco?  
**R:** Porque pode ser calculado a partir de outros dados já existentes. Materializar seria redundância — o valor ficaria desatualizado. Um método ou função calcula quando necessário.

**P:** O que é herança completa vs parcial no DER?  
**R:** Completa: todo registro da entidade pai obrigatoriamente pertence a alguma especialização. Parcial: pode existir registro do pai que não pertence a nenhuma especialização.

**P:** Quando usar agregação no DER?  
**R:** Quando uma entidade precisa se relacionar com um relacionamento (e não com uma entidade simples). Sinal: a ação só faz sentido quando duas entidades estão interagindo juntas — ex: prescrição só existe numa consulta entre médico e paciente.

**P:** O que é CASCADE em SQL e de onde vem a decisão de usá-lo?  
**R:** Regra que propaga operações (delete/update) para registros dependentes. A decisão vem da semântica do DER — entidade fraca depende da forte, então faz sentido cascatear a exclusão.

---

## Questões

- [ ] **Q1:** Um funcionário pode ter vários telefones e cada telefone tem DDD e número. Como representar isso no DER? Como ficaria no projeto lógico?
- [ ] **Q2:** No exemplo da agência de turismo com Igrejas, Casas de Shows e Museus — qual tipo de herança (completa/parcial, disjunta/sobreposição) deve ser usada? Justifique.
- [ ] **Q3:** Por que a prescrição médica exige agregação e não apenas um relacionamento ternário entre Médico, Paciente e Prescrição?
- [ ] **Q4:** Qual a diferença prática entre `ON DELETE CASCADE` e `ON DELETE SET NULL`? Em que situação do DER cada um se aplica?

---

## Checklist do projeto — primeira entrega

- [ ] Identificar todas as entidades do minimundo (substantivos com atributos)
- [ ] Definir atributo identificador para cada entidade (sublinhado)
- [ ] Representar todos os tipos de atributos corretamente (simples, composto, multivalorado, derivado)
- [ ] Definir cardinalidades com mínimo e máximo em todos os relacionamentos
- [ ] Identificar entidades fracas e seus relacionamentos de identificação
- [ ] Verificar se há necessidade de herança ou agregação
- [ ] Montar dicionário de dados com domínios (tipos) de cada atributo

---

## Ligações
- [[BD_29-04_DER_Niveis_Abstracao]] — aula anterior, fundamentos do DER
- [[Modelo-Relacional]] — próximo passo: projeto lógico relacional
- [[Normalização]] — técnica para organizar o projeto lógico
- [[Dicionário-de-Dados]] — segundo artefato da primeira entrega
- [[SQL-Tipos-de-Dados]] — tipos usados no dicionário de dados

---
*Gerado com Claude · BD · 04/05/2025*
