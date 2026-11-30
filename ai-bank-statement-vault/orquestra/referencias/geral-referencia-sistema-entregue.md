---
aliases: [sistema entregue, arquitetura do conciliador, delivered system]
tags: [estudos/programacao]
tipo: referencia
tema: sistema-entregue
status: rascunho
criado: 2026-11-30
origem: repositório conciliador-extratos v1.0.6 (README, docs/MANUTENCAO.md, src/), lido por pesquisador em 2026-11-30
---
# 📚 Sistema entregue: como o conciliador funciona

> [!tldr] Em uma linha
> App desktop Windows que lê o extrato, separa os lançamentos por mês e grava na planilha de fluxo de caixa do cliente, com parser determinístico primeiro e IA quando o código não prova a leitura.

## Fluxo do usuário
- Configurações: chave de API, modelo e "Testar conexão".
- Tela principal: o usuário solta a planilha `.xlsx` (opcional) e o extrato, e clica em Conciliar (README L53-57).
- Ao soltar a planilha, roda a pré-análise: perfil, carteira de regras e sugestões (`src/ui/store.ts:222-250`).
- Telas: `Onboarding`, `Main`, `Report`, `Settings` (`src/ui/screens/`).
- Saída: um arquivo novo `"<nome> - atualizado.xlsx"`; o original não muda (`Report.tsx:84-85`). Sem planilha, nasce "Fluxo de Caixa - novo.xlsx" (`engine.ts:126-129`).
- Colunas gravadas: B data, C descrição, D categoria, F entrada, G saída (`writeToSpreadsheet.ts:11-20`). A linha entra na posição da data; fórmulas e dropdown são estendidos; `fullCalcOnLoad` ativo.
- Google Sheets é opcional e só faz append no fim da aba.

## Arquitetura
- Clean Architecture: `domain/` puro, `application/` com casos de uso e portas, `adapters/` com as implementações (README L76-88).
- Portas (`src/application/ports.ts`): `StatementParser`, `SpreadsheetTarget`, `LedgerRepository` (histórico de hashes), `BackupService`, `Clock`, `SecretsStore`, `AiClient`, `RulesRepository`.
- Rust (`src-tauri/src/lib.rs:184-202`): chamada HTTP à IA, segredos no Credential Manager (`keyring`), `store_read`/`store_write` com escrita atômica no app data, OAuth e Sheets.
- Em TypeScript (WebView): parsers, prompts e validação da IA, deduplicação, escritor cirúrgico do XLSX (`adapters/writers/xlsxSurgical.ts`), relatório e dashboard.
- Comentários velhos em `ports.ts`: L78 cita SQLite e L156 cita Stronghold; o código usa `MemoryLedger` e `keyring`.

## Pipeline de importação
`importStatement.ts:42-161`:
1. Leitura do extrato (parser ou IA).
2. `partitionByCompetence`: agrupa por mês e define a aba (ex.: JULHO).
3. Backup antes de gravar (hoje em memória).
4. Por competência: hashes do ledger e linhas já gravadas na aba, depois `deduplicate`.
5. Gravação local e no Sheets, independentes; `appendLedger`; relatório.

## Deduplicação hoje
- **Contra o ledger:** hash SHA-256 de `data|direção|centavos|descrição normalizada|conta|ordinal no dia` (`domain/transaction.ts:39-77`). O ledger nasce vazio a cada execução (`engine.ts:233`), então não protege entre sessões.
- **Contra a aba da planilha:** chave `data + valor + direção`; cada linha absorve um lançamento só; a descrição só escolhe qual linha (`deduplicate.ts:43-149`). É a única proteção real entre sessões.
- Não há deduplicação dentro do próprio arquivo.
- Pontos cegos: nome divergente pode absorver lançamento legítimo; o mesmo mês por OFX e CSV duplica (OFX traz valor líquido de tarifa).

## Persistência hoje
- Fica salvo: regras do usuário e aliases em `regras.v1.json` no app data, uma carteira por planilha (identificada por hash da estrutura); preferências no localStorage; chaves de API no Credential Manager.
- Não fica salvo: ledger, backup, histórico de importações e totais. Relatório e dashboard valem só para a execução.
- A única memória dos lançamentos é a própria planilha do cliente.
- O roadmap já prevê "Ledger persistente (SQLite)" (MANUTENCAO L1259).

## Uso da IA
- Leitura do extrato quando nenhum parser prova a leitura; testemunha com amostra de 3 blocos quando a prova fecha.
- Perfil da planilha, regras de listagem e colunas calculadas: só em caso ambíguo.
- Categorização: regras do usuário → agente de identidade → regras da casa → IA em lotes (`engine.ts:185-222`).
- Provedores (`adapters/ai/providers.ts:17-45`): OpenAI (padrão `gpt-5.4-nano`), Anthropic, Gemini. Temperatura 0 e JSON schema estrito.
- Arbitragem (`parsers/arbitrate.ts:292-335`): determinístico provado vence; recusado, a IA assume; as duas falham, erro; nunca une as leituras. Detalhe dos formatos: [[geral-referencia-formatos-extrato]].

## Testes
- 30 arquivos em `tests/`, cerca de 495 testes, `npm test` (`vitest run`, ambiente node).
- Opcionais: `ai.integration.test.ts` (chave real) e `arquivosReais.test.ts` (`EXTRATOS_DIR`).

## Limitações e problemas em aberto
- PDF da Stone segue na IA; dele veio a queixa "a planilha ignorou alguns registros".
- `validate_layout_contract` fixo numa planilha de um cliente; `.xls` BIFF recusado; saldo não é remendado; Sheets sem encaixe por data.
- `docs/HANDOFF.md` (2026-08-15) está desatualizado: fala de parsers removidos e 56 testes.
- Problema 6.1 do HANDOFF (barra de loading) sem registro de correção [a confirmar].

> [!warning] Fonte, não regra
> Mudança neste comportamento vira decisão em `funcionalidades/geral/` e contrato em `Anexos/contrato/`.

### 🔗 Conexões
- Projeto: [[geral-contexto]]
- Formatos: [[geral-referencia-formatos-extrato]]
- Mapa: [[moc-orquestra]]
- Regras: [[manual-da-orquestra]]
