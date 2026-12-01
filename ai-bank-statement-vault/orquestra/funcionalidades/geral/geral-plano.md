---
tipo: plano
funcionalidade: geral
status: aprovado
criado: 2026-11-30
---
# 🧭 Roteiro — Conciliador Automático de Extratos Bancários

> [!tldr] Onde o projeto está
> Etapa atual: **2. Registrar o sistema entregue** (planejada)

> [!warning] Proposta da IA até eu aprovar
> As etapas nascem como proposta. Aprovadas, viram a nota `geral-decisao-AAAA-MM-DD-roteiro` e este plano passa a `status: aprovado`. Mudar a lista de etapas é uma nova decisão.

Uma seção por etapa, na ordem em que o projeto acontece. Status: `planejada → em-construcao → em-verificacao → concluida → arquivada`. Etapa concluída tem data e links para as notas geradas nela. A linha "Etapa atual" acima é sincronizada por `cofre.py status --atualizar`.

No projeto prático, cada etapa segue, para cada funcionalidade dela, o ciclo contrato da funcionalidade em `Anexos/contrato/` → implementação → verificador de fluxo principal → adversarial, e termina com os fluxos de teste dela registrados em `geral-plano-teste-humano` ([[modelo-roteiro-teste-humano]]). A última etapa é a aceitação final: verificadores e avaliador primeiro, depois o roteiro final ao humano, montado desse registro e passando por todas as funcionalidades; o aceite dele fecha o projeto, e então o orquestrador copia `Anexos/contrato/` para `docs/contrato/` do repositório, num commit só, com escopo `contrato`.

## 1. Definir o roteiro do projeto
- **Status:** concluida
- **Objetivo:** listar as etapas gerais do projeto, da primeira à entrega.
- **Pronto quando:** etapas aprovadas numa nota de decisão.
- **Funcionalidades:** (nenhuma)
- **Notas geradas:** [[geral-decisao-2026-11-30-roteiro]]
- **Concluída em:** 2026-11-30

## 2. Registrar o sistema entregue
- **Status:** planejada
- **Objetivo:** transcrever para o cofre o conhecimento principal do sistema: arquitetura, pipeline de conciliação, formatos, uso da IA, testes e limitações; preencher `Anexos/contrato/00-requisitos.md` a partir da documentação do repositório.
- **Pronto quando:** contrato com os requisitos do sistema entregue, referências ligadas no [[moc-orquestra]] e decisões de estrutura e stack com aval.
- **Funcionalidades:** (nenhuma)
- **Notas geradas:** [[geral-referencia-sistema-entregue]], [[geral-referencia-formatos-extrato]]
- **Concluída em:** 

## 3. Levantar e priorizar as melhorias
- **Status:** planejada
- **Objetivo:** listar as melhorias pedidas (incluindo os problemas em aberto do `docs/HANDOFF.md` §6), priorizar com o humano e criar uma funcionalidade por melhoria.
- **Pronto quando:** lista de melhorias aprovada numa nota de decisão, cada uma com o seu `<func>-contexto`.
- **Funcionalidades:** (nenhuma)
- **Notas geradas:** (nenhuma ainda)
- **Concluída em:** 

## 4. Construir as melhorias
- **Status:** planejada
- **Objetivo:** para cada melhoria: contrato em `Anexos/contrato/` → implementação → verificador de fluxo principal → adversarial, sem quebrar os testes existentes.
- **Pronto quando:** toda melhoria aprovada passando nos dois agentes e na suíte inteira, com os fluxos registrados em `geral-plano-teste-humano`.
- **Funcionalidades:** [[historico-extratos-contexto]], [[leitura-deterministica-contexto]]
- **Notas geradas:** (nenhuma ainda)
- **Concluída em:** 

## 5. Roteiro do humano e aceitação final

Roteiro: [[geral-plano-teste-humano]] (PR #1, `release/melhorias-2026-12`).
- **Status:** planejada
- **Posição:** (prático) sempre a última; etapa nova entra antes dela, e a numeração segue 1..N. O `cofre.py criar` já a põe no roteiro do cofre novo.
- **Objetivo:** com todas as funcionalidades passando nos dois agentes, fazer a aceitação final: verificadores e avaliador independente primeiro; depois, o roteiro final ao humano, curto e didático, passando por todas as funcionalidades. O aceite do humano fecha a etapa.
- **Pronto quando:** toda funcionalidade coberta no roteiro, roteiro testado pelo humano, achados decididos como opções, aceite do humano registrado e, depois dele, `Anexos/contrato/` copiado para `docs/contrato/` do repositório, num commit só, com escopo `contrato`.
- **Funcionalidades:** (nenhuma)
- **Notas geradas:** `geral-plano-teste-humano`
- **Concluída em:** 

## Proposta de arquitetura e stack
Só no projeto prático de software (S25 do Padrão de projeto de software (no Vault)); em outro projeto prático, apagar esta seção. Proposta da IA a partir da Referência de arquitetura e stack (no Vault), em linguagem leiga, no passo 4 de Criar um novo cofre (no Vault). Com o aval, cada escolha vira decisão em `funcionalidades/geral/` (`geral-decisao-AAAA-MM-DD-estrutura`, `geral-decisao-AAAA-MM-DD-stack`), com o link para esta seção no campo Proposta.
- **Frontend:** manter o entregue: React 18 + TypeScript + Vite + Tailwind, com estado em zustand, dentro da janela nativa do Tauri.
- **Backend:** manter o entregue: núcleo em TypeScript com Clean Architecture (`domain`, `application`, `adapters`) e casca nativa em Rust (`src-tauri`: Excel via COM, cofre de segredos, chamadas de IA).
- **Tecnologias e versões:** Tauri 2.1, React 18.3, TypeScript 5.6, Vite 5.4, Tailwind 3.4, Vitest 2.1, pdfjs-dist 4.7 (do `package.json`). Mudança de stack só se uma melhoria pedir.
- **Ajustes do humano:** (nenhum ainda)

### 🔗 Conexões
- Projeto: [[geral-contexto]]
- Mapa: [[moc-orquestra]]
- Regras: [[manual-da-orquestra]]
