---
tipo: padroes
status: em-uso
criado: 2026-11-30
aliases: [padroes do projeto, padronização]
---
# 📏 Padrões — Conciliador Automático de Extratos Bancários

> [!tldr] Em uma linha
> O bloco abaixo é lido pelo `cofre.py verificar`: termo fora do padrão, estado substituído (`antigo:`) e limite de palavras por nota dão ERRO.

```padroes
# termo fora do padrão => forma certa   ("re:" no início = expressão regular)
# antigo: termo do estado substituído => estado atual (nota dona)   (ERRO só fora do histórico)
antigo: FE-12 => PDF sem texto é FA-10 do UC-04 (geral-decisao-2026-11-30-parser-por-banco)
antigo: FE-04 => extrato sem conta é FA-11 do UC-02: o usuário informa banco e conta (geral-decisao-2026-11-30-historico-sqlite)
limite-palavras: 2000
```

## Como usar
- Cada linha cita a nota dona: a decisão em `orquestra/funcionalidades/geral/` que fixou a regra.
- Despadronização achada: primeiro a regra (decisão + linha aqui), depois as notas.
- Mudou um estado: o antigo entra como linha `antigo:` (varredura de impacto, etapas B2 e B6).

## A definir (cada item vira decisão em `geral/`)
- Grafia do nome `Conciliador Automático de Extratos Bancários` e o documento-fonte dela. [a preencher]
- Documentos-fonte com seções próprias e como são citados. [a preencher]
- Exceções de nome de arquivo, com o motivo. [a preencher]

### 🔗 Conexões
- Índice: [[CLAUDE]]
- Mapa: [[moc-orquestra]]
- Regras: [[manual-da-orquestra]]
