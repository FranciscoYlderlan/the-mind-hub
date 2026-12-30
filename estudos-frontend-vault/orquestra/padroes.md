---
tipo: padroes
status: em-uso
criado: 2026-12-02
aliases: [padroes do projeto, padronização]
---
# 📏 Padrões — Estudos Frontend

> [!tldr] Em uma linha
> O bloco abaixo é lido pelo `cofre.py verificar`: termo fora do padrão, estado substituído (`antigo:`) e limite de palavras por nota dão ERRO.

```padroes
# termo fora do padrão => forma certa   ("re:" no início = expressão regular)
# antigo: termo do estado substituído => estado atual (nota dona)   (ERRO só fora do histórico)
antigo: re:num bloco de pico de 1 h 30|um bloco de pico de 1 h 30|num bloco de 1 h 30|Um módulo por sessão|[4-6]º Pomodoro => duas sessões por módulo, de até 4 blocos, com PARE e Ensinar no fim da aula (geral-decisao-2026-12-30-novo-padrao-de-estudo)
antigo: re:resposta falada de 60 a 90 s|1 pergunta-relâmpago\. No M0|"Aprendo" com analogia|já respondo sozinho => resposta falada primeiro em partes, pergunta-relâmpago no fechamento, frase literal antes da analogia e fechamento com Não sei, Sei ou Posso ensinar (geral-decisao-2026-12-30-novo-padrao-de-estudo)
antigo: re:12:30 a 15:00|12:30–15:00 => estudo leve de 12:30 a 14:35, até 6 blocos (geral-contexto)
limite-palavras: 2000
```

## Como usar
- Cada linha cita a nota dona: a decisão em `orquestra/funcionalidades/geral/` que fixou a regra.
- Despadronização achada: primeiro a regra (decisão + linha aqui), depois as notas.
- Mudou um estado: o antigo entra como linha `antigo:` (varredura de impacto, etapas B2 e B6).

## A definir (cada item vira decisão em `geral/`)
- Grafia do nome `Estudos Frontend` e o documento-fonte dela. [a preencher]
- Documentos-fonte com seções próprias e como são citados. [a preencher]
- Exceções de nome de arquivo, com o motivo. [a preencher]

### 🔗 Conexões
- Índice: [[CLAUDE]]
- Mapa: [[moc-orquestra]]
- Regras: [[manual-da-orquestra]]
