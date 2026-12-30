---
tipo: padroes
status: em-uso
criado: 2026-12-02
aliases: [padroes do projeto, padronização]
---
# 📏 Padrões — Estudos Full Stack

> [!tldr] Em uma linha
> O bloco abaixo é lido pelo `cofre.py verificar`: termo fora do padrão, estado substituído (`antigo:`) e limite de palavras por nota dão ERRO.

```padroes
# termo fora do padrão => forma certa   ("re:" no início = expressão regular)
# antigo: termo do estado substituído => estado atual (nota dona)   (ERRO só fora do histórico)
antigo: re:08:00 a 10:00 \(2 h\)|10:00 a 12:30 \(até 2 h 30\) => blocos de 1 h 30 (A e C) e leve de 12:30 a 14:35 no tipo B (geral-contexto)
antigo: re:M1 a M10|Q1\.[1-5]|resposta de entrevista\*\*: eu explico => módulos M0 a M9 com O/C pelo Padrão de módulo de estudo (geral-decisao-2026-12-02-formato-dos-modulos)
antigo: re:12:30–15:00 => leve do tipo B das 12:30 às 14:35 (geral-contexto)
antigo: re:[Uu]m módulo por sessão => um módulo por vez, em quantas sessões precisar (geral-decisao-2026-12-30-novo-padrao-de-estudo)
antigo: re:revisão do módulo anterior => abertura só com o plano da aula (geral-decisao-2026-12-30-novo-padrao-de-estudo)
antigo: re:explicar cada tópico em voz alta => cada pergunta que mais cai em Sei ou Posso ensinar (geral-decisao-2026-12-30-novo-padrao-de-estudo)
limite-palavras: 2000
```

## Como usar
- Cada linha cita a nota dona: a decisão em `orquestra/funcionalidades/geral/` que fixou a regra.
- Despadronização achada: primeiro a regra (decisão + linha aqui), depois as notas.
- Mudou um estado: o antigo entra como linha `antigo:` (varredura de impacto, etapas B2 e B6).

## A definir (cada item vira decisão em `geral/`)
- Grafia do nome `Estudos Full Stack` e o documento-fonte dela. [a preencher]
- Documentos-fonte com seções próprias e como são citados. [a preencher]
- Exceções de nome de arquivo, com o motivo. [a preencher]

### 🔗 Conexões
- Índice: [[CLAUDE]]
- Mapa: [[moc-orquestra]]
- Regras: [[manual-da-orquestra]]
