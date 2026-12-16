---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-14
substitui:
---
# ✅ BNE entra como site de vaga, com foco em São Luís

- **Proposta (plano):** o humano achou várias vagas para São Luís - MA no BNE (Banco Nacional de Empregos), com a palavra-chave "desenvolvedor". Ele não sabia ver a data de publicação.
- **Decisão:** o BNE entra como site de vaga, igual a GuiaManeiro e ViUmaVaga ([[busca-decisao-2026-12-09-guiamaneiro-e-viumavaga-como-sites]]). O coletor do Google abre direto duas buscas em São Luís, uma por palavra-chave: `https://www.bne.com.br/vagas-de-emprego-para-desenvolvedor-em-sao-luis-ma` e `https://www.bne.com.br/vagas-de-emprego-para-programador-em-sao-luis-ma`. O BNE também entra em todas as buscas do Google: `site:bne.com.br` nas duas buscas de sites de carreira e de ATS de [[busca-plano-buscas-validadas]].
- **Data de publicação:** a lista e a página da vaga não mostram data na tela. A data fica no JSON-LD da página da vaga (`JobPosting`, campo `datePosted`). O coletor lê esse campo; vaga sem `datePosted` fica de fora.
- **Alteração:** nenhuma; o humano pediu a forma.
- **Motivo:** o humano pediu em 2026-12-14: primeiro "desenvolvedor", depois também "programador", e por fim o BNE em todas as buscas do Google.
- **Consequências:** o coletor aplica a régua de sempre, com o corte de 4 dias pelo `datePosted`. Cada vaga entra com o link da página da vaga, aberto e conferido. O BNE aparece no painel 2 de desempenho, uma linha.

## Fatos medidos em 2026-12-14
- A busca "desenvolvedor" em São Luís deu 6 vagas exatas e mais vagas "relevantes" (programador, desenvolvedor de sistemas, outras cidades do MA).
- O rótulo "Exibido por Vagas Recentes" não ordena por data: a primeira vaga era de 2026-01-15. Não há filtro de data na busca.
- Das 20 primeiras vagas, só 1 era de dezembro (programador `6280300`, de 2026-12-07). As outras eram de 2024-08 a 2026-09.
- O código da vaga no fim do link cresce com o tempo: código maior indica vaga mais nova. Serve para triagem; a data vale pelo `datePosted`.
- A busca "programador" em São Luís deu 8 vagas exatas; a mais nova era a `6280300`, de 2026-12-07.
- Muitos `fetch` seguidos levam o BNE a pedir "Verificação adicional necessária". O coletor abre poucas vagas por vez, com pausa; verificação na tela: parar e avisar o humano.
- Muitas vagas com "desenvolvedor" no cargo não são de TI (promotor, comercial, professor). A régua de título e descrição continua valendo.
- A busca home office do Brasil todo (`https://www.bne.com.br/vagas-de-emprego-para-desenvolvedor/?HomeOffice=True`) entra direto desde 2026-12-16: [[busca-decisao-2026-12-16-bne-home-office-direto]].
- [a confirmar] se o `datePosted` muda quando a empresa renova a vaga. Repostagem não é vaga nova ([[busca-decisao-2026-12-10-repostagem-nao-e-vaga-nova]]).

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]] · Home office direto: [[busca-decisao-2026-12-16-bne-home-office-direto]] · Técnicas: [[busca-plano-tecnicas]]
- Decisões relacionadas: [[busca-decisao-2026-12-09-guiamaneiro-e-viumavaga-como-sites]], [[busca-decisao-2026-12-09-agregadoras-novas-e-painel-de-desempenho]]
- Diário: [[diario-2026-12-14]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
