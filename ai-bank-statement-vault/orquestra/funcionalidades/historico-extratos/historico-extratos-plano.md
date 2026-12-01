---
tipo: plano
funcionalidade: historico-extratos
status: proposta
criado: 2026-11-30
---
# 📋 Histórico de extratos — plano

> [!warning] Proposta da IA
> Nada aqui é decisão. Decisões ficam nas notas `-decisao-` linkadas abaixo.

## Objetivo desta rodada
Entregar UC-02 e UC-03 do contrato: o app grava os totais de cada extrato em SQLite, pergunta antes de substituir a mesma chave e mostra o total do mês.

## Decisões que este plano respeita
- [[geral-decisao-2026-11-30-historico-sqlite]]

(O dial vem do [[geral-contexto]].)

## Desenho comum (todas as tarefas seguem)
- **Porta** (`src/application/ports.ts`, T1). `LedgerRepository` fica como hoje (`knownHashes` e `appendLedger`, só em memória). Ao lado dele, a porta nova `StatementHistoryRepository` (tipo `HistoryLedger`) tem os métodos do histórico; assim `tests/mocks.ts` não quebra (aval do humano em 2026-11-30):
  - `findRecords(keys: StatementKey[]): Promise<StatementRecord[]>`
  - `findByFileHash(hash: string): Promise<StatementRecord[]>`
  - `saveRecords(records: StatementRecordInput[], opts: { replaceKeys: StatementKey[] }): Promise<void>`: grava tudo ou nada; chave existente fora de `replaceKeys` lança ERR-14; falha de gravação lança ERR-07.
  - `listCompetences(): Promise<string[]>` (da mais recente para a mais antiga) e `listByCompetence(competencia: string): Promise<StatementRecord[]>`.
  - Falha ao abrir ou ler lança ERR-09.
- **Erro:** uma classe `HistoricoError` com `code` igual ao código do ERR (`HISTORICO_FALHA_GRAVAR` … `REGISTRO_DUPLICADO`, `REGISTRO_TEXTO_INVALIDO`, `REGISTRO_DATA_INVALIDA`). A tela traduz o código na mensagem do contrato.
- **Migração no TypeScript:** tabela `schema_version` e `CREATE TABLE statement_record (…, UNIQUE(banco, conta, competencia))`. O plugin do Tauri não roda migração; o mesmo SQL roda no teste.
- **Gravação atômica:** todos os registros de um arquivo numa só instrução `INSERT … ON CONFLICT(banco, conta, competencia) DO UPDATE`, porque o pool do plugin não garante `BEGIN`/`COMMIT` na mesma conexão [a confirmar].
- **Teste sem o Tauri:** o adapter recebe um `SqlExecutor` (`execute(sql, params)`, `select(sql, params)`). No app, o executor chama `plugin:sql|execute` e `plugin:sql|select` por `window.__TAURI__`. No vitest, o executor usa `sql.js` (SQLite em WASM, sem build nativo no Windows), só em `devDependencies`. Alternativa: `node:sqlite` do Node 22; `better-sqlite3` exige compilador nativo no Windows [a confirmar].

## Tarefas

### T1: domínio, porta e fake
- **Faz:** entidade ENT-02 com validação e códigos ERR-08, ERR-10 a ERR-13; hash SHA-256 de bytes; métodos novos da porta; `MemoryLedger` implementa os métodos novos (é o fake dos testes e do modo navegador).
- **Toca em:** `src/domain/statementRecord.ts` (novo), `src/domain/fileHash.ts` (novo), `src/application/ports.ts`, `src/adapters/repo/memoryLedger.ts`, `tests/statementRecord.test.ts` (novo), `tests/memoryLedger.test.ts` (novo)
- **Depende de:** nenhuma
- **Paralelo:** sim, com T3
- **Pronto quando:**
  - [ ] cada linha da tabela de campos de ENT-02 tem um teste de violação com o ERR certo (AC-12 a AC-15 na camada de domínio)
  - [ ] `MemoryLedger.saveRecords` lança ERR-14 para chave existente fora de `replaceKeys` e não grava nada (AC-16 no fake)
  - [ ] `fileHash` do mesmo conteúdo dá o mesmo hash de 64 hexadecimais
- **Prova:** `npm test`, `npx tsc --noEmit`
- **Verificação:**
  - Data: 2026-11-30
  - Critérios ✔/✘ com a prova de cada um: ENT-02 com teste de violação por campo ✔ (50 testes, AC-12 a AC-15); ERR-14 sem gravar nada ✔ (AC-16; o teste falha com a checagem retirada); `fileHash` 64 hexadecimais e vetores SHA-256 ✔. `npm test` 565 passam; `tsc` limpo; diff só nos 6 arquivos. Desvio da porta seguro.
  - Devolvido para correção:

### T2: adapter SQLite e migração
- **Faz:** `SqliteLedger` (implementa a porta sobre `SqlExecutor`), migração versionada, executor do Tauri e executor de teste com `sql.js`.
- **Toca em:** `src/adapters/repo/sqliteLedger.ts` (novo), `src/adapters/repo/sqliteSchema.ts` (novo), `src/adapters/tauri/tauriSqlExecutor.ts` (novo), `tests/sqliteLedger.test.ts` (novo), `tests/support/sqlJsExecutor.ts` (novo), `package.json`, `package-lock.json`
- **Depende de:** T1
- **Paralelo:** sim, com T4, T5 e T6
- **Pronto quando:**
  - [ ] a migração roda duas vezes sem erro e cria `UNIQUE(banco, conta, competencia)`
  - [ ] o mesmo roteiro de testes do fake passa no `SqliteLedger` com `sql.js` (um conjunto de testes para as duas implementações)
  - [ ] gravação com chave existente fora de `replaceKeys` dá ERR-14 e não muda nada (AC-16)
  - [ ] executor que lança vira ERR-07 na gravação e ERR-09 na leitura
  - [ ] `sql.js` só em `devDependencies`; o bundle do app não o importa
- **Prova:** `npm test`, `npx tsc --noEmit`
- **Verificação:**
  - Entrega (2026-11-30): branch `feat/historico-t2-sqlite`, commits `aa5e3c0` a `3c11aa9`; `npm test` 609 passam; `tsc` limpo; `vite build` sem `sql.js`. Tocou também em `tests/memoryLedger.test.ts` (roteiro movido para `tests/support/historyContract.ts`). Verificação na rodada final, depois da T7.
  - Data: 
  - Critérios ✔/✘ com a prova de cada um:
  - Devolvido para correção:

### T3: plugin SQL no Rust
- **Faz:** registra `tauri-plugin-sql` (feature `sqlite`), libera as permissões e tira o `rusqlite` sem uso (conflito de `libsqlite3-sys` [a confirmar]).
- **Toca em:** `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`, `src-tauri/src/lib.rs`, `src-tauri/capabilities/default.json`, `src-tauri/src/application/ports.rs` (só o comentário que cita `rusqlite`)
- **Depende de:** nenhuma
- **Paralelo:** sim, com T1, T2, T4, T5 e T6
- **Pronto quando:**
  - [ ] `cargo check` passa em `src-tauri`
  - [ ] `capabilities/default.json` tem `sql:default` e `sql:allow-execute`, e nada além do que o adapter usa
  - [ ] o arquivo do banco é `sqlite:historico.db`, no app config dir (RNF-02)
- **Prova:** `cargo check` em `src-tauri`; `npx tsc --noEmit`
- **Verificação:**
  - Data: 2026-12-01
  - Critérios ✔/✘ com a prova de cada um: `cargo check --locked` ✔ e `cargo test` 6 de 6 ✔; capabilities só `sql:default` (load, select, close) e `sql:allow-execute` ✔; `historico.db` no app config dir, conferido em `tauri-plugin-sql-2.4.1/src/wrapper.rs` ✔ (RNF-02 já diz app config dir, M-03); `rusqlite` fora, tauri 2.11.5 sem mudança, `sqlx` 0.8.6, um `libsqlite3-sys` ✔. Diff só nos 5 arquivos.
  - Devolvido para correção:

### T4: caso de uso do histórico e total do mês
- **Faz:** monta um registro por banco + conta + competência a partir dos lançamentos lidos; separa novos, conflitos (FA-02) e mesmo arquivo (FA-04); grava conforme a decisão; soma o total do mês por RN-05.
- **Toca em:** `src/application/statementHistory.ts` (novo), `src/application/monthTotals.ts` (novo), `tests/statementHistory.test.ts` (novo), `tests/monthTotals.test.ts` (novo)
- **Depende de:** T1
- **Paralelo:** sim, com T2, T3, T5 e T6
- **Pronto quando:**
  - [ ] arquivo com dois meses gera dois registros com o mesmo hash; arquivo com duas contas gera um registro por conta
  - [ ] conta sem número dá ERR-08 só para ela; as outras seguem (AC-10)
  - [ ] `cancelar` não grava nada (AC-07); `substituir` grava com `substituidoEm` (AC-06); mesmo hash não grava e devolve o aviso com a data (AC-08)
  - [ ] total do mês de AC-17 dá R$ 1.500,00
- **Prova:** `npm test`, `npx tsc --noEmit`
- **Verificação:**
  - Entrega (2026-11-30): branch `feat/historico-t4-caso-de-uso`, commits `9f41095` e `7396d86`; `npm test` 589 passam; `tsc` limpo. Verificação na rodada final, depois da T7.
  - Data: 
  - Critérios ✔/✘ com a prova de cada um:
  - Devolvido para correção:

### T5: diálogo de confirmação (CMP-02)
- **Faz:** componente só de apresentação: recebe os conflitos e devolve `substituiu` ou `cancelou`; os seis estados de CMP-02.
- **Toca em:** `src/ui/components/ReimportDialog.tsx` (novo)
- **Depende de:** T1 (tipos)
- **Paralelo:** sim, com T2, T3, T4 e T6
- **Pronto quando:**
  - [ ] mostra, por chave, total registrado e novo (entradas, saídas, líquido), arquivo e data da importação
  - [ ] no estado `carregando`, os botões travam (duplo clique não regrava)
  - [ ] não importa store nem adapter
- **Prova:** `npx tsc --noEmit`; tela conferida em T7
- **Verificação:**
  - Entrega (2026-11-30): branch `feat/historico-t5-t6-telas`, commit `0af43a0`; `tsc` limpo. Verificação na rodada final, depois da T7.
  - Data: 
  - Critérios ✔/✘ com a prova de cada um:
  - Devolvido para correção:

### T6: tela do histórico (CMP-03) e navegação
- **Faz:** tela `History` só de apresentação (recebe uma função de carga e devolve eventos); tela `history` em `navigation.ts`, com NAV-04 a NAV-06 e NAV-10.
- **Toca em:** `src/ui/screens/History.tsx` (novo), `src/ui/navigation.ts`, `tests/navigation.test.ts`
- **Depende de:** T1 (tipos)
- **Paralelo:** sim, com T2, T3, T4 e T5
- **Pronto quando:**
  - [ ] estados `vazio`, `carregando`, `preenchido` e `erro` de CMP-03 (AC-18, AC-19 na tela em T7)
  - [ ] teste de sequência: histórico → engrenagem → engrenagem volta ao histórico; "Voltar" do histórico volta à origem
- **Prova:** `npm test`, `npx tsc --noEmit`
- **Verificação:**
  - Entrega (2026-11-30): branch `feat/historico-t5-t6-telas`, commits `da9dc4b` e `1987ff5`; `npm test` 574 passam; 9 testes novos de navegação. Verificação na rodada final, depois da T7.
  - Data: 
  - Critérios ✔/✘ com a prova de cada um:
  - Devolvido para correção:

### T7: integração no app (CMP-04 e fluxo completo)
- **Faz:** escolhe o ledger (SQLite no Tauri, `MemoryLedger` no navegador, com aviso, como `createTextStore`); no `engine.ts`, calcula o hash, planeja o histórico antes de gravar a planilha, espera a decisão do diálogo e grava depois; selo CMP-04 no relatório; botão "Histórico" na tela principal e no relatório; mensagens dos ERR.
- **Toca em:** `src/ui/engine.ts`, `src/ui/store.ts`, `src/ui/App.tsx`, `src/ui/screens/Main.tsx`, `src/ui/screens/Report.tsx`, `src/ui/historyLedger.ts` (novo), `src/ui/historyMessages.ts` (novo: código do ERR → mensagem do contrato)
- **Depende de:** T2, T3, T4, T5, T6
- **Paralelo:** não
- **Pronto quando:**
  - [ ] o `importStatement` continua recebendo o `MemoryLedger` da execução (dedup de lançamentos igual a hoje)
  - [ ] "Cancelar" volta à tela principal sem gerar planilha nem gravar no histórico
  - [ ] ERR-07 no relatório oferece "Tentar de novo", que chama só a gravação do histórico
  - [ ] (prático) AC-05 a AC-20 passando no verificador de fluxo principal e no adversarial (pela API e na tela)
- **Prova:** `npm test`, `npx tsc --noEmit`, `cargo check` em `src-tauri`; `npm run tauri dev` com AC-05, AC-06, AC-08, AC-17 e AC-20 na tela
- **Verificação:**
  - Entrega (2026-12-01): `feat/historico-t7-integracao` em `8c7a6d9` (merges de T2 a T6 sem conflito); `npm test` 676 passam; `tsc`, `vite build` e `cargo check --locked` ok. `tauri dev` não rodado (sem tela). Verificação: verificador de fluxo principal despachado.
  - Verificador de fluxo principal (2026-12-01): AC-05 ✔, AC-17 ✔, AC-18 ✔ (é FA-05), AC-20 ✔ só pela API (sql.js; na tela exige o app instalado: vai ao roteiro do humano). Navegação NAV-04 a NAV-06 e NAV-10 ✔ na tela. Bug D1: a tabela do histórico não mostra quantidade nem a data de "substituído em" (UC-03 passo 3); devolvido para correção junto com o merge de `eae44bb`.
  - Adversarial (2026-12-01, em `5d5cdd2`): AC-06 a AC-19 ✔ na API e na tela; ataques 1, 3, 5, 6, 7, 8 e 9 ✔ (60 casos de campo); 2 e 4 não se aplicam. Bugs: B1 total acima do inteiro seguro grava REAL e trava a leitura (ERR-12 esperado); B2 conta de 31 algarismos ou banco longo não abre o FA-11; B3 banco fora do kebab-case reabre o pedido vazio; B4 `estrategiaLeitura` acima de 60 sem ERR (lacuna do contrato). B1 a B3 devolvidos para correção.
  - Data: 
  - Critérios ✔/✘ com a prova de cada um:
  - Devolvido para correção:

## Ordem e paralelismo
- Onda 1: T1 e T3.
- Onda 2: T2, T4, T5 e T6 (T3 pode seguir aqui).
- Onda 3: T7, depois os verificadores.
- Nenhum arquivo aparece em duas tarefas.

## Próxima tarefa e a seguinte
- T1 (com T3 em paralelo); depois T2, T4, T5 e T6.

## Prioridades
1. T1 e T4: a regra de não duplicar (RN-02 a RN-05) mora ali.
2. T2 e T3: persistência real.
3. T5, T6 e T7: tela.

## Candidatos a registro
(bugs, decisões, referências; vão para a pergunta única do fim)
- Decisão: "Cancelar" na reimportação também cancela a planilha? (FA-03)
- Decisão: arquivo com o mesmo hash segue para a planilha ou para? (FA-04)
- Decisão: os totais somam todos os lançamentos lidos ou só os novos gravados?
- Decisão: guardar o valor antigo na substituição (auditoria) ou só `substituidoEm`?
- Decisão: renumerar o contrato a partir de 01 quando o exemplo "Reserva" sair.
- Referência: atualizar `docs/MANUTENCAO.md` (linha 204 e roadmap L1259) quando o ledger SQLite entrar.

### 🔗 Conexões
- Funcionalidade: [[historico-extratos-contexto]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
