---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-08
substitui: 
---
# ✅ Lista da rodada vai como nota .md nos Anexos do cofre

- **Proposta (plano):** [[busca-plano-buscas-validadas]] não dizia onde guardar a entrega; na rodada de 2026-12-08 o consolidado ficou como `.txt` e foi enviado de uma pasta temporária.
- **Decisão:** toda rodada grava as listas ranqueadas como nota `.md` em `Anexos/rodadas/<AAAA-MM-DD>/` do `search-jobs-vault`, com o nome `busca-rodada-<AAAA-MM-DD>.md`. Passou do `limite-palavras`, divide em `busca-rodada-<AAAA-MM-DD>-junior.md`, com links nos dois sentidos. Os relatórios brutos dos coletores ficam na mesma pasta, em `.txt`.
- **Alteração:** a entrega deixa de ser só arquivo temporário; a nota do cofre é a fonte da lista.
- **Motivo:** o humano pediu em 2026-12-08: o `.md` tem que ir para os Anexos do Obsidian.
- **Consequências:** o orquestrador grava as notas da rodada no registro único do fim da etapa, liga no [[busca-contexto]] e no diário do dia, e roda o `verificar`.

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]]
- Decisão relacionada: [[busca-decisao-2026-12-07-entrega-em-duas-listas]]
- Primeira aplicação: [[busca-rodada-2026-12-08]]
