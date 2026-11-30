---
aliases: [Mapa da orquestra, Mapa do projeto, Project map]
tags: [estudos/programacao]
tipo: moc
status: em-uso
criado: 2026-11-30
origem: Manual da Orquestra
---
# 🗺️ Mapa da Orquestra — Conciliador Automático de Extratos Bancários

> [!tldr] Em uma linha
> O mapa do cofre do projeto: daqui se chega no contexto, nas funcionalidades, nas regras e nos modelos.

## 🚦 Etapas vitais
- [[manual-da-orquestra#🚦 Etapas vitais]]: toda escrita termina em `python orquestra/modelos/cofre.py verificar .` com zero ERRO.
- [[manual-da-orquestra#🔄 Passagem de turno]]: chat novo começa por `cofre.py status` e pelo "Onde parei" do último diário.

## 🧭 Projeto
- [[CLAUDE]]: índice que os agentes leem primeiro.
- [[geral-plano]]: roteiro — em que etapa o projeto está e as notas geradas em cada etapa.
- [[geral-contexto]]: objetivo, motivação, dial e decisões que valem para o projeto todo.

## 🚧 Funcionalidades
- [[historico-extratos-contexto]]: histórico dos totais de cada extrato em SQLite, sem duplicar.
- [[leitura-deterministica-contexto]]: parsers por banco (iFood, Stone, Itaú) com zero perdas.

## 📦 Arquivadas
- (nenhuma ainda)

## 📚 Regras e referências
- [[manual-da-orquestra]]: estrutura, papéis, fluxo e gatilhos.
- [[manual-do-cerebro]]: tom e esqueleto das notas de referência.
- [[geral-referencia-sistema-entregue]]: como o sistema entregue funciona (fluxo, arquitetura, pipeline, persistência, IA).
- [[geral-referencia-formatos-extrato]]: modelos de extrato, o que o código lê e o que cai na IA.

## 🧩 Modelos
- Notas operacionais: [[modelo-contexto]], [[modelo-plano]], [[modelo-decisao]], [[modelo-bug]], [[modelo-diario]]
- Notas de consulta: [[modelo-referencia]], [[modelo-nota]]
- Subagentes: [[modelo-briefing-subagente]], [[modelo-relatorio-subagente]]
- Repositório de código: [[modelo-claude-do-repositorio]]

## 🔗 Conexões
- Índice para agentes: [[CLAUDE]]
- Regras: [[manual-da-orquestra]]
