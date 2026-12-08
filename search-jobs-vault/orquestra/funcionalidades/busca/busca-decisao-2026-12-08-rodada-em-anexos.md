---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-08
substitui: 
---
# ✅ Lista da rodada vai como nota .md nos Anexos do cofre

- **Proposta (plano):** [[busca-plano-buscas-validadas]] não dizia onde guardar a entrega; na rodada de 2026-12-08 o consolidado ficou como `.txt` e foi enviado de uma pasta temporária.
- **Decisão:** sempre que for pedido gerar o `consolidado.md` da rodada, ele vai para `Anexos/rodadas/<AAAA-MM-DD>/` do `search-jobs-vault` com o conteúdo como foi gerado: sem regerar nem reescrever. Pode dividir quando a divisão faz sentido, pelas seções do próprio arquivo: `consolidado.md` (resumo, fora da régua, avisos), `consolidado-pleno.md` e `consolidado-junior.md`, com links entre eles. Os relatórios brutos dos coletores ficam na mesma pasta, em `.txt`.
- **Alteração:** a entrega deixa de ser só arquivo temporário; a nota do cofre é a fonte da lista.
- **Motivo:** o humano pediu em 2026-12-08: o `.md` vai para os Anexos do Obsidian, sem novo arquivo nem regeração, sempre que for gerado; dividir pode, desde que a divisão faça sentido.
- **Consequências:** o orquestrador grava o arquivo (ou as partes) no registro único do fim da etapa, com frontmatter e links para o `verificar`, e liga no [[busca-contexto]] e no diário do dia.

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]]
- Decisão relacionada: [[busca-decisao-2026-12-07-entrega-em-duas-listas]]
- Primeira aplicação: [[Anexos/rodadas/2026-12-08/consolidado|consolidado 2026-12-08]]
