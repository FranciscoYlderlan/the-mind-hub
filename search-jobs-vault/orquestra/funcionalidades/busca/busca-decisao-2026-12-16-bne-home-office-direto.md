---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-16
substitui:
---
# ✅ BNE home office do Brasil todo entra como busca direta

- **Proposta (plano):** a investigação de 2026-12-16 mostrou que o BNE não trouxe vaga nas rodadas de 2026-12-14 e 2026-12-15. A busca home office tem vaga nova todo dia, mas só chegava pelo Google.
- **Decisão:** o coletor de sites diretos abre uma 3ª busca do BNE: `https://www.bne.com.br/vagas-de-emprego-para-desenvolvedor/?HomeOffice=True`. As duas buscas de São Luís continuam. O `site:bne.com.br` saiu do Google em 2026-12-17 ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]).
- **Alteração:** nenhuma; o humano aprovou a proposta no cartão de decisão.
- **Motivo:** o humano disse que a busca ampla home office de outros estados é o ponto-chave do BNE. O `site:bne.com.br` com `after:` não trouxe vaga do BNE em dois dias.
- **Consequências:** o coletor aplica a régua de sempre, com o corte de 4 dias pelo `datePosted` do JSON-LD. O título da vaga é genérico ("desenvolvedor - home office"): o nível júnior ou pleno sai da descrição. Vaga sem nível na descrição entra como "nível não informado". O BNE home office aparece no painel 2 de desempenho, uma linha.

## Fatos medidos em 2026-12-16
- São Luís "desenvolvedor": 6 vagas exatas, de 2024-08 a 2026-01. O resto da página é de outras cidades.
- São Luís "programador": a vaga mais nova é a `6280300`, de 2026-12-07.
- Em 2026, São Luís teve cerca de 8 vagas de TI no BNE, menos de 1 por mês. A lista vazia de São Luís é esperada.
- Home office do Brasil todo: 5697 vagas. Das 15 primeiras, 5 eram de 2026-12-15 e as outras de 2026-11-23 a 2026-12-07.
- O `fetch` de 32 páginas de vaga, com pausa de 0,7 s, trouxe o `datePosted` de todas, sem bloqueio.
- Causa provável do zero pelo Google: [[busca-plano-buscas-validadas-indexacao-google]].

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]] · Técnicas: [[busca-plano-tecnicas]]
- Decisão de origem: [[busca-decisao-2026-12-14-bne-como-site-de-vaga]]
- Diário: [[diario-2026-12-16]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
