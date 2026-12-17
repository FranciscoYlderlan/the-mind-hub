---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-09
substitui:
---
# ✅ Indeed entra nas buscas de plataformas do Google

- **Proposta (plano):** [[busca-plano-buscas-validadas]] o Indeed não estava em nenhuma busca. Na rodada de 2026-12-09 ele só apareceu em posts com link para página de busca, sem vaga individual.
- **Decisão:** o Indeed entra no bloco de plataformas do Google, junto de Quickin, InHire e Vagas.com. Recrutei e Sólides saíram do Google em 2026-12-16 ([[busca-decisao-2026-12-16-busca-direta-recrutei-abler-programathor-solides]]). Indeed e Vagas.com saíram do Google em 2026-12-17: o coletor de sites diretos abre os dois ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]).
- **Alteração:** o agente propôs medir o Indeed antes. O humano preferiu incluir direto no bloco, sem medição nem contagem à parte.
- **Motivo:** o humano pediu em 2026-12-09.
- **Consequências:** todo coletor aceita só página de vaga individual do Indeed (`/viewjob` ou `/rc/clk`), aberta e conferida. Link de busca do Indeed com `vjk` ou `jk` aponta para uma vaga: o coletor converte para `https://br.indeed.com/viewjob?jk=<ID>`, abre e confere. Vale para link vindo de post ou do Google. Busca sem ID de vaga é descartada. Regra geral para sites de lista com painel: [[busca-decisao-2026-12-09-link-de-inscricao-do-post]].

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]]
- Decisão relacionada: [[busca-decisao-2026-12-09-link-de-inscricao-do-post]]
- Diário: [[diario-2026-12-09]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
