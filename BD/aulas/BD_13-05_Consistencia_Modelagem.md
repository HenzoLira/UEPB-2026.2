# Consistência na Modelagem — Entidades Implícitas e Relacionamentos Ternários
**Cadeira:** Banco de Dados  
**Data:** 13/05/2025 | **Presença:** sim (chegou atrasado — transcrição complementada com gravação do Rodrigo)  
**Tags:** `#BD` `#modelagem` `#consistencia` `#entidade-associativa` `#relacionamento-ternario` `#agregacao`

---

> [!warning] Contexto da aula
> Aula de correção e discussão de exercício — professor analisou um modelo de sistema de maternidade enviado por um aluno e identificou problemas de consistência. Conteúdo denso de modelagem avançada.
> Próxima aula: continuação da resolução do exercício de pontos turísticos.
>
> **Fonte:** transcrição própria + gravação do Rodrigo (mescladas).

---

## Conceitos-base reativados

> [!tip] Consistência de dados
> Propriedade que garante que os dados no banco representam fielmente a realidade modelada — sem contradições, ambiguidades ou situações impossíveis. Um modelo inconsistente permite inserir dados que violam as regras do negócio.

> [!tip] Entidade associativa / Agregação
> Entidade criada para representar um relacionamento que precisa ter atributos próprios ou se relacionar com outras entidades. No DER é representada por um retângulo envolvendo o relacionamento.

> [!tip] Relacionamento ternário
> Relacionamento que envolve três entidades simultaneamente. Diferente de ter três relacionamentos binários separados — aqui as três entidades participam juntas de um único evento.

---

## O problema — sistema de maternidade

O professor analisou um modelo com as entidades Mãe, Bebê e Médico, onde o médico estava relacionado **diretamente ao bebê**:

```
Mãe (1,N) ──── dá_à_luz ──── (1,1) Bebê
                                      │
Médico (1,N) ──── assiste ──────────┘
```

### Inconsistências geradas por esse modelo

**Problema 1 — Médico desvinculado do parto:**
```
Tabela Bebê:
cod_bebê | cod_mãe | crm_médico | data_nasc
   01    |   MAE01 |   CRM101   | 10/04/2024

Médico CRM101 estava de férias no Japão em abril de 2024.
O banco aceita isso sem reclamar.
```

**Problema 2 — Gêmeos com médicos diferentes no mesmo parto:**
```
Bebê 01 → Mãe M1 → Médico CRM101
Bebê 02 → Mãe M1 → Médico CRM102

Dois bebês da mesma mãe, nascidos no mesmo dia,
com médicos diferentes. Foi um parto ou dois?
O modelo não consegue responder.
```

**Causa raiz:** dois conceitos estão misturados na mesma entidade:
- O **evento** (parto — quando aconteceu, quem realizou, onde)
- A **entidade** (bebê — nome, data de nascimento, dados da pessoa)

> [!tip] Habilidade a desenvolver
> O professor disse: "Eu não espero que vocês tenham essa habilidade agora, mas daqui a alguns meses já devem conseguir — ao modelar, já pensar no projeto lógico e ver se o modelo consegue atender ao que foi pedido."

---

## Sobre o CRM como chave primária

Um aluno sugeriu usar o CRM como identificador do médico. O professor discutiu:

- CRM é regional — o conselho de medicina de Minas Gerais pode ter regras diferentes
- Não se garante que o CRM nunca se repita entre estados
- Domínio externo ao banco = risco de chave primária
- **Recomendação:** criar um código próprio para o médico no banco, mantendo CRM como atributo único mas não como PK

> [!info] Conexão com aula anterior
> Mesma regra discutida na aula de 06/05 — evitar atributos de domínio externo (CPF, RG, CRM) como chave primária. Criar código próprio com auto-incremento.

---

## Soluções propostas

### Opção 1 — Criar entidade Parto (recomendada)

```
Mãe ──(0,N)── realiza ──(1,1)── Parto ──(1,N)── origina ──(1,1)── Bebê
                                   │
                              (1,N)│
                                Médico
                           (ou equipe médica)
```

**Atributos da entidade Parto:**
- `cod_parto` (PK — criado pelo banco)
- `data_inicio`
- `hora_inicio`
- `hora_fim` *(parto pode durar mais de 24h)*
- `local` / `ala`

**Vantagens:**
- Bebê referencia apenas o parto → automaticamente sabe quem é a mãe e o médico
- Gêmeos do mesmo parto têm o mesmo `cod_parto` → consistência garantida
- Médico está vinculado ao evento, não ao bebê individualmente

**Modelo lógico resultante:**
```
Mae(cod_mae*, nome, ...)
Medico(cod_medico*, CRM UNIQUE, nome, especialidade, ...)
Parto(cod_parto*, data_inicio*, hora_inicio*, hora_fim, local,
      #cod_mae*, #cod_medico*)
Bebe(cod_bebe*, nome, data_nasc*,
     #cod_parto*)   ← referencia o parto, não a mãe diretamente
```

### Opção 2 — Relacionamento ternário

```
        Mãe
         │
    ─────PARTO─────
         │        │
       Bebê     Médico
```

Um único relacionamento conectando as três entidades. Os atributos do parto (data, hora, local) ficam no relacionamento.

**Quando usar:** quando o relacionamento entre as três é indissociável — só faz sentido quando os três estão presentes simultaneamente.

**Mapeamento no modelo lógico:** normalmente cria-se uma tabela para o relacionamento ternário, com FK para cada entidade.

### Opção 3 — Tabela associativa simples

Similar à Opção 1, mas surgindo de um relacionamento N:N. Se médico se relaciona com mãe em N:N, a tabela intermediária vira a "Parto". Resultado prático idêntico.

---

## Comparação das soluções

| | Opção 1 (Entidade Parto) | Opção 2 (Ternário) |
|---|---|---|
| Clareza no DER | Alta — entidade explícita | Média — depende de leitura cuidadosa |
| Risco de ciclos | Médio — cuidado ao adicionar relacionamentos extras | Baixo |
| Flexibilidade | Alta — fácil adicionar atributos ao parto | Média |
| Risco de erro | Médio — alunos tendem a criar ciclos acidentalmente | Baixo |
| Recomendação | Professor preferiu esta | Alternativa válida |

---

## O perigo dos ciclos

> [!warning] Evite ciclos no DER
> Um ciclo acontece quando três ou mais entidades estão conectadas entre si por múltiplos relacionamentos criando um "loop". Isso gera redundância e inconsistência.

**Exemplo de ciclo problemático:**
```
Mãe ──── dá_à_luz ──── Bebê
 │                        │
 └──── é_mãe_de ──────────┘   ← redundante! já está em "dá_à_luz"
```

Se o bebê já referencia o parto, e o parto já referencia a mãe, você não precisa de um relacionamento direto entre mãe e bebê. Adicionar esse relacionamento extra cria ciclo e inconsistência.

**Regra do professor:** "Menos é mais no projeto. Se você consegue chegar à informação por um caminho, não precisa criar outro caminho redundante."

---

## Entidades implícitas no minimundo

> [!tip] Habilidade fundamental
> Identificar entidades que **não estão explicitamente mencionadas** no texto, mas são necessárias para modelar corretamente o problema.

**No exemplo da maternidade:** o texto fala em "mãe dá à luz bebê com assistência do médico". A palavra "parto" pode nem aparecer — mas o conceito existe e precisa virar entidade para garantir consistência.

**Como identificar:**
- Quando um relacionamento precisa ter atributos → considere criar uma entidade para ele
- Quando duas entidades participam de um evento que tem propriedades próprias → esse evento pode ser uma entidade
- Quando a cardinalidade gera inconsistências → pode faltar uma entidade intermediária

---

## Diagrama de Classes — solução recomendada

```mermaid
classDiagram
    class Mae {
        cod_mae PK
        nome NOT NULL
        cpf UNIQUE
        telefone
        endereco_rua
        endereco_numero
        endereco_cidade
    }

    class Medico {
        cod_medico PK
        CRM UNIQUE NOT NULL
        nome NOT NULL
        especialidade
        telefone
    }

    class Parto {
        cod_parto PK
        data_inicio NOT NULL
        hora_inicio NOT NULL
        hora_fim
        local
        cod_mae FK NOT NULL
        cod_medico FK NOT NULL
    }

    class Bebe {
        cod_bebe PK
        nome
        data_nasc NOT NULL
        cod_parto FK NOT NULL
    }

    Mae "1" --> "0..*" Parto : realiza
    Medico "1" --> "0..*" Parto : conduz
    Parto "1" --> "1..*" Bebe : origina
```

---

## Observação — data_nasc do bebê vs data do parto

O professor alertou: a data de nascimento do bebê e a data do parto podem ser **diferentes**. O parto pode começar num dia e o bebê nascer no dia seguinte (partos que passam da meia-noite). Por isso:

- `Parto.data_inicio` e `Parto.hora_inicio` — quando o parto começou
- `Bebe.data_nasc` — quando o bebê de fato nasceu (pode ser diferente)

Ambos os atributos são necessários e semanticamente distintos.

---

## Flashcards

**P:** Por que relacionar médico diretamente ao bebê (sem entidade Parto) gera inconsistência?  
**R:** Porque perde-se o vínculo do médico com o evento do parto. O banco aceita associar um médico que não participou do parto, e gêmeos do mesmo parto podem ter médicos diferentes — situação impossível na realidade.

**P:** Qual a diferença entre relacionamento ternário e três relacionamentos binários separados?  
**R:** Ternário: as três entidades participam juntas de um único evento indissociável. Binários separados: cada par se relaciona independentemente, o que pode gerar inconsistências se a participação conjunta for obrigatória.

**P:** O que é uma entidade implícita e como identificá-la?  
**R:** Entidade não mencionada explicitamente no minimundo, mas necessária para garantir consistência. Sinal: quando um relacionamento precisa ter atributos próprios, ou quando a cardinalidade gera situações absurdas.

**P:** Quando um ciclo no DER é problemático?  
**R:** Quando cria um caminho redundante para a mesma informação. Se você já consegue chegar à mãe pelo caminho Bebê → Parto → Mãe, um relacionamento direto Bebê → Mãe é redundante e pode gerar inconsistência.

**P:** Por que a data_nasc do bebê pode ser diferente da data do parto?  
**R:** Partos podem durar mais de 24 horas — começam num dia e o nascimento ocorre no dia seguinte. São dois atributos semanticamente distintos e ambos necessários.

---

## Questões

- [ ] **Q1:** No modelo com entidade Parto, como você garante que gêmeos estejam associados ao mesmo parto? Mostre via esquema lógico.
- [ ] **Q2:** Se a maternidade registrar equipe médica (vários profissionais) em vez de um único médico, como ficaria o modelo? Quais entidades e relacionamentos seriam necessários?
- [ ] **Q3:** Explique o que é um ciclo no DER e por que ele é perigoso. Dê um exemplo de ciclo que poderia ser criado acidentalmente neste modelo de maternidade.
- [ ] **Q4:** Um texto de minimundo descreve: "clientes fazem pedidos em restaurantes e cada pedido é preparado por um chef". Existe uma entidade implícita aqui? Qual seria?

---

## Ligações
- [[BD_11-05_Mapeamento_ER_Relacional]] — algoritmo de mapeamento que se aplica às soluções discutidas
- [[BD_04-05_DER_Avancado]] — herança e agregação no DER estendido
- [[BD_06-05_Modelo_Relacional]] — chaves primárias e domínio externo
- [[Entidade-Associativa]] — quando e como criar tabelas associativas
- [[Relacionamento-Ternario]] — modelagem com três entidades simultâneas

---
*Gerado com Claude · BD · 13/05/2025 · Fontes: transcrição própria + Rodrigo*
