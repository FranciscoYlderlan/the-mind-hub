---
tipo: plano
funcionalidade: geral
status: em-uso
criado: 2026-12-01
---
# 🧪 Fluxos de teste e roteiro do humano

> [!tldr] Em uma linha
> Os fluxos de teste do histórico e da leitura determinística, e o roteiro final curto para o aceite do humano no app instalado.

## Fluxos registrados

### historico-extratos (2026-12-01)
- **Contexto:** [[historico-extratos-contexto]] · **UC:** UC-02, UC-03

| #   | AC    | Faça                                        | Clique em          | Esperado                                                                                    |
| --- | ----- | ------------------------------------------- | ------------------ | ------------------------------------------------------------------------------------------- |
| 1   | AC-05 | Solte um extrato de um mês novo             | "Conciliar"        | O relatório mostra "Registrado no histórico" e o total do mês                               |
| 2   | AC-08 | Concilie de novo o mesmo arquivo            | "Conciliar"        | Aviso "Este arquivo já foi importado em DD/MM/AAAA"; nenhuma planilha                       |
| 3   | AC-06 | Concilie outro arquivo da mesma conta e mês | "Substituir"       | O diálogo mostra o total registrado e o novo; o histórico mostra a data em "Substituído em" |
| 4   | AC-17 | Abra o histórico                            | "Histórico"        | O total do mês soma um registro por conta; colunas com quantidade e substituído em          |
| 5   | AC-10 | Concilie um extrato sem número de conta     | "Gravar" no pedido | O app pede banco e conta antes da planilha; grava com a conta digitada                      |
| 6   | AC-20 | Feche o app, desligue a rede e abra de novo | "Histórico"        | Os registros continuam lá                                                                   |

### leitura-deterministica (2026-12-01)
- **Contexto:** [[leitura-deterministica-contexto]] · **UC:** UC-04
- Adversarial não rodou (decisão de orçamento do humano, 2026-12-01).

| # | AC | Faça | Clique em | Esperado |
|---|---|---|---|---|
| 1 | AC-21 a AC-24 | Concilie o PDF real de cada banco (PagBank, iFood, Stone, Itaú) | "Conciliar" | O relatório mostra "Leitura direta (<banco> · PDF)" e "leitura provada" |
| 2 | AC-25 | Concilie um PDF de outro banco | "Conciliar" | O relatório mostra "Leitura por IA", sem motivo de recusa |

## Roteiro final

Versão testada: PR #1, branch `release/melhorias-2026-12` em `86bad88` · Data: 2026-12-01. Rode no app instalado (`npm run tauri dev` ou o build), com os PDFs da pasta `Downloads\extratos`.

### Parte 1: tarefas sem ajuda

| # | Tarefa | UC | ✔/✘ | Onde travou | Observação |
|---|---|---|---|---|---|
| 1 | Concilie o extrato da Stone e descubra quanto entrou no mês. | UC-02, UC-03, UC-04 | | | |
| 2 | Importe de novo o mesmo extrato e veja o que o app diz. | UC-02 | | | |

### Parte 2: fluxos guiados

| Fluxo | Passo | AC | Faça | Clique em | Esperado | ✔/✘ | Observação |
|---|---|---|---|---|---|---|---|
| A | 1 | AC-21 a AC-24 | Concilie os 4 PDFs, um por vez | "Conciliar" | Cada relatório mostra "Leitura direta (<banco> · PDF)" | | |
| A | 2 | AC-05 | Em cada relatório | — | Selo "Registrado no histórico" com o total do mês | | |
| A | 3 | AC-17 | Abra o histórico e troque de mês | "Histórico" | Um registro por conta; total do mês certo | | |
| B | 1 | AC-08 | Concilie de novo o PDF do iFood | "Conciliar" | Aviso de arquivo já importado; nada muda | | |
| B | 2 | AC-07 | Concilie o segundo PDF da Stone (só agosto) | "Cancelar" no diálogo | Volta à tela principal; o registro não muda | | |
| B | 3 | AC-06 | Repita e escolha substituir | "Substituir" | O histórico mostra a data em "Substituído em" | | |
| C | 1 | AC-20 | Feche o app, desligue a rede e abra de novo | "Histórico" | Os registros continuam lá | | |

### Cobertura por funcionalidade

| Funcionalidade | Tarefa (parte 1) | Fluxo (parte 2) |
|---|---|---|
| [[historico-extratos-contexto]] | 1, 2 | A, B, C |
| [[leitura-deterministica-contexto]] | 1 | A |

### Aceite do humano
- **Aceite:** `[a preencher]` · **Data:** · **Observação:**

## Achados

| # | Parte e linha | O que aconteceu | Opção escolhida | Nota gerada |
|---|---|---|---|---|

### 🔗 Conexões
- Projeto: [[geral-contexto]] · Roteiro: [[geral-plano]]
- Quem prova antes: [[modelo-briefing-subagente]]
- Contrato: Contrato funcional (no Vault)
