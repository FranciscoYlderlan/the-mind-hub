---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-17
substitui:
---
# ✅ Coletor próprio para os sites abertos direto, com verificação assistida

- **Proposta (plano):** [[busca-plano-buscas-validadas-sites-diretos]] o coletor do Google rodava as buscas `site:` e também abria 9 sites direto. GuiaManeiro, ViUmaVaga, BNE, Indeed e Vagas.com eram vistos duas vezes: direto e pelo Google.
- **Decisão:** os 9 sites abertos direto ganham um coletor próprio, o coletor de sites diretos: GuiaManeiro, ViUmaVaga, BNE (São Luís "desenvolvedor", São Luís "programador" e home office), Recrutei, Abler, ProgramaThor, Sólides (API), Indeed e Vagas.com. Captcha ou verificação na tela (Cloudflare, "Verificação adicional" do BNE e semelhantes): o coletor para, avisa o humano com o site e a busca e espera a validação. Depois, retoma do ponto onde parou. O agente nunca clica na verificação.
- **Alteração:** o agente propôs manter o `site:` de BNE, Indeed, Vagas.com, GuiaManeiro e ViUmaVaga no Google. O humano escolheu tirar os 5 das buscas do Google.
- **Motivo:** o humano pediu em 2026-12-17 um coletor próprio que entra nos sites e avisa no captcha para ele validar. A busca direta trouxe vagas que o Google não achou, e o Google trouxe vagas com data falsa ([[busca-plano-buscas-validadas-indexacao-google]]).
- **Consequências:**
  - A rodada passa a ter 6 coletores em paralelo: posts, LinkedIn Vagas, Gupy, Google, sites diretos e grandes empresas. O consolidador roda depois dos 6.
  - O coletor do Google fica com 2 buscas `site:`, só com sites sem busca própria (Quickin, 99jobs, Breezy, Factorial, GeekHunter, InHire, Lever, Greenhouse e Teamtailor), e o Google Vagas.
  - Exceção à regra de limite das outras fontes ([[busca-decisao-2026-12-08-google-no-claude-in-chrome-com-captcha-assistido]]): nos sites diretos, captcha ou verificação não encerra a fonte; o coletor espera a validação do humano.
  - Regras de sempre: régua, corte de 4 dias pela data real (`datePosted`, "Publicada em", "Há N dias" ou `fromage=4` no Indeed) e link aberto e conferido. Poucas páginas por vez, com pausa. Indeed só na página 1, sem login.
  - Cada site aparece numa linha do painel 2 de desempenho, como antes.
  - Na ordem das fontes, os sites diretos ficam no 4º lugar, junto do Google.
  - Vale a partir da próxima rodada.

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]] · Sites diretos: [[busca-plano-buscas-validadas-sites-diretos]] · Técnicas: [[busca-plano-tecnicas]]
- Decisões de origem: [[busca-decisao-2026-12-09-guiamaneiro-e-viumavaga-como-sites]], [[busca-decisao-2026-12-14-bne-como-site-de-vaga]], [[busca-decisao-2026-12-16-bne-home-office-direto]], [[busca-decisao-2026-12-16-busca-direta-recrutei-abler-programathor-solides]], [[busca-decisao-2026-12-16-indeed-e-vagas-com-direto-com-verificacao-assistida]]
- Diário: [[diario-2026-12-17]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
