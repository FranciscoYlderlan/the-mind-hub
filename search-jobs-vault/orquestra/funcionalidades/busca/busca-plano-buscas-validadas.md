---
tipo: plano
funcionalidade: busca
status: proposta
criado: 2026-12-07
aliases: [buscas booleanas validadas, buscas vencedoras, conjunto de buscas, validated job searches]
---
# 🎯 Buscas validadas — o conjunto que a rodada diária usa

> [!tldr] Em uma linha
> As buscas que sobreviveram às 3 rodadas de 2026-12-07 (22; a `analista` saiu em 2026-12-14), por fonte, prontas para copiar; a rodada diária usa só estas.

> [!warning] Proposta da IA
> A lista é proposta medida; a regra de usar só ela é a decisão [[busca-decisao-2026-12-07-rodada-diaria-usa-buscas-validadas]].

## Objetivo desta rodada
Achar a quantidade ideal de buscas, não uma busca boa: o menor conjunto que, somado, traz o máximo de vagas boas para o [[perfil-contexto]] em cada fonte. Técnica de cada fonte (APIs, limites, bloqueios): [[busca-plano-tecnicas]].

## Como foi medido
- **Rodada 1:** 8 agentes, uma abordagem cada (cargo exato, sinônimos e inglês, habilidades, frases de recrutador, exclusão de ruído, ampla estreitada, sites de carreira, vocabulário de vagas boas); 187 buscas, 20 primeiros resultados, uma mudança por vez.
- **Rodada 2:** revisão cruzada por fonte, combinação e reteste na janela de 4 dias (até 2026-12-03).
- **Rodada 3:** as finalistas repetidas na janela 2026-11-26 a 2026-12-02; caiu ou não acrescentou vaga = descartada.
- **Precisão** = boas ÷ avaliadas. **Cobertura** = boas da busca ÷ vagas boas únicas da fonte (R1+R2+R3). **Exclusivas** = só ela achou. Régua de vaga boa: a do [[busca-contexto]].
- Bases das coberturas: posts 33, LinkedIn Vagas 34, Google 21, Gupy 13, grandes empresas 7 vagas boas únicas.

## Conjunto validado

### Posts do LinkedIn (canal preferido; email é bônus)
Busca de conteúdo logada, `sortBy="date_posted"` e `datePosted="past-week"`. Máximo de 2 grupos com OR; `NOT` e frases longas zeram.

| Busca | Abordagem | Prec. R2 | Prec. R3 | Cob. | Excl. |
|---|---|---|---|---|---|
| `oportunidade AND desenvolvedor AND (júnior OR pleno) AND remoto` | frases de recrutador | 0,25 (6/24) | — | 18% | 1 |
| `(candidatar OR candidate-se) AND desenvolvedor AND (júnior OR pleno)` | frases de recrutador | 0,42 (5/12) | — | 15% | 2 |
| `Requisitos AND desenvolvedor AND (júnior OR pleno) AND remoto` | vocabulário de vaga | 0,20 (2/10) | — | 6% | 1 |
| `"Modelo de trabalho" AND desenvolvedor AND (júnior OR pleno)` | vocabulário de vaga | 0,22 (2/9) | — | 6% | 1 |
| `#vagasti júnior remoto` | frases de recrutador | 0,17 (1/6) | 0,50 (3/6) | 12% | 2 |
| `desenvolvedor OR developer` + `fromOrganization` das 7 páginas agregadoras (e busca separada das 4 novas) | autor | 0,04 (2/51) | — | 12% | 4 |

URLs prontas:
- `https://www.linkedin.com/search/results/content/?keywords=oportunidade%20AND%20desenvolvedor%20AND%20%28j%C3%BAnior%20OR%20pleno%29%20AND%20remoto&sortBy=%22date_posted%22&datePosted=%22past-week%22`
- `https://www.linkedin.com/search/results/content/?keywords=%28candidatar%20OR%20candidate-se%29%20AND%20desenvolvedor%20AND%20%28j%C3%BAnior%20OR%20pleno%29&sortBy=%22date_posted%22&datePosted=%22past-week%22`
- `https://www.linkedin.com/search/results/content/?keywords=Requisitos%20AND%20desenvolvedor%20AND%20%28j%C3%BAnior%20OR%20pleno%29%20AND%20remoto&sortBy=%22date_posted%22&datePosted=%22past-week%22`
- `https://www.linkedin.com/search/results/content/?keywords=%22Modelo%20de%20trabalho%22%20AND%20desenvolvedor%20AND%20%28j%C3%BAnior%20OR%20pleno%29&sortBy=%22date_posted%22&datePosted=%22past-week%22`
- `https://www.linkedin.com/search/results/content/?keywords=%23vagasti%20j%C3%BAnior%20remoto&sortBy=%22date_posted%22&datePosted=%22past-week%22`
- Agregadoras novas (4): `https://www.linkedin.com/search/results/content/?keywords=desenvolvedor%20OR%20developer&fromOrganization=%5B%22110344426%22%2C%2227207647%22%2C%22146671035%22%2C%22145395597%22%5D&sortBy=%22date_posted%22&datePosted=%22past-week%22`
- Agregadoras: `https://www.linkedin.com/search/results/content/?keywords=desenvolvedor%20OR%20developer&fromOrganization=%5B%22107580986%22%2C%2214024702%22%2C%22101314010%22%2C%22105171676%22%2C%2296021548%22%2C%22104658831%22%2C%22135155360%22%5D&sortBy=%22date_posted%22&datePosted=%22past-week%22`

### Páginas agregadoras
Páginas que só publicam vagas; todas entram numa busca só (`fromOrganization`). IDs lidos do `entityUrn` da página e confirmados pelo autor dos posts.
- **Entram (7):** Padrinho `107580986` (link pede cadastro: achar a origem pelo título e pela empresa, [[busca-decisao-2026-12-14-padrinho-vaga-pela-origem]]); Nerdin Vagas de TI `14024702`; Quero Home `101314010`; Vaga Home Office `105171676`; Vagas Remotas `96021548` (maior rendimento em dev); Recruta Vagas Home Office `104658831`; Home Office Brasil `135155360`.
- **Ficam de fora:** Minha Vaga Home Office `110657975` (espelho da Quero Home, 29 posts por semana, empurra as outras para fora); Remotar `65542344` e Home Office Vagas Remotas `103781998` (quase sem TI); outras 10 sem TI ou sem vaga na semana. Lista em `Anexos/buscas-2026-12-07/r2-agregadoras.json`.
- Cada busca mostra só ~50 posts, mesmo com 20 IDs: o limite é de resultados, não de IDs. Por isso a lista tem poucas páginas de volume, sem espelhos.
- `desenvolvedor OR developer` rende mais que `júnior OR pleno` (que puxa vaga não-TI).
- **Entram desde 2026-12-09 (4), em busca separada:** Café Bugado `110344426`; Lara Assessoria `27207647`; Todas as Vagas `146671035`; vaguinhas `145395597` ([[busca-decisao-2026-12-09-agregadoras-novas-e-painel-de-desempenho]]).
- **Medidas em 2026-12-09 e fora:** Renda Remota `145382927` e Recrutei Empregos `103417059` (sem vaga relevante); eaiRH `126284063` (1 vaga); DEVagas e SóRemoto (reciclam posts antigos); Jobs Brasil, Candidata ai, Vagas para PR, EmpregosTec (espelhos). Sem ID: JobHero. GuiaManeiro e ViUmaVaga entram como sites de vaga ([[busca-decisao-2026-12-09-guiamaneiro-e-viumavaga-como-sites]]).
- Não verificadas: DEVagas, SóRemoto, Café Bugado, Guia de TI, ViUmaVaga, Trampos, GeekHunter, Remote Brasil.

### LinkedIn Vagas
A busca nova do LinkedIn é por IA: ignora AND, OR, aspas e parênteses e pesa o perfil da conta. O que muda o resultado é o assunto. Entrar direto por `/jobs/search-results/`, com `remote` ou `remoto` na string: a entrada por `/jobs/search/` soma `f_SAL`, e `f_WT=2` não filtra ([[busca-plano-tecnicas]]). `NOT` casa com a descrição e tira vaga boa.

| Busca | Abordagem | Prec. R2 | Prec. R3 | Cob. | Excl. |
|---|---|---|---|---|---|
| `desenvolvedor AND (júnior OR junior OR pleno)` | ampla estreitada | 0,25 (5/20) | 0,31 (4/13) | 26% | 4 |
| `python AND (automação OR ETL OR RPA OR dados) AND (júnior OR junior OR jr) AND remoto` | habilidades | 0,15 (3/20) | 0,17 (2/12) | 15% | 2 |

Filtros das duas: `&f_TPR=r345600&geoId=106057199`. A primeira ganha ` remote` no fim da string; a segunda já tem `remoto`. URLs: `https://www.linkedin.com/jobs/search-results/?keywords=desenvolvedor%20AND%20(j%C3%BAnior%20OR%20junior%20OR%20pleno)%20remote&f_TPR=r345600&geoId=106057199` e `https://www.linkedin.com/jobs/search-results/?keywords=python%20AND%20(automa%C3%A7%C3%A3o%20OR%20ETL%20OR%20RPA%20OR%20dados)%20AND%20(j%C3%BAnior%20OR%20junior%20OR%20jr)%20AND%20remoto&f_TPR=r345600&geoId=106057199`. A busca `analista` saiu em 2026-12-14 ([[busca-decisao-2026-12-14-sai-busca-analista-do-linkedin-vagas]]).

### Google e plataformas
Google só no Claude in Chrome, `hl=pt-BR&gl=br`; só vaga direta, nunca post do LinkedIn ([[busca-decisao-2026-12-09-google-so-vaga-direta]]); captcha por volta da 8ª busca seguida: avisar o humano e esperar ([[busca-decisao-2026-12-08-google-no-claude-in-chrome-com-captcha-assistido]]).

| Busca | Abordagem | Prec. R2 | Prec. R3 | Cob. | Excl. |
|---|---|---|---|---|---|
| `(site:abler.com.br OR site:quickin.io OR site:99jobs.com OR site:breezy.hr OR site:factorialhr.com.br OR site:vagas.com.br OR site:geekhunter.com.br OR site:programathor.com.br OR site:bne.com.br) (desenvolvedor OR developer) (júnior OR pleno) remoto after:<hoje-4>` | sites de carreira | 0,29 (2/7) | não mensurável | 10% | 2 |
| `(site:inhire.app OR site:solides.jobs OR site:recrutei.com.br OR site:jobs.lever.co OR site:job-boards.greenhouse.io OR site:teamtailor.com OR site:br.indeed.com OR site:guiamaneiro.com.br OR site:viumavaga.com.br OR site:bne.com.br) (desenvolvedor OR developer) (júnior OR pleno) after:<hoje-4>` | ampla estreitada | 0,40 (2/5) | não mensurável | 10% | 2 |
| Google Vagas: `desenvolvedor OR "engenheiro de software" OR "software engineer" júnior remoto últimos 3 dias` + `&ibp=htl;jobs` | sinônimos e inglês | 0,17 (1/6) | não mensurável | 5% | 1 |

GuiaManeiro e ViUmaVaga: sites abertos direto (`https://guiamaneiro.com.br/`, `https://viumavaga.com.br/conecta/`) e na busca de ATS, desde 2026-12-09 ([[busca-decisao-2026-12-09-guiamaneiro-e-viumavaga-como-sites]]). Indeed na busca de ATS desde 2026-12-09, sem medição à parte; só vaga individual conta ([[busca-decisao-2026-12-09-indeed-nas-buscas-de-plataformas]]). BNE aberto direto: São Luís ("desenvolvedor" e "programador") desde 2026-12-14 ([[busca-decisao-2026-12-14-bne-como-site-de-vaga]]) e home office desde 2026-12-16 ([[busca-decisao-2026-12-16-bne-home-office-direto]]); `site:bne.com.br` nas duas buscas do Google. Técnica: [[busca-plano-tecnicas]].

Risco de vaga nova ainda não indexada: [[busca-plano-buscas-validadas-indexacao-google]].

O Google não isola janela passada (`after:`/`before:` e `tbs=cdr` devolvem zero): a R3 do Google não foi possível.

### Gupy
Sem booleano: cada termo é uma busca. Chrome, aba de `portal.gupy.io`: `fetch('/api/job-search/jobs?jobName=<termo>&limit=100&offset=0&sortBy=publishedDate&sortOrder=desc&workplaceType=remote')`, corte pela `publishedDate` e filtro de título.

| Termo | Prec. R2 | Prec. R3 | Cob. | Excl. |
|---|---|---|---|---|
| `desenvolvedor` | 0,20 (3/15) | 0,17 (3/18) | 46% | 3 |
| `junior` | 0,50 (1/2) | 0,43 (3/7) | 31% | 3 |
| `developer` | 1,0 (1/1) | sem vagas | 8% | 1 |
| `trainee` | 1,0 (1/1) | sem vagas | 8% | 1 |

### Grandes empresas (atenção especial)
Só remoto ou São Luís. Hoje elas abrem pouca vaga remota júnior/pleno (Tier 1: ~5 em 4 dias). Lista e tiers: [[empresas-contexto]].

| Busca | Fonte | Prec. R2 | Prec. R3 | Cob. | Excl. |
|---|---|---|---|---|---|
| Gupy remoto, 30 termos de `jobName`, filtro de `careerPageName` pelas empresas Tier 1 e 2 | gupy | 0,14 (3/22) | 0,10 (1/10) | 71% | 4 |
| LinkedIn com filtro de empresa do Tier 1 (URL abaixo); ler só acima de "We found more results" | linkedin-vagas | 0,07 (1/14) | 0 (0/13) | 14% | 1 |
| Lever CI&T: `api.lever.co/v0/postings/ciandt?mode=json`, remoto, sem Senior/Master/Specialist | portal | 0 (0/9) | 0,14 (1/7) | 14% | 1 |
| Gupy `state=Maranhão`, 11 termos, cidade São Luís | gupy | 0 (0/10) | 0 (0/6) | 0% | 0 |

A última fica pela regra de São Luís, não pela medida. URL do filtro de empresa (Tier 1, 19 páginas):
`https://www.linkedin.com/jobs/search-results/?keywords=desenvolvedor%20OR%20developer%20OR%20analista%20remote&geoId=106057199&f_TPR=r345600&f_C=162778%2C685433%2C3767529%2C2331841%2C534219%2C1035270%2C247645%2C333329%2C35128%2C32146%2C434631%2C14226%2C4206%2C2977558%2C80743054%2C2716944%2C2960917%2C7293%2C6668`

## Como a rodada diária roda
O orquestrador não busca: despacha 5 coletores em paralelo (pesquisadores), **um por fonte e nunca dois na mesma fonte**: posts, LinkedIn Vagas, Gupy, Google, grandes empresas. Cada coletor só toca a sua fonte.
- **Briefing de cada coletor:** rodar só as buscas da sua seção acima, com strings e filtros exatos, sem termo novo; ler os 20 primeiros resultados de cada uma (ou até a data passar de 4 dias); devolver as vagas boas e parciais. Exceção: buscas extras de júnior, marcadas "extra" ([[busca-decisao-2026-12-09-foco-junior-e-agregadoras-ativas]]). Em post, abrir o link de inscrição e entregar ele ([[busca-decisao-2026-12-09-link-de-inscricao-do-post]]). Régua: [[busca-decisao-2026-12-09-regua-sem-dados-ingles-e-exterior]].
- **Régua:** nacional (empresa e contrato no Brasil, descrição em português); até 4 dias; júnior de desenvolvimento, sem analista, cientista ou engenheiro de dados, ou pleno back/front/full stack com Node/TS, .NET ou Python; remoto, ou presencial/híbrido em São Luís; fora sênior, especialista, staff, lead, gestão, estágio. Detalhe: [[busca-contexto]] e [[perfil-contexto]].
- **Ranque:** match alto, médio ou baixo, pela stack pedida contra o [[perfil-contexto]], com o motivo em uma linha. Cada vaga: título, empresa, nível, modalidade, data, link, canal, email (bônus) e a busca que a achou.
- **Limites no Chrome compartilhado:** LinkedIn logado com pausa ≥ 6 s e no máximo 10 carregamentos por coletor; Google no máximo 7 buscas; aviso de limite ou captcha: parar a fonte e relatar. Exceção do Google: captcha não cancela a busca; o coletor avisa o humano e espera a liberação ([[busca-decisao-2026-12-08-google-no-claude-in-chrome-com-captcha-assistido]]). Coletor não usa API interna com token.
- **Consolidador (6º agente, depois dos 5):** recebe as 5 listas; remove duplicatas só quando é a mesma vaga: mesmo link ou ID, ou mesma empresa + cargo **e** mesma descrição (requisitos, área e local iguais). Empresa + cargo iguais com descrição diferente são vagas diferentes (outro setor). Na dúvida, mantém as duas, marcadas "possível duplicata". Guarda todas as fontes onde a vaga apareceu; tira as já registradas em [[candidaturas-contexto]]; monta duas listas ranqueadas, uma de pleno e outra de júnior (match, grandes empresas em destaque, post com email antes; [[busca-decisao-2026-12-07-entrega-em-duas-listas]]) e devolve. No fim, monta os dois painéis de desempenho, agregadoras e demais fontes ([[busca-decisao-2026-12-09-agregadoras-novas-e-painel-de-desempenho]]). Coletor e consolidador não gravam no cofre: devolvem relatório. Não busca nada.
- **Orquestrador:** despacha os 5 coletores e o consolidador, grava o `consolidado.md` como foi gerado em `Anexos/rodadas/<data>/` (pode dividir por seção) ([[busca-decisao-2026-12-08-rodada-em-anexos]]), entrega o ranking ao humano e registra as inscrições. Busca sem vaga boa por dias: levar ao humano.

## Descartadas (motivo)
- Posts: `(vaga OR contratando) AND desenvolvedor AND (júnior OR pleno) AND remoto` (redundante com `oportunidade`, que cobre 3 dias em vez de 12 h); qualquer string com 3 grupos OR, `NOT` ou frase longa (zera).
- LinkedIn Vagas: `analista AND (sistemas OR TI OR suporte OR dados) AND (júnior OR jr) AND remoto` (dois dias sem vaga boa, só suporte e implantação; [[busca-decisao-2026-12-14-sai-busca-analista-do-linkedin-vagas]]); títulos em inglês com grade, pleno + stack, QA júnior, São Luís (redundantes ou sem vaga).
- Google: busca de posts `site:linkedin.com/posts` (Google indexa post com 5 a 7 dias de atraso; [[busca-decisao-2026-12-09-google-so-vaga-direta]]); Remotar (redundante); WebSearch (ignora `site:`); ATS globais em inglês (só vaga internacional).
- Gupy: `pleno`, `sistemas`, `front-end`, `fullstack`, termos de stack (redundantes com `desenvolvedor`).
- Grandes: Greenhouse em lote, Eightfold do Mercado Livre, Workday do Santander, string só com nomes de empresas (0 vaga remota boa).

## Prioridades
1. Posts (canal preferido) → 2. LinkedIn Vagas → 3. Gupy → 4. Google → grandes empresas sempre, em destaque.

## Candidatos a registro
- Verificar as agregadoras não testadas (DEVagas, SóRemoto, Café Bugado e outras).
- Medir o filtro de empresa do LinkedIn com o Tier 2.
- Busca que passar dias sem vaga boa: levar ao humano antes de tirar.

### 🔗 Conexões
- Hub: [[busca-contexto]]
- Técnicas: [[busca-plano-tecnicas]] · Decisão: [[busca-decisao-2026-12-07-rodada-diaria-usa-buscas-validadas]]
- Empresas: [[empresas-contexto]] · Perfil: [[perfil-contexto]]
- Mapa: [[moc-orquestra]]
