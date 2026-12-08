---
tipo: decisao
funcionalidade: geral
status: aprovada
criado: 2026-12-08
substitui: 
---
# ✅ Plano passa pelo humano; decisão aprovada se executa sem perguntar

- **Proposta (plano):** o `CLAUDE.md` já diz "plano é proposta; decisão só com aval do humano", mas o agente tratou orientação como aval e agiu sem esperar resposta.
- **Decisão:** o que é **decisão** (nota `tipo: decisao`, `status: aprovada`, ou pedido explícito do humano) já foi aprovado: o agente executa sem perguntar de novo. O que é **plano** (proposta do agente, jeito novo de aplicar um pedido, mudança que nenhuma decisão cobre) sempre passa pelo humano: o agente propõe e **espera a resposta** antes de agir.
- **Alteração:** o agente deixa de executar proposta própria sem a resposta do humano.
- **Motivo:** o humano pediu em 2026-12-08, depois de o agente dividir o `consolidado.md` da rodada sem esperar a resposta.
- **Consequências:** antes de agir, o agente confere se existe decisão aprovada que cobre a ação (busca pela CLI em `funcionalidades/`). Existe: executa. Não existe: propõe e espera.

### 🔗 Conexões
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
- Caso de origem: [[busca-decisao-2026-12-08-rodada-em-anexos]]
