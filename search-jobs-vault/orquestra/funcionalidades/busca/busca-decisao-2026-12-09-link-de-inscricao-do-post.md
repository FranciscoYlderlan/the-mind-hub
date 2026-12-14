---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-09
substitui:
---
# ✅ Post de vaga entrega o link de inscrição, aberto e conferido

- **Proposta (plano):** [[busca-plano-buscas-validadas]] o coletor de posts devolvia o link do post, às vezes inferido pelo ID do DOM, sem abrir.
- **Decisão:** para cada post, o coletor abre o post e clica no link de inscrição dele (Gupy, Quickin, formulário, site da empresa). O link entregue é o da página de inscrição, não o do post. O coletor confere que a página de inscrição abre e que a vaga segue aberta.
- **Alteração:** "link" da vaga de post passa a ser o link de inscrição conferido. O link do post fica só como fonte, numa coluna à parte.
- **Motivo:** na rodada de 2026-12-08 alguns posts já estavam apagados e os links vieram quebrados ([[diario-2026-12-08]]). O humano pediu a regra em 2026-12-09.
- **Consequências:** post apagado, link de inscrição quebrado ou vaga encerrada: a vaga sai da lista. Post sem link, só com email: entra com o email como canal e sem link de inscrição. Link inferido sem abrir fica proibido. Encurtador (lnkd.in, bit.ly) é aberto até a página final. A validação vale para todo link externo, de qualquer fonte: link quebrado não entra. No LinkedIn Vagas, o coletor pode clicar em "Apply" para pegar o link externo; a marca "Clicked apply" no rastreador do humano é aceita (humano, 2026-12-09). Site de vagas com layout de lista e painel (Indeed `vjk`/`jk`, LinkedIn `currentJobId`, Glassdoor `jl` e semelhantes): link de busca com ID de vaga é convertido para a página da vaga e conferido; busca sem ID é descartada. Vale para link vindo de post ou do Google ([[busca-decisao-2026-12-09-indeed-nas-buscas-de-plataformas]]). Post do Padrinho: o link pede cadastro no "meupadrinho"; o coletor acha a página de origem pelo título e pela empresa ([[busca-decisao-2026-12-14-padrinho-vaga-pela-origem]]).

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]] · Técnicas: [[busca-plano-tecnicas]]
- Decisões relacionadas: [[busca-decisao-2026-12-09-regua-sem-dados-ingles-e-exterior]], [[busca-decisao-2026-12-09-foco-junior-e-agregadoras-ativas]]
- Diário: [[diario-2026-12-09]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
