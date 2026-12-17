---
tipo: plano
funcionalidade: busca
status: proposta
criado: 2026-12-16
---
# 🎯 Risco de indexação do Google nas buscas de sites

> [!warning] Proposta da IA
> Hipótese confirmada no teste site a site de 2026-12-16.

Proposta de 2026-12-16, a medir. A busca `site:` com `after:` só acha vaga que o Google já indexou. O `after:` usa a data que o Google dá à página, não a data de publicação. Vaga de 1 ou 2 dias pode não aparecer, e vaga velha reindexada pode parecer nova.
- **Sinal:** o `site:bne.com.br` trouxe 0 vaga em 2026-12-14 e 2026-12-15. No mesmo período, a página home office do BNE tinha 5 vagas de 2026-12-15.
- **Sites só pelo Google (mesmo risco):** Quickin, 99jobs, Breezy, Factorial, Vagas.com, GeekHunter, InHire, Lever, Greenhouse, Teamtailor e Indeed. O Google Vagas (`ibp=htl;jobs`) tem o risco em grau menor.
- **Mais expostos:** Indeed, Vagas.com, Solides, InHire e Greenhouse (muito volume, vaga curta).
- **Sem o risco:** Gupy, GuiaManeiro, ViUmaVaga, BNE, Recrutei, Abler, ProgramaThor, Sólides, Lever da CI&T (API) e LinkedIn, abertos direto.
- **Resultado (2026-12-16):** Recrutei, Abler e ProgramaThor acharam vagas boas que o Google não trouxe; Sólides tem API aberta. Os 4 viraram busca direta ([[busca-decisao-2026-12-16-busca-direta-recrutei-abler-programathor-solides]]). Indeed e Vagas.com param na Cloudflare e entram direto com verificação assistida ([[busca-decisao-2026-12-16-indeed-e-vagas-com-direto-com-verificacao-assistida]]); os outros 9 não têm busca global.
- **Data falsa:** em 4 de 9 vagas do Google abertas, a vaga tinha de 10 a 15 dias. Toda vaga do Google tem a data real checada antes do ranque.
- **2026-12-17:** os 9 sites abertos direto ganham coletor próprio e saem das buscas `site:` ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]).

### 🔗 Conexões
- Origem: [[busca-plano-buscas-validadas]]
- Hub: [[busca-contexto]]
- Decisão: [[busca-decisao-2026-12-16-bne-home-office-direto]] · Busca direta: [[busca-decisao-2026-12-16-busca-direta-recrutei-abler-programathor-solides]]
- Diário: [[diario-2026-12-16]]
