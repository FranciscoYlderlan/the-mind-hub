---
tipo: plano
funcionalidade: busca
status: proposta
criado: 2026-12-16
---
# 🎯 Risco de indexação do Google nas buscas de sites

> [!warning] Proposta da IA
> Hipótese medida só no BNE. O teste site a site ainda falta.

Proposta de 2026-12-16, a medir. A busca `site:` com `after:` só acha vaga que o Google já indexou. O `after:` usa a data que o Google dá à página, não a data de publicação. Vaga de 1 ou 2 dias pode não aparecer, e vaga velha reindexada pode parecer nova.
- **Sinal:** o `site:bne.com.br` trouxe 0 vaga em 2026-12-14 e 2026-12-15. No mesmo período, a página home office do BNE tinha 5 vagas de 2026-12-15.
- **Sites só pelo Google (mesmo risco):** Abler, Quickin, 99jobs, Breezy, Factorial, Vagas.com, GeekHunter, ProgramaThor, InHire, Solides, Recrutei, Lever, Greenhouse, Teamtailor e Indeed. O Google Vagas (`ibp=htl;jobs`) tem o risco em grau menor.
- **Mais expostos:** Indeed, Vagas.com, Solides, InHire e Greenhouse (muito volume, vaga curta).
- **Sem o risco:** Gupy, GuiaManeiro, ViUmaVaga, BNE, Lever da CI&T (API) e LinkedIn, abertos direto.
- **Próximo passo:** testar site a site a página de busca ou a API aberta com data. Comparar as vagas dos últimos 4 dias com o que o Google devolve. Site com ganho vira busca direta, com aval do humano.

### 🔗 Conexões
- Origem: [[busca-plano-buscas-validadas]]
- Hub: [[busca-contexto]]
- Decisão: [[busca-decisao-2026-12-16-bne-home-office-direto]]
- Diário: [[diario-2026-12-16]]
