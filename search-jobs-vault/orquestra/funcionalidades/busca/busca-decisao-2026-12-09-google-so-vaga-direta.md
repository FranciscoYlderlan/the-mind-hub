---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-09
substitui:
---
# ✅ Google busca só vaga direta; post do LinkedIn só no LinkedIn

- **Proposta (plano):** [[busca-plano-buscas-validadas]] o conjunto tinha a busca `site:linkedin.com/posts` no Google, com `tbs=qdr:w`. Ela rendeu zero em 2026-12-08 (captcha) e em 2026-12-09 (posts fora da janela).
- **Decisão:** a busca de posts pelo Google sai do conjunto. No Google, só busca de vaga direta: sites de carreira, ATS e Google Vagas. Post do LinkedIn se busca só no LinkedIn.
- **Alteração:** nenhuma; o agente propôs e o humano aprovou.
- **Motivo:** o Google indexa post do LinkedIn com 5 a 7 dias de atraso e nunca cobre a janela de 4 dias ([[diario-2026-12-09]]). O humano aprovou em 2026-12-09.
- **Consequências:** o coletor do Google não roda `site:linkedin.com/posts`. O coletor de posts segue no LinkedIn logado. A técnica de data pelo ID da activity segue válida para posts achados no LinkedIn.

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]] · Técnicas: [[busca-plano-tecnicas]]
- Decisão relacionada: [[busca-decisao-2026-12-08-google-no-claude-in-chrome-com-captcha-assistido]]
- Diário: [[diario-2026-12-09]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
