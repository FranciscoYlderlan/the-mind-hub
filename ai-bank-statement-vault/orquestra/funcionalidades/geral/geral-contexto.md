---
tipo: contexto
funcionalidade: geral
status: em-construcao
etapa-atual: 1
criado: 2026-11-30
aliases: []
---
# 🧭 Conciliador Automático de Extratos Bancários — contexto geral

> [!tldr] Em uma linha
> registrar o conhecimento do conciliador já entregue ao cliente e guiar as melhorias do sistema

## Objetivo e motivação
O sistema já foi entregue ao cliente. Ele concilia extratos bancários com a planilha de fluxo de caixa e usa IA para identificar, relacionar e validar transações. Agora o projeto recebe melhorias. Este cofre guarda o conhecimento principal do sistema para guiar essas melhorias.

## Fatos que eu informei
(o agente preserva sem reinterpretar; fato substituído sai daqui e fica no diário)
- Perfil: prático (Manual da Orquestra - Perfil projeto prático (no Vault)).
- Publicação: só local: app desktop Windows, instalador gerado na máquina do usuário, sem deploy em servidor (sem o bloco "só com deploy") [a confirmar].
- Repositório de código: https://github.com/FranciscoYlderlan/ai-bank-statement-reconciliation.
- Melhorias pedidas pelo cliente (2026-11-30): (1) guardar em memória o valor total dos extratos gerados, sem duplicar quando o usuário lança de novo o mesmo banco e mês; (2) leitura determinística dos PDFs de extrato, com IA só quando o código não reconhece; novos modelos de exemplo: iFood, Stone, Itaú e PagBank.
- Para o histórico, basta guardar os valores macro de cada extrato (totais), não as transações. Onde fica e o que o agente pode sem perguntar vira decisão em `funcionalidades/geral/`.

## O que já foi feito
- 2026-11-30: cofre criado com `cofre.py criar` ([[diario-2026-11-30]]).
- 2026-11-30: sistema entregue registrado em [[geral-referencia-sistema-entregue]] e [[geral-referencia-formatos-extrato]].

## Tempo disponível
- [a confirmar]

## Dial e modelo de IA
- Dial: medio [a confirmar] (código já estruturado em Clean Architecture, com 495 testes determinísticos)
- Modelo de IA: Claude Opus 5.5 (orquestrador)

## Áreas sensíveis
(onde ler bugs e referências antes de mexer)
- Escrita na planilha do cliente (fórmulas, células mescladas, dropdowns, dashboard): `docs/MANUTENCAO.md` §3.2 e §3.6 do repositório.
- Leitura dos formatos e decisão entre parser e IA: `docs/MANUTENCAO.md` §3.4, §3.7 e §3.8.
- Problemas em aberto da Fase 2: `docs/HANDOFF.md` §6 do repositório.

## Mapa
- Roteiro: [[geral-plano]]
- Decisões: (nenhuma ainda; nomes `geral-decisao-AAAA-MM-DD-titulo`)
- Bugs: (nenhum ainda)
- Referências: [[geral-referencia-sistema-entregue]], [[geral-referencia-formatos-extrato]], [[manual-da-orquestra]], [[manual-do-cerebro]]

## Interpretação do agente
(separada dos fatos; marcar [a confirmar] quando for suposição)
- Lido do README do repositório: versão v1.0.6 (Fase 2.6); stack Tauri v2 + React + TypeScript + Rust; formatos CSV, .xlsx, OFX e PDF do PagBank lidos por código; o resto vai para a IA (detalhe em [[geral-referencia-formatos-extrato]]).
- Para o histórico de totais, a opção mais barata é um arquivo JSON no app data, gravado pelo `store_write` que já existe, atrás da porta `LedgerRepository`, com chave banco + conta + competência e hash do arquivo [a confirmar].
- A documentação do repositório (`docs/MANUTENCAO.md`, `docs/HANDOFF.md`) é o documento-fonte para `Anexos/contrato/00-requisitos.md` [a confirmar].

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Regras: [[manual-da-orquestra]]
