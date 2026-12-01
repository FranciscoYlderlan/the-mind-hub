# Modelo de dados e invariantes (ENT)

As validações pertencem à entidade, não à tela: toda tela que mostra ou edita o campo herda as regras daqui. No backend, a entidade é o domínio; no frontend, o schema do campo sai desta tabela. Cada violação tem o seu erro, para a mensagem dizer o que está errado.

## ENT-01 Reserva

### Campos

| Campo | Tipo | Tamanho ou faixa | Obrigatório | Formato | Valores permitidos | Erro por violação |
|---|---|---|---|---|---|---|
| sala | referência | — | sim | id de sala | só sala ativa | inativa: ERR-05 |
| inicio | data e hora | a partir de agora | sim | AAAA-MM-DD HH:mm | — | no passado: ERR-02 |
| fim | data e hora | depois do início, no mesmo dia | sim | AAAA-MM-DD HH:mm | — | antes ou igual ao início: ERR-06 |
| pessoas | inteiro | 1 a 20 | sim | só algarismos | — | não numérico: ERR-03; fora da faixa: ERR-04 |
| observacao | texto | até 200 caracteres | não | livre | — | — |

### Invariantes (nunca violadas, em nenhum fluxo)

- O fim é depois do início (violação: ERR-06).
- A mesma sala não tem duas reservas que se sobrepõem (RN-01; violação: ERR-01).

### Estados do ciclo de vida

| Estado | Entra quando | Pode ir para |
|---|---|---|
| pendente | a reserva é criada | confirmada, cancelada |
| confirmada | o pagamento é aprovado | cancelada, concluida |
| cancelada | o cliente ou o sistema cancela | (final) |
| concluida | o horário termina | (final) |

## ENT-02 Registro de extrato

Um registro por banco + conta + competência. Um arquivo com lançamentos de dois meses gera dois registros, com o mesmo hash. Um arquivo com duas contas gera um registro por conta.

### Campos

| Campo | Tipo | Tamanho ou faixa | Obrigatório | Formato | Valores permitidos | Erro por violação |
|---|---|---|---|---|---|---|
| id | inteiro | ≥ 1, gerado pelo banco | sim (após gravar) | — | — | — |
| banco | texto | 1 a 40 caracteres | sim | kebab-case sem acento (`shortInstitution` de `domain/accountRef.ts`) | diferente de `conta` (o valor padrão quando a instituição falta) | vazio, `conta`, fora do kebab-case ou acima de 40 caracteres: ERR-08 |
| conta | texto | 1 a 30 caracteres | sim | só algarismos (parte numérica do `AccountRef.id`) | — | vazio: ERR-08 |
| contaRotulo | texto | 1 a 120 caracteres | sim | livre (`AccountRef.label`) | — | vazio ou acima de 120 caracteres: ERR-24 |
| competencia | texto | — | sim | `AAAA-MM` (`competenceKey`) | mês 01 a 12; ano 2000 a 2100 | fora do formato ou da faixa: ERR-10 |
| periodoInicio | data | dentro da competência | sim | `AAAA-MM-DD` | data do primeiro lançamento da competência | fora da competência ou depois do fim: ERR-11 |
| periodoFim | data | dentro da competência; ≥ periodoInicio | sim | `AAAA-MM-DD` | data do último lançamento da competência | fora da competência ou antes do início: ERR-11 |
| totalEntradaCentavos | inteiro | ≥ 0 | sim | centavos (T-MONEY) | — | negativo ou não inteiro: ERR-12 |
| totalSaidaCentavos | inteiro | ≥ 0 | sim | centavos, valor absoluto | — | negativo ou não inteiro: ERR-12 |
| quantidadeLancamentos | inteiro | ≥ 1 | sim | — | — | zero, negativo ou não inteiro: ERR-12 |
| hashArquivo | texto | 64 caracteres | sim | SHA-256 dos bytes do arquivo, hexadecimal minúsculo | — | fora do formato: ERR-13 |
| nomeArquivo | texto | 1 a 255 caracteres | sim | nome do arquivo, sem caminho | — | vazio, acima de 255 caracteres ou com `/` ou `\`: ERR-24 |
| estrategiaLeitura | texto | até 60 caracteres | não | id do parser (ex.: `pagbank-pdf`, `ai`) | — | — |
| importadoEm | data e hora | — | sim | ISO 8601 com fuso (`Clock.now()`) | data e hora da primeira importação da chave; a substituição não muda | fora do ISO 8601 com fuso: ERR-25 |
| substituidoEm | data e hora | — | não | ISO 8601 com fuso | data e hora da última substituição; nulo até a primeira | fora do ISO 8601 com fuso: ERR-25 |
| totaisAnteriores | texto (JSON) | — | não | entradas, saídas, líquido, quantidade e hash da versão que saiu | nulo até a primeira substituição; cada substituição acrescenta a versão que saiu | — |

Campo derivado, não gravado: `liquidoCentavos = totalEntradaCentavos − totalSaidaCentavos`.

Os totais somam **todos** os lançamentos lidos do extrato naquela competência, não só os novos gravados na planilha. Assim o total é o do extrato, e a reimportação compara extrato com extrato ([[geral-decisao-2026-11-30-historico-sqlite]]).

### Invariantes (nunca violadas, em nenhum fluxo)

- Um só registro por `banco` + `conta` + `competencia` (RN-02; `UNIQUE` no SQLite; violação: ERR-14).
- `periodoInicio` ≤ `periodoFim`, os dois dentro da `competencia` (violação: ERR-11).
- Totais e quantidade são inteiros não negativos; quantidade ≥ 1 (violação: ERR-12).
- O total do mês soma um registro por chave (RN-05); nenhum código soma duas importações da mesma chave.

### Estados do ciclo de vida

| Estado | Entra quando | Pode ir para |
|---|---|---|
| registrado | a primeira importação da chave grava o registro | substituido |
| substituido | o usuário confirma a substituição (FA-02); a mesma linha recebe os valores novos e `substituidoEm` | substituido (nova substituição) |

Na substituição, o registro guarda a versão que saiu em `totaisAnteriores` ([[geral-decisao-2026-11-30-historico-sqlite]]). O total registrado soma entradas e saídas de todos os lançamentos lidos do arquivo, por competência.

---

## ENT-03 Leitura por código

O resultado de um parser de banco sobre o texto do PDF. Nasce no adapter do parser e chega ao roteador (`hybrid.ts`).

### Campos

| Campo | Tipo | Tamanho ou faixa | Obrigatório | Formato | Valores permitidos | Erro por violação |
|---|---|---|---|---|---|---|
| parserId | texto | — | sim | kebab-case | `pagbank-pdf`, `ifood-pdf`, `stone-pdf`, `itau-pdf` | — |
| banco | texto | — | sim | livre | nome do emissor lido do cabeçalho | — |
| conta | referência | — | sim | `accountRefFor(instituicao, numero)` | igual à que a IA produz para o mesmo extrato | — |
| ordem | enumeração | — | sim | — | `crescente`, `decrescente` | empate (as duas ordens fecham o saldo com provas diferentes): ERR-22; nenhuma ordem fecha: ERR-16 |
| transacoes | lista de Transaction | 1 ou mais | sim | data, descrição, direção, valor em centavos, conta, ordem no arquivo | valor sempre positivo; sinal vira direção | lista vazia: ERR-21 |
| prova | ENT-04 | — | sim | — | — | ver ENT-04 |
| periodoInicio, periodoFim | data | — | não | AAAA-MM-DD | quando o cabeçalho declara | — |

### Invariantes (nunca violadas, em nenhum fluxo)

- A leitura só é aceita quando a prova (ENT-04) está `fechada` (RN-06).
- A leitura aceita contém todas as linhas de lançamento do texto: nenhuma a mais, nenhuma a menos (RN-06).
- Linha de saldo nunca vira transação; vira conferência.
- A leitura aceita não é misturada com a da IA (RN-10).

### Estados do ciclo de vida

| Estado | Entra quando | Pode ir para |
|---|---|---|
| lida | o parser termina de ler o texto | provada, recusada |
| provada | a prova fecha (ENT-04) | (final; a testemunha pode subir o nível para `corroborada`, `docs/MANUTENCAO.md` §3.8) |
| recusada | qualquer item da prova falha | (final; a IA lê o arquivo inteiro) |

## ENT-04 Prova da leitura

A conferência que autoriza a leitura por código. Cada item tem um contador. A prova fecha só com todos os itens no valor exigido.

### Campos

| Campo | Tipo | Tamanho ou faixa | Obrigatório | Formato | Valores permitidos | Erro por violação |
|---|---|---|---|---|---|---|
| elosConferidos | inteiro | 1 ou mais | sim | — | dias (iFood, Itaú, PagBank) ou grupos de saldo (Stone) conferidos contra o anterior | 0: ERR-20 |
| divergencias | inteiro | 0 | sim | — | elos em que a soma dos lançamentos não explica a variação do saldo | acima de 0: ERR-16 |
| linhasNaoLidas | inteiro | 0 | sim | — | linhas da tabela que não viraram lançamento, saldo nem parte de descrição; linhas soltas que não se dividem de um único jeito entre os lançamentos vizinhos também contam | acima de 0: ERR-17 |
| foraDoPeriodo | inteiro | 0 | sim | — | lançamentos com data fora do período declarado | acima de 0: ERR-18 |
| saldoInicialDeclarado | centavos | — | não | inteiro com sinal | saldo anterior do cabeçalho ou da tabela (Itaú: "SALDO ANTERIOR"; PagBank: "Saldo anterior" ou "Saldo inicial", quando o PDF traz) | — |
| saldoFinalDeclarado | centavos | — | não | inteiro com sinal | saldo final do cabeçalho (iFood: "Saldo disponível no final do período"; Itaú: "Saldo total"; PagBank: "Saldo final", quando o PDF traz) | — |
| saldoInicialCalculado | centavos | — | sim | inteiro com sinal | primeiro saldo da cadeia menos o movimento do primeiro elo | — |
| saldoFinalCalculado | centavos | — | sim | inteiro com sinal | último saldo da cadeia | — |
| somaLancamentos | centavos | — | sim | inteiro com sinal | soma de créditos menos débitos lidos | diferente de final − inicial: ERR-16 |
| declaradoConfere | booleano | — | sim | — | verdadeiro quando não há saldo declarado ou quando o declarado é igual ao calculado | falso: ERR-19 |
| primeiroEloSemSaldoAnterior | booleano | — | sim | — | verdadeiro quando o extrato não declara saldo inicial (PagBank, Stone) | — (ver Interpretação) |
| detalhes | lista de texto | — | não | frase curta | primeira divergência e primeira linha não lida, para o relatório | — |
| status | enumeração | — | sim | — | `fechada`, `aberta` | — |

### Invariantes

- `status = fechada` exige: `elosConferidos > 0`, `divergencias = 0`, `linhasNaoLidas = 0`, `foraDoPeriodo = 0`, `declaradoConfere = verdadeiro` e `somaLancamentos = saldoFinalCalculado − saldoInicialCalculado`.
- Com saldo declarado, `saldoInicialCalculado = saldoInicialDeclarado` e `saldoFinalCalculado = saldoFinalDeclarado` (RN-08).
- A prova é calculada pelo saldo agrupado por data (ou por grupo de saldo igual, na Stone). Assim ela não depende do sentido da lista, crescente ou decrescente (RN-09). Páginas fora de ordem são recusadas com ERR-16 e vão para a IA.

### Interpretação do pesquisador [a confirmar]

- Sem saldo inicial declarado, o valor dos lançamentos do primeiro elo não é provado pela cadeia (limite já descrito em `docs/MANUTENCAO.md` §3.4). A falta de um lançamento ali é pega por `linhasNaoLidas = 0`. A leitura é aceita, e a evidência do relatório mostra esse limite ([[geral-decisao-2026-11-30-parser-por-banco]]).

---
