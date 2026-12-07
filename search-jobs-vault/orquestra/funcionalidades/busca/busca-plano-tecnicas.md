---
tipo: plano
funcionalidade: busca
status: proposta
criado: 2026-12-07
aliases: [técnicas de busca, search techniques, como minerar vagas]
---
# 🧭 Técnicas de busca — o que funciona em cada fonte

> [!tldr] Em uma linha
> Catálogo vivo das técnicas que o agente usa em cada fonte, com o resultado de cada rodada, para refinar com o tempo.

Regras e filtros: [[busca-contexto]]. Cada técnica tem **Como**, **Resultado** (rodada e números) e **Próximo ajuste**. Técnica que piorou sai daqui e vai para o diário.

## Gupy
- **Como:** a busca do portal (`portal.gupy.io/job-search/...`) só renderiza ~6 vagas no HTML e por relevância. A técnica é chamar a API interna do próprio portal, na aba do portal (mesma origem): `/api/job-search/jobs?jobName=<termo>&limit=100&offset=<n>&sortBy=publishedDate&sortOrder=desc` (opcional `&workplaceType=remote`). Para cada termo, paginar até a primeira vaga com mais de 4 dias.
- Termos: desenvolvedor, desenvolvedora, programador, engenheiro(a) de software, software engineer, analista desenvolvedor, analista de sistemas, full stack, fullstack, back-end, front-end, analista de testes, qa, react, java, .net, php, dados, developer.
- Filtro no resultado: título com termo técnico; fora `sênior|sr|especialista|staff|lead|coordenador|gerente`; `workplaceType=remote` ou cidade São Luís.
- A busca é "difusa" (ex.: "c#" e "qa" trazem motorista e mecânico): por isso o filtro de título é obrigatório.
- A própria API traz `description`: dá para medir o match (stack citada) sem abrir a vaga.
- **Resultado:** 2026-12-07: 29 termos, 141 vagas de até 4 dias, 13 depois do filtro.
- **Próximo ajuste:** testar filtro por `state=Maranhão`; acrescentar termos "estágio", "trainee", "suporte técnico" para júnior.

## Minhas candidaturas na Gupy
- **Como:** `portal.gupy.io/my/applications` (abas Em andamento, Banco de talentos, Finalizadas). Ler para alimentar [[candidaturas-contexto]] e não repetir vaga.

## LinkedIn Vagas
- **Como:** na aba do linkedin.com, chamar o endpoint público de listagem `/jobs-guest/jobs/api/seeMoreJobPostings/search?keywords=<termo>&geoId=106057199&f_TPR=r345600&f_WT=2&start=<0,10,20...>` (10 vagas por página). `geoId=106057199` = Brasil; `f_TPR=r345600` = últimos 4 dias; `f_WT=2` = remoto (sem ele para São Luís). Ler título, empresa, local e data com regex no HTML.
- Rodar em segundo plano dentro da página (a chamada longa trava a aba por mais de 45 s); pausa de 0,5 s entre páginas para não ser bloqueado.
- **Resultado:** 2026-12-07: 88 vagas (sem sênior) antes do **bloqueio 429** (excesso de requisições) depois de ~9 páginas seguidas. Avisado ao humano.
- **Próximo ajuste:** 1 termo por vez, pausa de 3 a 5 s entre páginas, ou usar a busca logada `linkedin.com/jobs/search/?keywords=...&f_TPR=r345600&f_WT=2&geoId=106057199` lendo a lista da tela. Na listagem pública, o local mostrado é a sede da empresa, não a vaga.

## Feed do LinkedIn (posts de recrutadores)
- **Como:** busca de conteúdo logada `linkedin.com/search/results/content/?keywords=<termo>&sortBy="date_posted"`, rolar a página e separar os posts pelo texto "Feed post"; filtrar os que têm email (`@dominio`).
- Termos curtos funcionam ("vaga júnior desenvolvedor"). Termos longos e o filtro `datePosted="past-week"` na URL deram zero resultado.
- Muitos posts são de agregadores (DEVagas, Guia de TI, Café Bugado) com link, não email; recrutador com email é minoria.
- **Resultado:** 2026-12-07: 9 posts lidos, 1 com email (vaga híbrida no RJ, fora do perfil).
- **Próximo ajuste:** termos "enviar currículo", "envie seu CV", "#vagaremota" e "talent acquisition"; feed "para você" do humano.

## Google
- **Como:** [a confirmar] Google Vagas (`ibp=htl;jobs`) e operadores: `site:gupy.io "júnior" "remoto"`, `site:jobs.lever.co`, `site:boards.greenhouse.io "Brasil"`, `site:*.inhire.app`, filtro de data "últimas 24 h/semana".

## Grandes empresas
- **Como:** muitas usam Gupy (`<empresa>.gupy.io`): a mesma API da Gupy com o nome da empresa resolve. As demais: Workday/Eightfold/portal próprio, mapeados em [[empresas-contexto]].

### 🔗 Conexões
- Hub: [[busca-contexto]]
- Mapa: [[moc-orquestra]]
