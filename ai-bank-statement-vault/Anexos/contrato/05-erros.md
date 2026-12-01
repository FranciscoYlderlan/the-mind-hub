# Catálogo de erros (ERR)

Um erro por condição. O código do ERR é o código de erro que o servidor devolve; o frontend mostra a mensagem daqui. Fluxo de exceção (FE) só referencia um ERR. Duas condições diferentes nunca dividem a mesma mensagem.

| ID | Código no servidor | Condição de disparo | Tratamento | Mensagem ao usuário | Estado final |
|---|---|---|---|---|---|
| ERR-01 | `RESERVA_SOBREPOSTA` | a sala já tem reserva que se sobrepõe ao horário | voltar | Essa sala já está reservada nesse horário. Escolha outro. | nada gravado; dados mantidos |
| ERR-02 | `INICIO_NO_PASSADO` | o início é anterior a agora | bloquear | Escolha um início a partir de agora. | campo destacado |
| ERR-03 | `PESSOAS_NAO_NUMERICO` | `pessoas` não é um número inteiro | bloquear | Informe o número de pessoas só com algarismos. | campo destacado |
| ERR-04 | `PESSOAS_FORA_DA_FAIXA` | `pessoas` fora de 1 a 20 | bloquear | A sala comporta de 1 a 20 pessoas. | campo destacado |
| ERR-05 | `SALA_INATIVA` | a sala escolhida não está ativa | voltar | Essa sala não está disponível. Escolha outra. | nada gravado; lista de salas recarregada |
| ERR-06 | `FIM_ANTES_DO_INICIO` | o fim é antes ou igual ao início | bloquear | O fim precisa ser depois do início. | campo destacado |

## Tratamentos

- **repetir:** falha passageira (rede, servidor ocupado); o usuário pode tentar de novo.
- **voltar:** o usuário corrige e reenvia.
- **bloquear:** não segue até corrigir; quando der, o próprio campo impede o valor (ex.: só aceita algarismos).
- **informar:** não é falha do usuário. O sistema segue por outro caminho (a IA) e mostra o motivo no relatório. O usuário não precisa agir.

| ID | Código no servidor | Condição de disparo | Tratamento | Mensagem ao usuário | Estado final |
|---|---|---|---|---|---|
| ERR-07 | `HISTORICO_FALHA_GRAVAR` | o SQLite recusa ou falha a gravação dos registros (disco cheio, arquivo travado, erro de SQL) | repetir | Não consegui gravar o histórico deste extrato. A planilha foi gerada. Tente gravar de novo. | histórico sem mudança |
| ERR-08 | `EXTRATO_SEM_CONTA` | o extrato não traz banco ou número de conta identificável (`AccountRef.id` sem algarismos ou com banco `conta`), ou o `banco` sai fora do kebab-case ou acima de 40 caracteres | voltar | Não identifiquei o banco e a conta deste extrato. Escolha ou digite os dois para gravar no histórico. | nada gravado até o usuário informar a conta |
| ERR-09 | `HISTORICO_INDISPONIVEL` | o arquivo do histórico não abre, não lê ou a migração falha | repetir | Não consegui abrir o histórico. Feche e abra o app e tente de novo. | nada muda |
| ERR-10 | `COMPETENCIA_INVALIDA` | `competencia` fora de `AAAA-MM` ou da faixa | bloquear | O mês deste extrato veio inválido. O histórico não foi alterado. | nada gravado no histórico |
| ERR-11 | `PERIODO_INVALIDO` | período fora da competência ou início depois do fim | bloquear | O período deste extrato não fecha com o mês. O histórico não foi alterado. | nada gravado no histórico |
| ERR-12 | `TOTAL_INVALIDO` | total negativo ou não inteiro, ou quantidade menor que 1 | bloquear | Os totais deste extrato vieram inválidos. O histórico não foi alterado. | nada gravado no histórico |
| ERR-13 | `HASH_INVALIDO` | o hash do arquivo não tem 64 caracteres hexadecimais | bloquear | Não consegui identificar este arquivo. O histórico não foi alterado. | nada gravado no histórico |
| ERR-14 | `REGISTRO_DUPLICADO` | a gravação viola `UNIQUE(banco, conta, competencia)` sem confirmação de substituição, ou o mesmo lote traz a chave duas vezes | voltar | Este banco, conta e mês já têm registro. Importe de novo para escolher substituir ou cancelar. | nada gravado no histórico |
| ERR-24 | `REGISTRO_TEXTO_INVALIDO` | `contaRotulo` ou `nomeArquivo` vazio, acima do tamanho ou, no nome do arquivo, com caminho | bloquear | O nome da conta ou do arquivo veio inválido. O histórico não foi alterado. | nada gravado no histórico |
| ERR-25 | `REGISTRO_DATA_INVALIDA` | `importadoEm` ou `substituidoEm` fora do ISO 8601 com fuso | bloquear | A data da importação veio inválida. O histórico não foi alterado. | nada gravado no histórico |

---

| ID | Código no servidor | Condição de disparo | Tratamento | Mensagem ao usuário | Estado final |
|---|---|---|---|---|---|
| ERR-15 | `LEITURA_PDF_SEM_TEXTO` | o PDF não tem camada de texto (imagem ou escaneado) | informar | O PDF não tem texto legível. A IA leu o arquivo como imagem. | leitura por IA, documento nativo |
| ERR-16 | `LEITURA_CADEIA_DIVERGENTE` | a soma dos lançamentos de um elo não explica a variação do saldo, ou a soma total não é saldo final − inicial | informar | Elo divergente: A leitura direta não fechou o saldo em {n} elo(s), ex.: {detalhe}. A IA leu o arquivo. Soma total diferente: A soma dos lançamentos (R$ {soma}) não fecha com o saldo final − inicial (R$ {diferenca}). A IA leu o arquivo. | leitura por IA, arquivo inteiro |
| ERR-17 | `LEITURA_LINHA_NAO_LIDA` | sobrou linha da tabela que o parser não interpretou | informar | A leitura direta não entendeu {n} linha(s), ex.: "{linha}". A IA leu o arquivo. | leitura por IA, arquivo inteiro |
| ERR-18 | `LEITURA_FORA_DO_PERIODO` | lançamento com data fora do período declarado | informar | {n} lançamento(s) têm data fora do período do extrato. A IA leu o arquivo. | leitura por IA, arquivo inteiro |
| ERR-19 | `LEITURA_SALDO_DECLARADO_DIVERGENTE` | o saldo inicial ou final calculado difere do declarado no extrato, ou páginas do extrato declaram saldos finais diferentes | informar | O saldo {inicial/final} calculado (R$ {calc}) não bate com o declarado (R$ {decl}). A IA leu o arquivo. | leitura por IA, arquivo inteiro |
| ERR-20 | `LEITURA_SEM_SALDO_PARA_CONFERIR` | nenhum elo de saldo pôde ser conferido | informar | O extrato não trouxe saldo para conferir a leitura direta. A IA leu o arquivo. | leitura por IA, arquivo inteiro |
| ERR-21 | `LEITURA_SEM_LANCAMENTO` | o parser reconheceu o layout e não achou lançamento | informar | A leitura direta não achou lançamentos. A IA leu o arquivo. | leitura por IA, arquivo inteiro |
| ERR-22 | `LEITURA_ORDEM_INDEFINIDA` | as ordens crescente e decrescente fecham o saldo com provas diferentes (empate); se nenhuma fecha, vale ERR-16 | informar | A ordem dos lançamentos não pôde ser confirmada pelo saldo. A IA leu o arquivo. | leitura por IA, arquivo inteiro |
| ERR-23 | `LEITURA_ASSINATURA_AMBIGUA` | o texto casa com a assinatura de mais de um banco | informar | O extrato parece de mais de um banco ({bancos}). A IA leu o arquivo. | leitura por IA, arquivo inteiro |

Observação: o código vai no começo de `StrategyInfo.reason` (`hybrid.ts`), e o relatório (`Report.tsx:185-187`) o mostra junto da frase. O formato é `CODIGO: frase do catálogo` (ex.: `LEITURA_ASSINATURA_AMBIGUA: O extrato parece de mais de um banco (Alfa, Beta). A IA leu o arquivo.`), igual em `StrategyInfo.reason` e no `rejectionReason` dos parsers.

---
