---
tipo: padroes
status: em-uso
criado: 2026-12-02
aliases: [padroes do projeto, padronização]
---
# 📏 Padrões — Estudos LeetCode

> [!tldr] Em uma linha
> O bloco abaixo é lido pelo `cofre.py verificar`: termo fora do padrão, estado substituído (`antigo:`) e limite de palavras por nota dão ERRO.

```padroes
# termo fora do padrão => forma certa   ("re:" no início = expressão regular)
# antigo: termo do estado substituído => estado atual (nota dona)   (ERRO só fora do histórico)
antigo: re:números de brinquedo|Dado de brinquedo => analogia e exemplo prático antes de número, código com explicação em cima (Padrão de módulo de estudo, no Vault) e custo por linha (geral-decisao-2026-12-07-custo-por-linha)
antigo: re:\*\*C\d+\*\*|\*\*O\d+\.B\*\*|5 por módulo|A checagem pesa 2|na checagem, a completa => mini-aula por prego e uma questão por prego, Ox.1 a Ox.N, sem checagem nem bônus (geral-decisao-2026-12-07-pregos)
antigo: re:um módulo por dia A|Um módulo cabe num dia A|bloco leve do dia B|Uso sugerido dos blocos => horário só informativo; a ordem segue a trilha, e o humano estuda, continua ou para quando quiser (geral-decisao-2026-12-07-horario-flexivel)
antigo: re:um par mini-aula e questão|e logo a \*\*questão\*\* => mini-aula, exercício de fixação e questão por prego (geral-decisao-2026-12-07-pregos; Padrão de módulo de estudo, no Vault)
antigo: re:10:00–12:30|teoria 08:00–10:00|prática/projeto 08:00–10:00 => blocos de 1h30 (A e C) e leve 12:30–15:00 (B), pelos Tipos de Dia do Vault (geral-contexto)
antigo: re:trilha-leetcode-didatica-avancado|checagens C5, C9 e C15 => módulos em trilha-leetcode-fundamentos, -transicao e -intermediario; avaliador a cada 3 módulos (geral-decisao-2026-12-02-padrao-didatico)
antigo: re:resposta falada de 60 a 90 s|começa pela analogia|traz história, analogia|1, 3, 7 dias depois|depois de C3, C6 => PARE com dois Ensinar por módulo, frase literal antes da analogia, resposta falada primeiro em partes e revisão em 1, 3, 7, 15 e 30 dias (geral-decisao-2026-12-29-novo-padrao-de-estudo)
antigo: re:já respondo sozinho|abrir as 2 próximas sessões|rodapé de progresso e a linha Etapas => fechamento com Não sei, Sei ou Posso ensinar, variante no fim da sessão e rodapé curto ou completo (geral-decisao-2026-12-30-pare-metas-e-rodape)
limite-palavras: 2000
```

## Como usar
- Cada linha cita a nota dona: a decisão em `orquestra/funcionalidades/geral/` que fixou a regra.
- Despadronização achada: primeiro a regra (decisão + linha aqui), depois as notas.
- Mudou um estado: o antigo entra como linha `antigo:` (varredura de impacto, etapas B2 e B6).

## A definir (cada item vira decisão em `geral/`)
- Grafia do nome `Estudos LeetCode` e o documento-fonte dela. [a preencher]
- Documentos-fonte com seções próprias e como são citados. [a preencher]
- Exceções de nome de arquivo, com o motivo. [a preencher]

### 🔗 Conexões
- Índice: [[CLAUDE]]
- Mapa: [[moc-orquestra]]
- Regras: [[manual-da-orquestra]]
