---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-09
substitui:
---
# ✅ 4 agregadoras novas e painel de desempenho de todas as fontes

- **Proposta (plano):** [[busca-decisao-2026-12-09-foco-junior-e-agregadoras-ativas]] pedia as 10 melhores agregadoras novas. A rodada de 2026-12-09 achou só 7 com ID e as ranqueou ([[Anexos/rodadas/2026-12-09/consolidado|consolidado 2026-12-09]]).
- **Decisão:** entram, por enquanto, 4 agregadoras novas: Café Bugado `110344426`, Lara Assessoria `27207647`, Todas as Vagas `146671035` e vaguinhas `145395597`. As 7 de antes ficam. Total: 11. A partir da próxima rodada, o resumo final traz dois painéis de desempenho. Painel 1: todas as agregadoras. Painel 2: as demais fontes e buscas.
- **Alteração:** "as 10 melhores" passa a ser "as 4 escolhidas pelo humano". Renda Remota, Recrutei Empregos e eaiRH ficam de fora.
- **Motivo:** o humano escolheu em 2026-12-09 e quer saber quais páginas e fontes rendem mais.
- **Consequências:**
  - A busca das 7 segue igual. As 4 novas rodam numa busca `fromOrganization` separada, porque cada busca mostra só ~50 posts.
  - Painel 1, uma linha por agregadora: `| # | Página | ID | Vagas recentes | Relevantes | Nota |`. Vagas recentes: vagas de dev publicadas nos últimos 4 dias. Relevantes: as que passam na régua. Nota = vagas recentes + 3 × relevantes. Ordem pela nota.
  - Painel 2, uma linha por fonte ou busca (posts por busca, LinkedIn Vagas, Gupy, Google, sites diretos, grandes empresas): `| # | Fonte / busca | Vagas recentes | Relevantes | Nota |`, com a mesma conta.
  - O coletor de posts mede as 11 agregadoras em toda rodada. Cada coletor mede as próprias buscas. O consolidador monta os dois painéis no fim do `consolidado.md`.
  - A rodada de 2026-12-09 fica como está.

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]]
- Decisão relacionada: [[busca-decisao-2026-12-09-foco-junior-e-agregadoras-ativas]]
- Diário: [[diario-2026-12-09]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
