# Mudanças do contrato (M)

Uma linha por mudança aprovada pelo humano, a mais recente em cima. Os blocos dizem só o estado atual; a cronologia fica aqui.

| ID | Data | O que mudou | Blocos e IDs afetados | Motivo | Aprovação |
|---|---|---|---|---|---|
| M-04 | 2026-11-30 | ENT-04: a prova não depende do sentido da lista (crescente ou decrescente); páginas fora de ordem dão ERR-16 e vão para a IA | ENT-04, RN-09, ERR-16 | verificação da leitura T2 | aval do humano no chat de 2026-11-30 (diário) |
| M-03 | 2026-11-30 | RNF-02: o banco fica no app config dir (`historico.db`), a mesma pasta do app data no Windows | RNF-02, UC-02, UC-03 | o `tauri-plugin-sql` usa o app config dir | aval do humano no chat de 2026-11-30 (diário) |
| M-02 | 2026-11-30 | ERR-22 só no empate de ordens; nenhuma ordem fecha → ERR-16; ERR-16 conta elos, não dias | ENT-04, ERR-16, ERR-22 | relatório da leitura T2 | aval do humano no chat de 2026-11-30 (diário) |
| M-01 | 2026-11-30 | ENT-02: ERR-24 (`contaRotulo`, `nomeArquivo`), ERR-25 (`importadoEm`, `substituidoEm`); ERR-08 cobre `banco` fora do kebab-case ou acima de 40; definição de `importadoEm` e `substituidoEm` | ENT-02, ERR-08, ERR-24, ERR-25 | relatório do histórico T1 | aval do humano no chat de 2026-11-30 (diário) |
