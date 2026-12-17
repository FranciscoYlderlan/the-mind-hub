---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-08
substitui:
---
# ✅ Google no Claude in Chrome, com captcha assistido pelo humano

- **Proposta (plano):** [[busca-plano-buscas-validadas]] o coletor do Google parava a fonte no captcha e só relatava.
- **Decisão:** toda busca no Google usa o **Claude in Chrome** (o Chrome do humano). Outro navegador faz aparecer captcha. Quando o Google mostrar captcha, o coletor **não cancela** a busca do Google: avisa o humano na hora e espera. A busca do Google é assistida: o humano resolve o captcha e libera o acesso.
- **Alteração:** no Google, "parar a fonte e relatar" passa a ser "avisar o humano e esperar a liberação".
- **Motivo:** na rodada de 2026-12-08 o Google deu captcha e a fonte rendeu zero na busca de posts ([[diario-2026-12-08]]). O humano pediu a regra em 2026-12-08.
- **Consequências:** o coletor do Google não usa o navegador embutido nem WebSearch. Captcha no Google não encerra a fonte: o orquestrador avisa o humano, com o site e a busca, e retoma depois da liberação. O agente nunca resolve o captcha. A busca de posts pelo Google saiu do conjunto em 2026-12-09 ([[busca-decisao-2026-12-09-google-so-vaga-direta]]). Nas outras fontes, a regra de limite segue igual, menos nos sites diretos: lá, captcha ou verificação espera a validação do humano ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]).

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]] · Técnicas: [[busca-plano-tecnicas]]
- Decisão relacionada: [[busca-decisao-2026-12-07-rodada-diaria-usa-buscas-validadas]]
- Diário: [[diario-2026-12-08]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
