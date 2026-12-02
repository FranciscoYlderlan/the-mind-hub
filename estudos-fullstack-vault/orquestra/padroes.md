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
antigo: re:08:00 a 10:00 \(2 h\)|10:00 a 12:30 \(até 2 h 30\) => blocos de 1 h 30 (A e C) e leve de 2 h 30 no tipo B (geral-contexto)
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
