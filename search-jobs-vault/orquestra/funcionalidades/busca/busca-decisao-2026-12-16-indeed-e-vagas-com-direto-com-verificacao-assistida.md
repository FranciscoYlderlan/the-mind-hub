---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-16
substitui:
---
# ✅ Indeed e Vagas.com direto, com verificação assistida pelo humano

- **Proposta (plano):** o teste de 2026-12-16 mostrou que a busca direta do Indeed e do Vagas.com para na verificação da Cloudflare ([[busca-decisao-2026-12-16-busca-direta-recrutei-abler-programathor-solides]]).
- **Decisão:** o coletor de sites diretos ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]) abre as duas buscas abaixo. Se a verificação da Cloudflare aparecer, o coletor para, avisa o humano e espera o clique dele. O agente nunca clica na verificação.
  - Indeed: `https://br.indeed.com/jobs?q=desenvolvedor&l=remoto&fromage=4&sort=date`, só a página 1.
  - Vagas.com: `https://www.vagas.com.br/vagas-de-desenvolvedor?m%5B%5D=100%25+Home+Office&ordenar_por=mais_recentes`.
- **Alteração:** nenhuma; o humano pediu a regra na thread de teste.
- **Motivo:** o humano disse que pode clicar na verificação durante o processo. Depois da liberação, as duas páginas carregaram.
- **Consequências:** o `site:br.indeed.com` e o `site:vagas.com.br` saíram das buscas do Google em 2026-12-17 ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]). O Indeed pede login a partir da página 2: o coletor lê só a página 1 e não faz login. A lista do Indeed não mostra data: o filtro `fromage=4` faz o corte. Mesmo modelo do Google: [[busca-decisao-2026-12-08-google-no-claude-in-chrome-com-captcha-assistido]].

## Fatos medidos em 2026-12-16
- Indeed: a verificação apareceu e liberou em seguida. A página 1 trouxe 15 vagas home office; a página 2 levou à tela de login.
- Indeed, página 1: 3 vagas perto da régua (Python Pleno IA mazzatech; Full Stack Pleno IA Getronics, via Jobbol; Analista de Sistemas Júnior Full Stack, IVO, via Jobbol).
- Vagas.com: carregou sem verificação desta vez. "Desenvolvedor" 100% home office trouxe 1 vaga (Randstad, Full Stack, de 6 dias).

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas-sites-diretos]] · Técnicas: [[busca-plano-tecnicas]]
- Origem: [[busca-decisao-2026-12-16-busca-direta-recrutei-abler-programathor-solides]]
- Diário: [[diario-2026-12-16]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
