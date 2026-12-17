---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-16
substitui:
---
# ✅ Recrutei, Abler, ProgramaThor e Sólides entram como busca direta

- **Proposta (plano):** o teste site a site de 2026-12-16 comparou a busca direta com o Google `site:` nos 15 sites que só chegavam pelo Google ([[busca-plano-buscas-validadas-indexacao-google]]).
- **Decisão:** o coletor de sites diretos ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]) abre 4 sites, fora das buscas `site:`:
  - Recrutei: `https://empregos.recrutei.com.br/busca?keyword=desenvolvedor&city=&state=` e `keyword=developer`.
  - Abler: `https://candidatos.abler.com.br/vagas?q=desenvolvedor`.
  - ProgramaThor: `https://programathor.com.br/jobs`.
  - Sólides: `https://vagas.solides.com.br/api/vacancies?page=1&take=20&title=desenvolvedor&locations=&jobsType=remoto` e `title=developer`.
- **Regra junto:** toda vaga que vem do Google tem a data real checada (`datePosted` do JSON-LD ou "Publicada em") antes de entrar no ranque. No InHire, a data é `publishedAt`, não `lastPublishedAt`.
- **Alteração:** nenhuma; o humano aprovou a proposta no cartão de decisão.
- **Motivo:** Recrutei, Abler e ProgramaThor trouxeram vagas boas da janela que o Google não achou. A Sólides custa 2 chamadas, e o Google não achou nada nela.
- **Consequências:** os sites sem busca própria seguem pelo Google ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]). Cada site direto aparece numa linha do painel 2 de desempenho. Técnica de cada site: [[busca-plano-tecnicas]].

## Fatos medidos em 2026-12-16 (janela 2026-12-12 a 2026-12-16)
- Recrutei: 1 vaga boa (Thera Consulting, Fullstack Pleno, remoto, 2026-12-16). Google: 0.
- Abler: 1 vaga boa (Incorporacao X6, Full Stack Pleno, remoto, 2026-12-16). Google: 0.
- ProgramaThor: 1 vaga boa com ressalva (Timofi, Full Stack Pleno, 2026-12-13; clientes no exterior). Google trouxe só a vaga sênior da Timofi.
- Sólides: 0 vaga remota na janela, pela API. Google: "nenhum documento".
- Indeed e Vagas.com: a busca direta parou na verificação da Cloudflare.
- Greenhouse, Lever, InHire, Teamtailor, Quickin, Breezy e Factorial: sem busca global, só página ou API por empresa.
- GeekHunter tem busca direta, sem vaga boa; 99jobs tem busca fraca, sem data.
- Google: em 4 de 9 vagas abertas, a vaga tinha de 10 a 15 dias (BNE 3, InHire 1).

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]] · Sites diretos: [[busca-plano-buscas-validadas-sites-diretos]] · Técnicas: [[busca-plano-tecnicas]]
- Origem: [[busca-plano-buscas-validadas-indexacao-google]]
- Diário: [[diario-2026-12-16]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
