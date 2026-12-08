---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-08
substitui: 
---
# ✅ Lista da rodada vai como nota .md nos Anexos do cofre

- **Proposta (plano):** [[busca-plano-buscas-validadas]] não dizia onde guardar a entrega; na rodada de 2026-12-08 o consolidado ficou como `.txt` e foi enviado de uma pasta temporária.
- **Decisão:** sempre que for pedido gerar o `consolidado.md` da rodada, ele vai para `Anexos/rodadas/<AAAA-MM-DD>/consolidado.md` do `search-jobs-vault`, **como foi gerado**: sem regerar, sem dividir, sem criar nota nova a partir dele. Os relatórios brutos dos coletores ficam na mesma pasta, em `.txt`.
- **Alteração:** a entrega deixa de ser só arquivo temporário; a nota do cofre é a fonte da lista.
- **Motivo:** o humano pediu em 2026-12-08: o `.md` vai para os Anexos do Obsidian, sem novo arquivo nem regeração; e sempre que for gerado, vai para lá.
- **Consequências:** o orquestrador copia o arquivo no registro único do fim da etapa e liga no [[busca-contexto]] e no diário do dia. O arquivo não segue as regras de nota do `verificar` (frontmatter, links, limite de palavras) `[a confirmar: exceção no verificar]`.

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]]
- Decisão relacionada: [[busca-decisao-2026-12-07-entrega-em-duas-listas]]
- Primeira aplicação: [[Anexos/rodadas/2026-12-08/consolidado|consolidado 2026-12-08]]
