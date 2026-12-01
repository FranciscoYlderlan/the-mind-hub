# Mudanças do contrato (M)

Uma linha por mudança aprovada pelo humano, a mais recente em cima. Os blocos dizem só o estado atual; a cronologia fica aqui.

| ID | Data | O que mudou | Blocos e IDs afetados | Motivo | Aprovação |
|---|---|---|---|---|---|
| M-07 | 2026-12-01 | Correções de fato: o iFood declara só o saldo final (AC-22, FA-09); AC-23 com 849 elos conferidos; ERR-16 ganha a mensagem própria da soma total diferente | AC-22, AC-23, UC-04 FA-09, ERR-16 | relatório da leitura T6 e do lote de ajustes | aval do humano no chat de 2026-12-01 (diário) |
| M-06 | 2026-12-01 | Leitura: motivo no formato `CODIGO: frase`; PagBank lê "Saldo anterior/inicial" e "Saldo final" como declarados; ERR-19 também para saldos finais diferentes entre páginas; Itaú com descrição em 1 ou 3 linhas; linha solta ambígua conta como não lida; AC-23 com contraparte quando o extrato traz | UC-04 (Passo 4, FA-09), ENT-04, ERR-19, ERR-23 (observação), AC-23 | relatórios da leitura T3 a T6 | aval do humano no chat de 2026-12-01 (diário) |
| M-05 | 2026-12-01 | Histórico: FA-11 não grava nada antes da conta informada e cancelar = FA-03; FA-04 avisa na tela principal (CMP-04 `desabilitado`) com a data da importação ou da substituição; ERR-14 também para chave repetida no lote; CMP-02 sem estado `erro`; CMP-03 recebe o total já somado; ENT-02 cita a decisão do total | UC-02 (FA-04, FA-11), CMP-02, CMP-03, CMP-04, ERR-14, ENT-02 | relatórios do histórico T2, T4, T5, T6 e T7 | aval do humano no chat de 2026-12-01 (diário) |
| M-04 | 2026-11-30 | ENT-04: a prova não depende do sentido da lista (crescente ou decrescente); páginas fora de ordem dão ERR-16 e vão para a IA | ENT-04, RN-09, ERR-16 | verificação da leitura T2 | aval do humano no chat de 2026-11-30 (diário) |
| M-03 | 2026-11-30 | RNF-02: o banco fica no app config dir (`historico.db`), a mesma pasta do app data no Windows | RNF-02, UC-02, UC-03 | o `tauri-plugin-sql` usa o app config dir | aval do humano no chat de 2026-11-30 (diário) |
| M-02 | 2026-11-30 | ERR-22 só no empate de ordens; nenhuma ordem fecha → ERR-16; ERR-16 conta elos, não dias | ENT-04, ERR-16, ERR-22 | relatório da leitura T2 | aval do humano no chat de 2026-11-30 (diário) |
| M-01 | 2026-11-30 | ENT-02: ERR-24 (`contaRotulo`, `nomeArquivo`), ERR-25 (`importadoEm`, `substituidoEm`); ERR-08 cobre `banco` fora do kebab-case ou acima de 40; definição de `importadoEm` e `substituidoEm` | ENT-02, ERR-08, ERR-24, ERR-25 | relatório do histórico T1 | aval do humano no chat de 2026-11-30 (diário) |
