---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-07
substitui: 
---
# ✅ Rodada diária usa só as buscas validadas

- **Proposta (plano):** [[busca-plano-buscas-validadas]] o conjunto mínimo de buscas por fonte, medido em 3 rodadas.
- **Decisão:** a rodada diária de vagas usa apenas as buscas do conjunto validado, com as strings e os filtros exatos. Quando o humano pede as vagas, o orquestrador não busca: despacha coletores em paralelo, um por fonte, e cada um só roda as buscas validadas da sua fonte, aplica a régua, ranqueia e devolve a lista. Um agente consolidador final junta as listas, remove as duplicatas entre fontes e as já registradas e monta o ranking geral; o orquestrador entrega ao humano. Cada vaga em que o humano se inscreve é registrada em [[candidaturas-contexto]], e a rodada seguinte não a traz de novo.
- **Alteração:** nenhuma.
- **Motivo:** o humano pediu, em 2026-12-07, que a rodada use só os termos que comprovadamente trouxeram os melhores resultados e que agentes em paralelo façam a coleta; depois do estudo, as rodadas só colhem resultado.
- **Consequências:** busca nova ou ajuste de string só entra depois de medida e com aval do humano. Busca que passar dias sem vaga boa vai ao humano antes de sair.

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
