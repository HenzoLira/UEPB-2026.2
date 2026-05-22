# Mapeamento ER → Relacional — Algoritmo de Transformação
**Cadeira:** Banco de Dados  
**Data:** 11/05/2025 | **Presença:** sim (chegou atrasado)  
**Tags:** `#BD` `#mapeamento` `#modelo-relacional` `#chave-estrangeira` `#entidade-fraca` `#transacao`

---

> [!warning] Contexto da aula
> Continuação da aula de 06/05. Professor fechou o modelo relacional e apresentou o algoritmo completo de mapeamento DER → tabelas relacionais. Próxima aula: herança, agregação e associação no modelo relacional.
>
> ⚠️ Você chegou atrasado — parte inicial da aula pode estar incompleta. Se tiver transcrição de colega, vale cruzar a parte de transações.

---

## Conceitos-base reativados

> [!tip] Entidade fraca
> Não tem existência independente — depende de entidade forte. Sua chave primária é composta: chave estrangeira da entidade forte + atributo identificador próprio.

> [!tip] Atributo composto
> Atributo dividido em partes menores (ex: nome → primeiro_nome, nome_inicial, último_nome). No mapeamento, as partes são "achatadas" dentro da própria tabela — não vira tabela separada.

> [!tip] Atributo multivalorado
> Pode ter mais de um valor (ex: telefones, localizações). No modelo relacional vira tabela separada — mesma lógica da entidade fraca.

---

## Transações — conceito introdutório

> [!info] Pesquise
> `"Propriedades ACID banco de dados"` — o professor mencionou o princípio da isolação, que faz parte do acrônimo ACID (Atomicidade, Consistência, Isolação, Durabilidade).

**Transação** = operação que causa mudança de estado no banco (inserção, alteração, remoção).

**Princípio da isolação:** cada transação é executada como se o banco fosse exclusivo para ela — outros usuários não veem as alterações até a transação ser concluída.

### Bancos transacionais vs analíticos

| | Banco Transacional (OLTP) | Banco Analítico (OLAP) |
|---|---|---|
| Foco | Operações em tempo real | Leitura e análise |
| Suporte a transações | Sim | Não (ou mínimo) |
| Uso | Sistemas operacionais de empresa | Data Warehouse, BI |
| Conflito | Leitura vs escrita concorrente | Otimizado para leitura |

---

## Níveis de restrições do modelo relacional

As restrições são organizadas em três níveis, paralelos às camadas de abstração:

```
┌─────────────────────────────────────────────────────┐
│         RESTRIÇÕES INERENTES AO MODELO              │
│  • Ordem das tuplas não determinada                 │
│  • Valores atômicos em todos os atributos           │
│  • Persistência garantida até alteração explícita   │
│  → Garantidas automaticamente por qualquer SGBD     │
├─────────────────────────────────────────────────────┤
│         RESTRIÇÕES BASEADAS EM ESQUEMA              │
│  • Domínio: tipo de cada atributo (INT, VARCHAR...) │
│  • Chave: toda relação tem chave primária única     │
│  • Integridade referencial: FK referencia PK real   │
│  → Definidas no CREATE TABLE, garantidas pelo SGBD  │
├─────────────────────────────────────────────────────┤
│         RESTRIÇÕES BASEADAS EM APLICAÇÃO            │
│  • Cardinalidades específicas (mín. 1 empregado     │
│    por departamento)                                │
│  • Regras de negócio complexas                      │
│  → Implementadas via triggers, procedures, código   │
└─────────────────────────────────────────────────────┘
```

> [!warning] Restrição importante
> Cardinalidade mínima (ex: "departamento deve ter pelo menos 1 funcionário") **não é garantida pelo esquema** — precisa de restrição baseada em aplicação (trigger ou validação no código). O SGBD sozinho não garante isso.

---

## Algoritmo de mapeamento ER → Relacional

O professor apresentou as regras em sequência. É um algoritmo — siga os passos em ordem.

### Passo 1 — Entidades regulares (fortes)

Cada entidade forte vira uma tabela.

**Regras:**
- Atributos simples → colunas diretas
- Atributo composto → "achatar" dentro da mesma tabela (não cria tabela separada)
- Definir chave primária entre as chaves candidatas

**Exemplo:**
```
DER:
Funcionario(matricula, CPF, RG, nome[primeiro, inicial, último], salario, sexo)
                                 ↑ composto

Relacional:
Funcionario(matricula, CPF, RG, primeiro_nome, nome_inicial, ultimo_nome, salario, sexo)
            ─────────
```

### Passo 2 — Entidades fracas

A entidade fraca ganha uma tabela com chave primária **composta**:
- Chave estrangeira da entidade forte (obrigatória)
- Atributo identificador próprio da entidade fraca

**Exemplo:**
```
DER: Dependente é entidade fraca de Funcionario

Relacional:
Dependente(matricula_func, nome_dependente, parentesco, data_nasc)
           ──────────────  ───────────────
           FK obrigatória  parte da PK composta
```

> [!tip] Chave primária da entidade fraca
> Nunca é só o atributo próprio — é sempre a combinação FK + atributo próprio. O atributo próprio sozinho não identifica o dependente univocamente (dois funcionários podem ter dependente com o mesmo nome).

### Passo 3 — Relacionamentos 1:1

A chave estrangeira vai para **apenas uma** das tabelas.

**Como decidir qual lado recebe a FK:**
- **Com duplo contorno:** vai para o lado do duplo contorno (lado "fraco" do relacionamento)
- **Sem duplo contorno:** escolha do projetista — geralmente vai para o lado com cardinalidade obrigatória

**Regra adicional:** todos os atributos do relacionamento acompanham a chave estrangeira.

**Exemplo:**
```
DER: Funcionario (0,1) — gerencia — (1,1) Departamento
     Duplo contorno em Departamento

Relacional:
Departamento(cod_depto, nome, #matricula_gerente*, data_inicio_gerencia*)
                              ↑ FK obrigatória    ↑ atributo do relacionamento
```

> [!warning] Duplo contorno é acadêmico
> O professor avisou: na indústria, poucas equipes usam o duplo contorno no DER. Se não tiver, o projetista decide — geralmente o lado com cardinalidade obrigatória recebe a FK.

### Passo 4 — Relacionamentos 1:N

A chave estrangeira vai **sempre para o lado N** (lado "muitos"). Regra fixa, sem exceção.

**Obrigatoriedade:** determinada pela cardinalidade mínima, não pela regra de mapeamento.

**Exemplo:**
```
DER: Funcionario (1,N) — trabalha em — (1,1) Departamento
     Um funcionário trabalha em exatamente um departamento

Relacional:
Funcionario(matricula, nome, ..., #cod_depto*)
                                  ↑ FK no lado N, obrigatória porque cardinalidade mínima = 1
```

### Passo 5 — Relacionamentos N:N

Cria-se uma **tabela intermediária** com 4 passos:

1. Criar nova tabela para o relacionamento
2. Adicionar FK para cada uma das tabelas relacionadas
3. Trazer todos os atributos do relacionamento para a tabela intermediária
4. Chave primária deve incluir obrigatoriamente as FKs (pode ter atributos adicionais)

**Exemplo:**
```
DER: Funcionario (0,N) — trabalha_em — (1,N) Projeto
     Atributo do relacionamento: num_horas

Relacional:
Trabalha_Em(#matricula_func, #num_projeto, num_horas)
             ──────────────   ───────────
             FK→Funcionario   FK→Projeto  → juntas formam a PK
```

### Passo 6 — Atributos multivalorados

Mapeados como tabela separada — mesma lógica da entidade fraca.

**Exemplo:**
```
DER: Departamento tem atributo multivalorado localizacao

Relacional:
Localizacao(#cod_depto, nome_localizacao)
             ─────────  ─────────────────
             FK obrig.  parte da PK (ou PK própria)
```

---

## Diagrama de Classes — algoritmo completo

```mermaid
classDiagram
    class Funcionario {
        matricula PK
        CPF UNIQUE
        RG
        primeiro_nome NOT NULL
        nome_inicial
        ultimo_nome NOT NULL
        salario
        sexo
        cod_depto FK NOT NULL
    }

    class Departamento {
        cod_depto PK
        nome NOT NULL
        matricula_gerente FK
        data_inicio_gerencia
    }

    class Projeto {
        num_projeto PK
        nome NOT NULL
        localizacao
    }

    class Trabalha_Em {
        matricula_func FK PK
        num_projeto FK PK
        num_horas
    }

    class Dependente {
        matricula_func FK PK
        nome_dep PK
        parentesco
        data_nasc
    }

    class Localizacao_Dept {
        cod_depto FK PK
        nome_localizacao PK
    }

    Funcionario --> Departamento : trabalha em FK
    Departamento --> Funcionario : gerenciado por FK
    Funcionario --> Trabalha_Em
    Projeto --> Trabalha_Em
    Funcionario --> Dependente
    Departamento --> Localizacao_Dept
```

---

## Resumo das regras — tabela rápida

| Elemento do DER | Resultado no modelo relacional |
|---|---|
| Entidade forte | Tabela direta |
| Atributo simples | Coluna |
| Atributo composto | Colunas separadas na mesma tabela ("achatado") |
| Atributo multivalorado | Nova tabela + FK obrigatória |
| Atributo derivado | Nada — calculado por função |
| Entidade fraca | Tabela + PK composta (FK + atributo próprio) |
| Relacionamento 1:1 | FK em um dos lados (duplo contorno decide) |
| Relacionamento 1:N | FK sempre no lado N |
| Relacionamento N:N | Tabela intermediária + 2 FKs na PK |
| Herança | (próxima aula) |
| Agregação | (próxima aula) |

---

## Flashcards

**P:** Em um relacionamento N:N, o que obrigatoriamente deve fazer parte da chave primária da tabela intermediária?  
**R:** As duas chaves estrangeiras (para cada uma das tabelas relacionadas). A PK pode ter atributos adicionais, mas as FKs devem estar incluídas.

---

**P:** Qual a diferença no mapeamento de atributo composto vs atributo multivalorado?  
**R:** Composto é "achatado" dentro da própria tabela (partes viram colunas). Multivalorado vira tabela separada com FK para a entidade original.

---

**P:** Em um relacionamento 1:1 sem duplo contorno no DER, como decidir onde vai a FK?  
**R:** Fica a critério do projetista. Geralmente vai para o lado com cardinalidade obrigatória, ou para o lado que faz mais sentido semanticamente.

---

**P:** A cardinalidade mínima de um relacionamento é garantida pelo esquema ou pela aplicação?  
**R:** Pela aplicação — triggers, procedures ou validação no código. O esquema garante apenas que a FK existe e referencia um valor válido, mas não garante que haverá pelo menos N registros relacionados.

---

**P:** Qual a chave primária de uma entidade fraca no modelo relacional?  
**R:** Composta obrigatoriamente pela FK da entidade forte + atributo identificador próprio da entidade fraca. O atributo próprio sozinho não basta.

---

## Questões

- [ ] **Q1:** Dado o DER: `Aluno (0,N) — se_matricula — (1,N) Turma` com atributo `data_matricula` no relacionamento. Mapeie para o modelo relacional com notação lógica.
- [ ] **Q2:** Um departamento tem atributo multivalorado `telefone` e atributo composto `endereco (rua, numero, cidade)`. Como fica o mapeamento? Quantas tabelas são geradas?
- [ ] **Q3:** Explique por que a regra diz que as FKs "devem fazer parte" da PK da tabela intermediária, e não "são a PK". Em que situação você adicionaria mais atributos à PK?
- [ ] **Q4:** Por que uma restrição como "todo departamento deve ter pelo menos um funcionário" não pode ser garantida por restrições de esquema? Como você implementaria isso?

---

## Checklist para o projeto — primeira entrega

- [ ] Mapear todas as entidades fortes para tabelas
- [ ] Tratar atributos compostos (achatar) e multivalorados (nova tabela)
- [ ] Mapear relacionamentos 1:1 (decidir onde vai a FK)
- [ ] Mapear relacionamentos 1:N (FK sempre no lado N)
- [ ] Mapear relacionamentos N:N (tabela intermediária com 4 passos)
- [ ] Mapear entidades fracas (PK composta)
- [ ] Verificar obrigatoriedade de cada FK baseada na cardinalidade mínima
- [ ] Atualizar dicionário de dados com as novas tabelas geradas

---

## Ligações
- [[BD_06-05_Modelo_Relacional]] — aula anterior: fundamentos do modelo relacional, chaves e integridade
- [[BD_04-05_DER_Avancado]] — DER estendido: herança e agregação (próxima aula no relacional)
- [[Integridade-Referencial]] — comportamentos CASCADE, SET NULL, RESTRICT
- [[SQL-CREATE-TABLE]] — implementação física do esquema mapeado
- [[Transacoes-ACID]] — conceito de transação e propriedades ACID

---
*Gerado com Claude · BD · 11/05/2025*
