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
- **Como:** a busca do portal só renderiza ~6 vagas no HTML. A técnica é a API interna do portal, numa aba do Chrome em `portal.gupy.io` (mesma origem; Bash e WebFetch não alcançam): `fetch('/api/job-search/jobs?jobName=<termo>&limit=100&offset=<n>&sortBy=publishedDate&sortOrder=desc&workplaceType=remote')`. A ordem por data não é exata: paginar até a maioria das vagas passar de 4 dias.
- `jobName` procura só no título, como frase: uma palavra por busca rende mais; acento e gênero não mudam nada; nível + stack zera. Não há booleano.
- Termos validados: [[busca-plano-buscas-validadas]] (`desenvolvedor`, `junior`, `developer`, `trainee`). Termos de stack só repetem o que `desenvolvedor` acha.
- Filtro no resultado: título com termo técnico; fora `sênior|sr|especialista|staff|lead|coordenador|gerente`; corte pela `publishedDate`. A API traz `description` e `careerPageName` (nome da empresa).
- São Luís: `&state=Maranhão` e filtro de cidade.
- **Resultado:** 2026-12-07: na R3 (2026-11-26 a 2026-12-02), `desenvolvedor` + `junior` acharam todas as 5 vagas boas.

## Minhas candidaturas na Gupy
- **Como:** `portal.gupy.io/my/applications` (abas Em andamento, Banco de talentos, Finalizadas). Ler para alimentar [[candidaturas-contexto]] e não repetir vaga.

## LinkedIn Vagas
- **Como:** busca logada no Chrome, entrando direto por `linkedin.com/jobs/search-results/?keywords=<string> remote&f_TPR=r345600&geoId=106057199` (Brasil, 4 dias, remoto), pausa ≥ 6 s entre páginas.
- A busca é por IA: ignora AND, OR, aspas e parênteses e pesa o perfil da conta; o que muda o resultado é o assunto da string. `NOT` casa com a descrição e tira vaga boa.
- A entrada por `/jobs/search/` redireciona para `/jobs/search-results/` e soma `f_SAL=f_SA_id_225001:272001`: só fica vaga com salário informado. Às vezes tira também o `f_WT=2`. A entrada direta por `/jobs/search-results/` não soma `f_SAL`, nem ao paginar (`&start=25`).
- Na página nova, `f_WT=2` não filtra: a página tira o parâmetro e mostra híbrida e presencial. O filtro "Remote" da própria interface só soma "remote" à string. Por isso o remoto vai na string: `remote` ou `remoto`. O parâmetro `location` é ignorado: cidade vai dentro da string.
- **Resultado:** 2026-12-14: busca `desenvolvedor AND (júnior OR junior OR pleno) remote` direto em `/jobs/search-results/`: 3 carregamentos, 23 vagas com local "(Remote)" e nenhuma híbrida ou presencial, sem `f_SAL`; South System (`4500847935`) nos 3. Página 2: 24 remotas, sem `f_SAL`. Com `remoto`, o mesmo. A busca python não foi testada [a confirmar].
- Endpoint público `jobs-guest`: WebFetch proibido pelo robots; pelo Chrome sem cookies dá 429 em 1 a 3 chamadas e **ignora `f_WT=2`** (mostra híbrida como remota). Não usar.
- Filtro de empresa: marcar as empresas no filtro "Empresa" da interface e copiar a URL com `f_C=` (não usar APIs internas com token).
- Buscas validadas: [[busca-plano-buscas-validadas]].

## Posts de vaga no LinkedIn
- **Como:** busca de conteúdo logada `linkedin.com/search/results/content/?keywords=<string>&sortBy="date_posted"&datePosted="past-week"`. O alvo são posts de vaga (recrutador, empresa, página agregadora); email no post é bônus, anotado só como informação.
- Sintaxe: no máximo 2 grupos com OR; `NOT` e frases longas entre aspas zeram; aspas com até 3 palavras funcionam (`"Modelo de trabalho"`).
- Cada busca mostra poucos posts; ordenar por data cobre de 10 h a 6 dias, conforme o termo. Termos de postagem (`oportunidade`, `candidatar`, `Requisitos`, `"Modelo de trabalho"`, `#vagasti`) rendem mais que `vaga`/`contratando`.
- Páginas agregadoras: filtro de autor `&fromOrganization=["<id>",...]`, vários IDs numa busca só.
- Padrinho: o link do post leva ao "meupadrinho", que pede cadastro. Buscar no Google o título da vaga + o nome da empresa e abrir a página de origem (ex.: `mirante.net.br/oportunidade/?code=788762`) ([[busca-decisao-2026-12-14-padrinho-vaga-pela-origem]]).
- Data exata do post pelo ID da activity (`id >> 22` = epoch em ms). Busca de posts pelo Google saiu: indexa com 5 a 7 dias de atraso ([[busca-decisao-2026-12-09-google-so-vaga-direta]]).
- A interface nova não mostra o link permanente do post.
- Buscas validadas: [[busca-plano-buscas-validadas]].

## Google
- **Como:** Google só no Claude in Chrome (`hl=pt-BR&gl=br`), captcha por volta da 8ª busca seguida; captcha: avisar o humano e esperar ([[busca-decisao-2026-12-08-google-no-claude-in-chrome-com-captcha-assistido]]). WebSearch ignora `site:` e `after:`: não serve.
- ATS brasileiros por `site:` (Quickin é o mais indexado), `after:<data>`; Google Vagas com `&ibp=htl;jobs` e "últimos 3 dias" no texto da busca (funciona como filtro de data).
- `after:`/`before:` juntos e `tbs=cdr` devolvem zero: não dá para isolar uma janela passada.
- O `after:` usa a última mudança que o Google viu na página, não a publicação. Toda vaga do Google tem a data real checada: `datePosted` do JSON-LD (Quickin, InHire, ProgramaThor) ou "Publicada há N dias" (BNE). No InHire, vale `publishedAt`, não `lastPublishedAt`.
- **Resultado:** 2026-12-16: 7 buscas, sem captcha; `num=20` ignorado (10 por página). Em 4 de 9 vagas abertas, a vaga tinha de 10 a 15 dias ([[busca-decisao-2026-12-16-busca-direta-recrutei-abler-programathor-solides]]).
- Buscas validadas: [[busca-plano-buscas-validadas]].

## BNE (Banco Nacional de Empregos)
- **Como:** abrir no Chrome `https://www.bne.com.br/vagas-de-emprego-para-desenvolvedor-em-sao-luis-ma` e `https://www.bne.com.br/vagas-de-emprego-para-programador-em-sao-luis-ma`. Desde 2026-12-16, também `https://www.bne.com.br/vagas-de-emprego-para-desenvolvedor/?HomeOffice=True` (Brasil todo; [[busca-decisao-2026-12-16-bne-home-office-direto]]). O padrão da URL é `vagas-de-emprego-para-<funcao>-em-<cidade>-<uf>`.
- No Google: o `site:bne.com.br` saiu das buscas em 2026-12-17; o BNE é lido só direto ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]). Só vaga individual conta (link `/vaga-de-emprego-...`), nunca página de lista.
- A tela não mostra data. Na página da vaga, ler o JSON-LD `JobPosting`, campo `datePosted`. Numa aba do `bne.com.br`, `fetch` de cada link da lista e regex `"datePosted":\s*"([^"]+)"` trazem as datas de uma vez.
- "Vagas Recentes" não ordena por data e não há filtro de data. O código no fim do link cresce com o tempo: código maior, vaga mais nova.
- Muita vaga com "desenvolvedor" no cargo não é de TI: filtrar por título e descrição.
- Muitos `fetch` seguidos levam a "Verificação adicional necessária": poucas vagas por vez, com pausa; verificação na tela: parar e avisar o humano.
- O HTML de toda página de vaga traz "Verificação adicional necessária" num modal oculto (`turnstile-overlay`). Procurar essa frase no HTML dá falso bloqueio: o teste certo é ver se veio o `datePosted`. [a confirmar] se a verificação de 2026-12-14 foi esse falso positivo.
- **Resultado:** 2026-12-14: "desenvolvedor", das 20 primeiras vagas, 1 de dezembro (2026-12-07), nenhuma nos 4 dias; "programador", 8 vagas exatas, a mais nova de 2026-12-07. Decisão: [[busca-decisao-2026-12-14-bne-como-site-de-vaga]].
- **Resultado:** 2026-12-14, rodada (janela 2026-12-10 a 2026-12-14): as duas buscas trazem as mesmas 17 vagas de São Luís, todas da área informática, mais 3 de Caxias. A mais nova de São Luís é o programador `6280300`, de 2026-12-07: nenhuma na janela. 25 `fetch` com pausa de 3,5 s, sem bloqueio. A busca "desenvolvedor" pagina até `?Page=10`; só a página 1 foi lida.
- **Resultado:** 2026-12-16: São Luís sem vaga nova (a mais nova segue a de 2026-12-07). Home office: 5697 vagas; das 15 primeiras, 5 de 2026-12-15. 32 `fetch` com pausa de 0,7 s, todos com `datePosted`, sem bloqueio.

## Sites com busca direta (Recrutei, Abler, ProgramaThor, Sólides)
Desde 2026-12-16 ([[busca-decisao-2026-12-16-busca-direta-recrutei-abler-programathor-solides]]). Coletor próprio desde 2026-12-17 ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]).
- **Recrutei:** `https://empregos.recrutei.com.br/busca?keyword=desenvolvedor&city=&state=` e `keyword=developer`. Ordem do mais novo para o mais velho; o card mostra a modalidade. Data exata no `datePosted` da página da vaga.
- **Abler:** `https://candidatos.abler.com.br/vagas?q=desenvolvedor`. Lista por ID decrescente; data no detalhe (`?slug=abler-<ID>`, "Publicada em"). A API `/api/candidate/v2/vacancies` dá 403 chamada direto: ler pela página.
- **ProgramaThor:** `https://programathor.com.br/jobs`. Sem busca por texto e sem filtro de data; lista por ID decrescente, com 2 vagas fixas no topo. Data no `datePosted` da vaga.
- **Sólides:** API sem token `https://vagas.solides.com.br/api/vacancies?page=1&take=20&title=<termo>&locations=&jobsType=remoto`. Ordem por `createdAt` decrescente (só o dia); `seniority`, `jobType` e cidade vêm em campos. URL da vaga: `https://<slug>.vagas.solides.com.br/vaga/<id>`. `solides.jobs` leva ao site institucional.
- O curl do container é barrado pelo proxy: ler pelo Chrome.
- **Resultado:** 2026-12-16 (janela 2026-12-12 a 2026-12-16): Recrutei 1 boa, Abler 1, ProgramaThor 1 com ressalva, Sólides 0.

## Indeed e Vagas.com (verificação assistida)
Desde 2026-12-16 ([[busca-decisao-2026-12-16-indeed-e-vagas-com-direto-com-verificacao-assistida]]).
- **Indeed:** `https://br.indeed.com/jobs?q=desenvolvedor&l=remoto&fromage=4&sort=date`. A lista não mostra data: o `fromage=4` faz o corte. A página 2 pede login: ler só a página 1.
- **Vagas.com:** `https://www.vagas.com.br/vagas-de-desenvolvedor?m%5B%5D=100%25+Home+Office&ordenar_por=mais_recentes`. O card mostra "Há N dias".
- Verificação da Cloudflare na tela: parar, avisar o humano e esperar o clique dele. O agente nunca clica.
- **Resultado:** 2026-12-16: Indeed página 1 com 15 vagas home office, 3 perto da régua; Vagas.com com 1 vaga, de 6 dias.

## Sites sem busca direta
- Greenhouse, Lever, InHire, Teamtailor, Quickin, Breezy e Factorial: só página ou API por empresa (InHire com header `X-Tenant`; Quickin `api.quickin.io/public/careersites/<slug>/jobs?sort=-created_at`). Seguem pelo Google.

## Grandes empresas
- **Como:** Gupy remota com filtro de `careerPageName` pelas empresas da lista; LinkedIn com filtro de empresa (`f_C`); APIs de ATS (Lever `api.lever.co/v0/postings/<empresa>?mode=json`, Greenhouse `boards-api.greenhouse.io/v1/boards/<token>/jobs`, Workday e Eightfold do próprio portal). Grandes escrevem título em inglês e com grade (Software Engineer I/II, IT Analyst I, Mid).
- Portais e tiers: [[empresas-contexto]]. Buscas validadas: [[busca-plano-buscas-validadas]].

### 🔗 Conexões
- Hub: [[busca-contexto]] · Buscas validadas: [[busca-plano-buscas-validadas]]
- Mapa: [[moc-orquestra]]
