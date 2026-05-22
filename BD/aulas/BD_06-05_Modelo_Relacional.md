# Modelo Relacional — Fundamentos e Integridade
**Cadeira:** Banco de Dados  
**Data:** 06/05/2025 | **Presença:** sim  
**Tags:** `#BD` `#modelo-relacional` `#chave-primaria` `#chave-estrangeira` `#integridade` `#SQL`

---

> [!warning] Contexto da aula
> Continuação direta das aulas de DER (29/04 e 04/05). Professor fechou o modelo conceitual e abriu o modelo relacional. Próxima aula: algoritmo de mapeamento — como transformar o DER em tabelas relacionais.
>
> **Pesquise:** `"Álgebra relacional Edgar Codd"` — fundamento matemático do SQL. O professor disse que quem entende álgebra relacional aprende SQL como "questão de sintaxe".

---

## Conceitos-base reativados

> [!tip] Projeto conceitual vs projeto lógico
> Conceitual: independente de qualquer SGBD — mapeia entidades e relacionamentos. Lógico: você decide usar o modelo relacional, mas ainda sem SGBD específico. Físico: implementação real em MySQL, PostgreSQL, etc.

> [!tip] SQL — linguagem de 4ª geração
> Linguagens de 3ª geração (Java, Python, C) são **procedurais** — você diz *como* fazer. SQL é **declarativa** — você diz *o que* quer, e o SGBD decide como buscar. Isso muda completamente a forma de pensar.

---

## Do modelo conceitual ao relacional

```
Modelo Conceitual (DER)          Modelo Relacional
─────────────────────────────────────────────────────
Entidade              ──────────► Relação (Tabela)
Atributo              ──────────► Coluna
Instância / Tupla     ──────────► Linha (registro)
Atributo identificador ─────────► Chave primária (candidata)
Relacionamento        ──────────► Chave estrangeira / Tabela auxiliar
```

> [!warning] Não suje o conceitual com chaves estrangeiras
> O professor reforçou: chave estrangeira é conceito do modelo relacional, não do conceitual. Misturar os dois limita sua liberdade de usar outros paradigmas (NoSQL, orientado a objetos, etc.) com o mesmo modelo conceitual.

---

## História — Edward Codd e o modelo relacional

- **1970:** Edward Codd (IBM) publica o modelo relacional
- **Primeiro BD relacional:** System R (IBM) → evoluiu para DB2
- **Em seguida:** Oracle, Informix (muito usado nos anos 90)
- **Oracle hoje:** detém também os direitos do Java — comprou a Sun Microsystems
- **SQL:** linguagem padrão que implementa a álgebra relacional de Codd

> [!info] Pesquise
> `"System R IBM história banco de dados"` — o primeiro protótipo de banco relacional, onde SQL nasceu como SEQUEL.

---

## Fundamentos matemáticos do modelo relacional

O modelo relacional é baseado em **teoria dos conjuntos**. Consequências práticas:

| Conceito matemático | Implicação prática |
|---|---|
| Elementos de conjunto são únicos | Toda tupla deve ser única → chave primária |
| Sem ordem em conjuntos | BD não garante ordenação sem ORDER BY |
| Elementos devem ser identificáveis | Todo atributo tem nome único na relação |
| Valores atômicos | Atributos não podem ser listas ou objetos |

---

## Terminologia do modelo relacional

| Termo matemático | Termo comum | O que é |
|---|---|---|
| **Relação** | Tabela | Estrutura que armazena dados |
| **Tupla** | Linha / Registro | Um elemento da relação |
| **Atributo** | Coluna | Propriedade de cada tupla |
| **Domínio** | Tipo de dados | Conjunto de valores possíveis para um atributo |
| **Grau** | — | Número de atributos da relação |
| **Esquema** | Estrutura da tabela | Descrição da relação: nome, atributos, tipos, restrições |
| **Snapshot** | Estado atual | Os dados existentes naquele momento |

> [!warning] Relação ≠ Relacionamento
> No modelo relacional, "relação" significa **tabela** — conceito matemático. Não confunda com "relacionamento" do DER, que é a associação entre entidades.

---

## A regra de ouro — Atomicidade

> **Todo atributo de toda tupla deve ter valor atômico — um único valor indivisível.**

Isso é o que diferencia o modelo relacional de outros modelos:

```
❌ Não permitido (multivalorado):
Aluno(matricula, nome, telefones=[11999, 11888, 11777])

✅ Correto (atomicidade):
Aluno(matricula, nome)
Telefone(id, matricula_aluno, numero)  ← tabela separada
```

> [!tip] Vindo de orientação a objetos
> Em Java/Python você coloca uma lista dentro de um objeto. No modelo relacional, isso não existe — você cria uma nova tabela. É uma quebra de paradigma que exige treino.

---

## Esquema de uma relação — notação

O professor apresentou a notação que será usada no projeto:

```
NomeDaRelacao(atributo1, atributo2, atributo3, ...)
```

**Exemplo — Aluno:**
```
Aluno(matricula, CPF, RG, nome*, endereco_rua, endereco_numero, interesse)
       ─────────                  ────          * = obrigatório
      (chave primária = sublinhado)
```

- Atributo sublinhado = chave primária
- Asterisco = obrigatório (não pode ser nulo)
- Atributo composto = listado em partes separadas

---

## Conceito de chaves

```mermaid
graph TD
    A[Todos os atributos da entidade] --> B[Superchaves]
    B --> C[Chaves Candidatas superchaves mínimas]
    C --> D[Chave Primária escolhida]
    C --> E[Chaves Alternativas não escolhidas]
```

### Superchave
Qualquer conjunto de atributos que identifica unicamente uma tupla. Pode ter atributos "sobrando".

**Exemplo:** `{matricula, CPF, nome}` é superchave — mas nome é desnecessário para identificar.

### Chave Candidata
Superchave **mínima** — sem atributos redundantes. Qualquer uma poderia ser a chave primária.

**Exemplo:** `{matricula}`, `{CPF}`, `{RG}` são chaves candidatas de Aluno.

### Chave Primária
A chave candidata **escolhida** para ser o identificador oficial da relação.

---

## Boas práticas na escolha da chave primária

> [!warning] Evite atributos de domínio externo como chave primária
> CPF, RG, matrícula da universidade — o SGBD não controla esses valores. Uma "canetada" pode mudar o formato do CPF, repetir RGs antigos, ou reformular matrículas. Se isso acontecer, sua chave primária quebra.

**Recomendação do professor:** criar um **código próprio** com auto-incremento:

```sql
-- Em vez de usar CPF como chave primária:
CREATE TABLE Aluno (
    codigo_aluno INT AUTO_INCREMENT PRIMARY KEY,  -- gerado pelo SGBD
    CPF          CHAR(11) NOT NULL UNIQUE,        -- ainda armazenado, mas não é a PK
    RG           VARCHAR(20),
    nome         VARCHAR(100) NOT NULL
);
```

Vantagens:
- O SGBD controla e garante unicidade
- Independente de mudanças externas
- Mais eficiente para joins (inteiro vs string longa)

---

## Regras de integridade — os mandamentos do modelo relacional

### 1. Integridade de entidade
> Nenhum valor de chave primária pode ser nulo.

A chave primária é obrigatória por definição — o sublinhado já implica NOT NULL. Não é preciso declarar explicitamente.

### 2. Integridade de chave
> Toda tupla deve ter um conjunto de atributos que a identifica de forma única na relação.

Todo SGBD relacional exige chave primária. Se você não definir, o SGBD cria uma internamente — mas isso é má prática.

### 3. Integridade referencial
> Toda chave estrangeira deve referenciar um valor que existe na tabela referenciada — ou ser nula (se permitido).

```
Departamento(cod_depto, nome, matricula_gerente*)
                               ──────────────────
                               FK → Funcionario.matricula

Se matricula_gerente = 210, então 210 deve existir em Funcionario.
Se não existir → violação de integridade referencial → SGBD rejeita.
```

---

## Comportamentos em cascata (ON DELETE / ON UPDATE)

Quando você tenta deletar um registro que é referenciado por chave estrangeira, o SGBD precisa saber o que fazer:

| Comportamento | SQL | O que faz |
|---|---|---|
| **RESTRICT** (padrão) | `ON DELETE RESTRICT` | Proíbe a deleção se houver referências |
| **CASCADE** | `ON DELETE CASCADE` | Deleta automaticamente todos os registros que referenciam |
| **SET NULL** | `ON DELETE SET NULL` | Seta a chave estrangeira como nula nos registros que referenciam |
| **SET DEFAULT** | `ON DELETE SET DEFAULT` | Coloca um valor padrão nos registros que referenciam |

> [!warning] CASCADE é perigoso
> O professor foi explícito: `ON DELETE CASCADE` pode apagar dados em cadeia sem você perceber. Use com muita cautela e só quando a semântica do modelo exige (ex: dependentes de funcionário — se o funcionário é apagado, faz sentido apagar os dependentes).

**Exemplo seguro vs perigoso:**

```sql
-- ✅ Seguro: apagar funcionário apaga seus dependentes (entidade fraca)
FOREIGN KEY (matricula_funcionario) REFERENCES Funcionario(matricula)
    ON DELETE CASCADE

-- ⚠️ Perigoso: apagar departamento apaga todos os funcionários?
-- Provavelmente não é o que você quer. Use RESTRICT ou SET NULL.
FOREIGN KEY (cod_depto) REFERENCES Departamento(cod_depto)
    ON DELETE RESTRICT
```

---

## Diagrama de Classes — modelo relacional

```mermaid
classDiagram
    class Funcionario {
        matricula PK
        CPF UNIQUE NOT NULL
        nome NOT NULL
        salario
        cod_depto FK
    }

    class Departamento {
        cod_depto PK
        nome NOT NULL
        matricula_gerente FK
    }

    class Dependente {
        id_dependente PK
        matricula_funcionario FK
        nome NOT NULL
        parentesco
    }

    Funcionario "1" --> "1" Departamento : trabalha em
    Departamento "1" --> "0..1" Funcionario : gerenciado por
    Funcionario "1" --> "0..*" Dependente : possui
```

---

## Conexão com SQL

O esquema da relação se transforma diretamente em `CREATE TABLE`:

```sql
-- Notação lógica:
-- Aluno(codigo_aluno, CPF*, RG, nome*, endereco_rua, endereco_numero)

-- Projeto físico em SQL:
CREATE TABLE Aluno (
    codigo_aluno  INT          AUTO_INCREMENT PRIMARY KEY,
    CPF           CHAR(11)     NOT NULL UNIQUE,
    RG            VARCHAR(20),
    nome          VARCHAR(100) NOT NULL,
    endereco_rua  VARCHAR(150),
    endereco_num  VARCHAR(10)
);
```

> [!info] Pesquise
> `"AUTO_INCREMENT MySQL vs SERIAL PostgreSQL"` — cada SGBD tem sua sintaxe para chave auto-gerada. MySQL usa AUTO_INCREMENT, PostgreSQL usa SERIAL ou GENERATED ALWAYS AS IDENTITY.

---

## Próxima aula

O professor anunciou: **algoritmo de mapeamento** — as regras para transformar cada elemento do DER em tabelas relacionais. Inclui como tratar relacionamentos 1:1, 1:N, N:N, entidades fracas, atributos multivalorados e herança.

---

## Flashcards

**P:** Qual a diferença entre superchave, chave candidata e chave primária?  
**R:** Superchave: qualquer conjunto de atributos que identifica unicamente. Chave candidata: superchave mínima (sem atributos desnecessários). Chave primária: a chave candidata escolhida como identificador oficial.

---

**P:** Por que o modelo relacional não permite atributos multivalorados?  
**R:** Pela regra de atomicidade — todo atributo deve ter valor único e indivisível. É um conceito matemático da teoria de conjuntos. A solução é criar uma tabela separada.

---

**P:** Por que evitar CPF ou RG como chave primária?  
**R:** Esses atributos têm domínio externo ao SGBD — uma mudança no formato ou regra do governo pode quebrar sua chave primária. Melhor criar um código próprio com auto-incremento.

---

**P:** O que é integridade referencial?  
**R:** Restrição que garante que toda chave estrangeira referencia um valor que existe na tabela referenciada. O SGBD rejeita automaticamente inserções ou deleções que violem essa regra.

---

**P:** Qual a diferença entre ON DELETE CASCADE e ON DELETE RESTRICT?  
**R:** CASCADE apaga automaticamente todos os registros que referenciam o deletado. RESTRICT (padrão) proíbe a deleção se houver referências. CASCADE é perigoso — pode apagar dados em cadeia sem perceber.

---

## Questões

- [ ] **Q1:** Uma tabela de Pedidos tem chave estrangeira para Cliente. Se você deletar um Cliente que tem pedidos, o que acontece com cada comportamento: RESTRICT, CASCADE, SET NULL?
- [ ] **Q2:** Por que o banco de dados não garante ordenação sem ORDER BY? Qual o fundamento matemático disso?
- [ ] **Q3:** Crie o esquema (notação lógica) para as entidades: Produto(código, nome, preço, categoria) e Categoria(código, nome). Defina as chaves primárias e a chave estrangeira.
- [ ] **Q4:** Se um atributo multivalorado (ex: telefones de um aluno) não pode existir no modelo relacional, como você resolve isso? Escreva o esquema das relações resultantes.

---

## Ligações
- [[BD_04-05_DER_Avancado]] — aula anterior: DER completo com entidades fracas e herança
- [[BD_29-04_DER_Niveis_Abstracao]] — níveis de abstração e o papel do modelo relacional
- [[Algebra-Relacional]] — fundamento matemático do SQL
- [[SQL-CREATE-TABLE]] — implementação física do esquema relacional
- [[Integridade-Referencial]] — aprofundamento das regras de integridade
- [[Mapeamento-DER-Relacional]] — próxima aula: algoritmo de transformação

---
*Gerado com Claude · BD · 06/05/2025*
