---
tipo: contexto
funcionalidade: historico-extratos
status: planejada
etapa: 4
criado: 2026-11-30
aliases: [histórico de extratos, total do mês, statement history]
---
# 🧭 Histórico de extratos — contexto

> [!tldr] Em uma linha
> Guardar em SQLite os totais de cada extrato por banco, conta e mês, sem duplicar quando o usuário importa de novo o mesmo banco e mês.

## Objetivo e motivação
Hoje o app esquece tudo ao fechar: relatório e totais valem só para a execução ([[geral-referencia-sistema-entregue#Persistência hoje]]). O cliente quer saber o total dos extratos já gerados. A mesma conta e mês, importados duas vezes, não podem somar duas vezes.

## Fatos que eu informei
(o agente preserva sem reinterpretar; fato substituído sai daqui e fica no diário)
- Melhoria (1) do cliente, 2026-11-30: guardar em memória o valor total dos extratos gerados, sem duplicar quando o usuário lança de novo o mesmo banco e mês.
- Basta guardar os valores macro de cada extrato (totais), não as transações.
- Decisão aprovada: [[geral-decisao-2026-11-30-historico-sqlite]] (SQLite pelo `tauri-plugin-sql`, atrás da porta `LedgerRepository`; chave banco + conta + competência; hash do arquivo; período; totais; reimportação da mesma chave pergunta antes, com total registrado e novo, e o usuário substitui ou cancela; mesmo hash só avisa).

## O que já foi feito
- 2026-11-30: decisão aprovada; rascunho do contrato (ENT-02, UC-02, UC-03, ERR-07 a ERR-14, CMP-02 a CMP-04, NAV-04 a NAV-10, AC-05 a AC-20) e do plano.

## Tempo disponível
- [a preencher]

## Dial e modelo de IA
- Dial: o do [[geral-contexto]]
- Modelo de IA: 

## Áreas sensíveis
- `src/ui/engine.ts`: o pipeline inteiro passa por ali; a confirmação entra entre a leitura e a gravação.
- `src-tauri/Cargo.toml`: já tem `rusqlite 0.31` (`bundled`), sem uso no código; ele conflita com o SQLite do `tauri-plugin-sql` (ver Interpretação).
- `src/ui/navigation.ts`: bug real do `returnTo` documentado no arquivo; a tela nova precisa do teste de sequência.
- Deduplicação atual contra a aba: [[geral-referencia-sistema-entregue#Deduplicação hoje]].

## Mapa
- Plano: [[historico-extratos-plano]]
- Decisões: [[geral-decisao-2026-11-30-historico-sqlite]]
- Bugs: (nenhum ainda)
- Referências: [[geral-referencia-sistema-entregue]], `Anexos/contrato/`

## Interpretação do agente
(separada dos fatos; marcar [a confirmar] quando for suposição)
- Lido no código: `AccountRef.id` = `<banco>-<algarismos da conta>` (`domain/accountRef.ts`); sem número, o id é só o banco; sem instituição, `conta`. Daí saem `banco` e `conta` do registro, e o ERR-08.
- Lido no código: `sha256Hex` (`domain/sha256.ts`) recebe texto; o hash do arquivo precisa de uma versão para bytes (ex.: `crypto.subtle.digest`, presente no WebView e no Node 22).
- Lido no código: o projeto não usa `@tauri-apps/api`; chama o backend por `window.__TAURI__` (`adapters/tauri/invoke.ts`, `withGlobalTauri: true`). O adapter pode chamar os comandos do plugin direto (`plugin:sql|load`, `plugin:sql|execute`, `plugin:sql|select`) [a confirmar nomes na versão 2.x do plugin].
- Risco: `tauri-plugin-sql` (sqlx) e `rusqlite 0.31` ligam a mesma biblioteca nativa `sqlite3` com versões diferentes de `libsqlite3-sys`; o `cargo` recusa as duas juntas [a confirmar com `cargo check`]. Proposta: tirar `rusqlite` (sem uso).
- Risco: o plugin usa um pool de conexões; `BEGIN` e `COMMIT` em chamadas separadas podem cair em conexões diferentes [a confirmar]. Proposta: gravar todos os registros de um arquivo numa só instrução (`INSERT … ON CONFLICT … DO UPDATE`).
- Proposta: a migração roda no TypeScript (tabela `schema_version`), não nas `migrations` do plugin. Assim o mesmo SQL roda no teste sem o Tauri.
- Proposta: os totais somam todos os lançamentos lidos do extrato na competência, não só os novos [a confirmar].

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
