---
tipo: padroes
status: em-uso
criado: 2026-12-28
aliases: [padroes do projeto, padronização]
---
# 📏 Padrões — Concurseiro

> [!tldr] Em uma linha
> O bloco abaixo é lido pelo `cofre.py verificar`: termo fora do padrão, estado substituído (`antigo:`) e limite de palavras por nota dão ERRO.

```padroes
# termo fora do padrão => forma certa   ("re:" no início = expressão regular)
# antigo: termo do estado substituído => estado atual (nota dona)   (ERRO só fora do histórico)
limite-palavras: 2000
antigo: R$ 7.584 => cerca de R$ 11.683 após a experiência (mapa-de-concursos)
antigo: 15h às 16h | 16h às 17h => 15h às 15h55 e 16h05 às 17h (geral-decisao-2026-12-28-metodologia-de-estudo)
antigo: questões só no fim do módulo => após a revisão semanal e no fim do módulo (geral-decisao-2026-12-29-questoes-toda-semana)
antigo: re:[Ee]nvelopes? (Semana|Mês)|cada aula gera uma ficha|aula tem três blocos|pelas fichas => cada aula tem quatro blocos e volta em 1, 3, 7, 15 e 30 dias (geral-decisao-2026-12-29-novo-padrao-de-estudo)
```

## Como usar
- Cada linha cita a nota dona: a decisão em `orquestra/funcionalidades/geral/` que fixou a regra.
- Despadronização achada: primeiro a regra (decisão + linha aqui), depois as notas.
- Mudou um estado: o antigo entra como linha `antigo:` (varredura de impacto, etapas B2 e B6).

## A definir (cada item vira decisão em `geral/`)
- Grafia do nome `Concurseiro` e o documento-fonte dela. [a preencher]
- Documentos-fonte com seções próprias e como são citados. [a preencher]
- Exceções de nome de arquivo, com o motivo. [a preencher]

### 🔗 Conexões
- Índice: [[CLAUDE]]
- Mapa: [[moc-orquestra]]
- Regras: [[manual-da-orquestra]]
