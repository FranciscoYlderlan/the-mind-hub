# Requisitos (RF, RNF, RN)

Transcrição dos requisitos do documento-fonte. Cite sempre pelo ID daqui; a numeração do original fica só na coluna Origem.

- **Documento-fonte:** nome, versão e data
- **Preenchido em:** AAAA-MM-DD

## Funcionais (RF)

| ID | Requisito | Origem | Prioridade |
|---|---|---|---|
| RF-01 | O cliente reserva uma sala para uma data e um horário. | Seção 2.1 | Obrigatório |

## Não funcionais (RNF)

| ID | Requisito | Como medir | Origem |
|---|---|---|---|
| RNF-01 | A lista de salas abre em até 2 s com 100 salas. | Tempo até a lista aparecer | Seção 3 |

## Regras de negócio (RN)

| ID | Regra | Entidade | Origem |
|---|---|---|---|
| RN-01 | Uma sala não tem duas reservas no mesmo horário. | ENT-01 | Seção 2.3 |

### Funcionais (RF)

| ID | Requisito | Origem | Prioridade |
|---|---|---|---|
| RF-02 | O sistema guarda os totais de cada extrato importado (entradas, saídas, quantidade e período), por banco, conta e competência, entre uma sessão e outra. | [[geral-contexto]], melhoria (1) do cliente, 2026-11-30 | Obrigatório |
| RF-03 | O usuário vê o total de um mês e a lista dos extratos registrados nesse mês. | [[geral-contexto]], melhoria (1) do cliente, 2026-11-30 | Obrigatório |

### Não funcionais (RNF)

| ID | Requisito | Como medir | Origem |
|---|---|---|---|
| RNF-02 | O histórico mora num arquivo SQLite no app config dir da máquina (no Windows, a mesma pasta do app data), sem servidor. | Arquivo `historico.db` no app config dir; app funciona sem rede | [[geral-decisao-2026-11-30-historico-sqlite]] |
| RNF-03 | O histórico não guarda transações, só os valores macro de cada extrato. | Esquema da tabela sem colunas de lançamento | [[geral-contexto]], fato do cliente |

### Regras de negócio (RN)

| ID | Regra | Entidade | Origem |
|---|---|---|---|
| RN-02 | Existe no máximo um registro por banco + conta + competência. | ENT-02 | [[geral-decisao-2026-11-30-historico-sqlite]] |
| RN-03 | Reimportar uma chave que já existe exige confirmação do usuário, com o total registrado e o novo; o usuário substitui ou cancela. | ENT-02 | [[geral-decisao-2026-11-30-historico-sqlite]] |
| RN-04 | Arquivo com o mesmo hash de um registro existente só gera aviso; o histórico não muda. | ENT-02 | [[geral-decisao-2026-11-30-historico-sqlite]] |
| RN-05 | O total de um mês é a soma de um registro por banco e conta; somar importações repetidas é proibido. | ENT-02 | [[geral-decisao-2026-11-30-historico-sqlite]] |

---

### Funcionais (RF) — linhas novas

| ID | Requisito | Origem | Prioridade |
|---|---|---|---|
| RF-04 | O sistema lê por código os extratos PDF do iFood, da Stone, do Itaú e do PagBank, sem chamar a IA para a leitura. | Melhoria (2) do cliente, 2026-11-30 (`geral-contexto`) | Obrigatório |
| RF-05 | O sistema entrega o extrato à IA quando o código não reconhece o layout ou quando a prova da leitura falha. | Melhoria (2) do cliente; `geral-decisao-2026-11-30-parser-por-banco` | Obrigatório |
| RF-06 | O relatório mostra quem leu o extrato e, na recusa, o código e o motivo. | `docs/MANUTENCAO.md` §3.4 e §3.8 | Obrigatório |

### Não funcionais (RNF) — linhas novas

| ID | Requisito | Como medir | Origem |
|---|---|---|---|
| RNF-04 | A leitura por código dá o mesmo resultado em toda execução. | Ler a mesma fixture duas vezes e comparar transações e prova | `docs/MANUTENCAO.md` §3.4 |
| RNF-05 | A leitura por código não faz chamada de rede. | Teste sem motor de IA: a leitura provada sai igual | `src/adapters/parsers/hybrid.ts` (cabeçalho) |

### Regras de negócio (RN) — linhas novas

| ID | Regra | Entidade | Origem |
|---|---|---|---|
| RN-06 | Zero perdas: a leitura por código só é aceita com a prova completa (ENT-04). Prova incompleta → a IA lê o arquivo inteiro. | ENT-03, ENT-04 | `geral-decisao-2026-11-30-parser-por-banco` |
| RN-07 | O banco é reconhecido pela assinatura do cabeçalho do documento, nunca por uma palavra solta no texto. Um nome de banco na contraparte ou na descrição não reconhece o layout. | ENT-03 | `geral-referencia-formatos-extrato` (Lacunas) |
| RN-08 | Quando o extrato declara saldo inicial ou final, o saldo calculado precisa ser igual ao declarado. | ENT-04 | `geral-referencia-formatos-extrato` (Lacunas) |
| RN-09 | A ordem dos lançamentos (crescente ou decrescente) é detectada pelo próprio saldo, sem presumir. | ENT-03 | `geral-referencia-formatos-extrato` |
| RN-10 | O resultado vem inteiro de uma leitura só: nunca parte do código e parte da IA. | ENT-03 | `docs/MANUTENCAO.md` §3.8 |

---
