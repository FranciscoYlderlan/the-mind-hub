---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-14
substitui:
---
# ✅ Vaga do Padrinho: achar a página de origem pelo título e pela empresa

- **Proposta (plano):** pela [[busca-decisao-2026-12-09-link-de-inscricao-do-post]], o coletor abre o link de inscrição do post. No Padrinho (página agregadora `107580986`), esse link leva ao "meupadrinho", que pede cadastro para mostrar a vaga.
- **Decisão:** para post do Padrinho, o coletor pega o título da vaga e o nome da empresa do post. Ele busca a vaga com esses dois dados e acha a página de origem, onde a vaga foi ofertada. Exemplo do humano: `https://www.mirante.net.br/oportunidade/?code=788762`. O link entregue é o da página de origem, aberto e conferido.
- **Alteração:** nenhuma; o humano pediu a forma.
- **Motivo:** o humano pediu em 2026-12-14. O link do "meupadrinho" exige cadastro; a página de origem é pública.
- **Consequências:** a busca da origem usa o Google pelo Claude in Chrome (conta no limite de buscas do coletor) ou o portal de carreira da empresa. Origem não achada: a vaga entra como parcial, com o link do post como fonte e a nota "origem não achada". Data e régua de sempre; a data vale pela página de origem, quando ela mostra. As outras agregadoras seguem a regra do link de inscrição.

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]] · Técnicas: [[busca-plano-tecnicas]]
- Decisões relacionadas: [[busca-decisao-2026-12-09-link-de-inscricao-do-post]], [[busca-decisao-2026-12-09-agregadoras-novas-e-painel-de-desempenho]]
- Diário: [[diario-2026-12-14]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
