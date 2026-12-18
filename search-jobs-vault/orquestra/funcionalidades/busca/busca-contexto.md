---
tipo: contexto
funcionalidade: busca
status: em-construcao
etapa: 3
criado: 2026-12-07
aliases: [regras de busca, mineração de vagas, job search, fontes de vagas]
---
# 🧭 Busca — regras da mineração de vagas

> [!tldr] Em uma linha
> Onde, como e com que filtros o agente busca vagas a cada rodada, e o que fazer quando um site bloqueia.

## Objetivo e motivação
Aumentar a quantidade e a qualidade das inscrições: cada rodada traz as vagas do dia, já filtradas pelo [[perfil-contexto]], sem repetir as que já estão em [[candidaturas-contexto]].

## Fatos que eu informei
- Ferramenta: **Claude in Chrome** (meu Chrome, com meus logins).
- Idade máxima da vaga: **4 dias** desde a abertura, em todas as fontes.
- Nível: júnior ou pleno, com foco principal em júnior (o máximo possível). Júnior: qualquer área de desenvolvimento e linguagem, se home office; fora analista, cientista e engenheiro de dados. Pleno: backend, frontend ou full stack com Node/TypeScript, C#/.NET ou Python.
- Modalidade: home office; presencial ou híbrido só em São Luís - MA.
- Só vagas nacionais: empresa e contrato no Brasil, sem vaga para trabalhar para fora. Descrição em inglês fica de fora, por enquanto ([[busca-decisao-2026-12-09-regua-sem-dados-ingles-e-exterior]]).
- Fontes, em ordem:
  1. Posts de vaga no LinkedIn: recrutadores, empresas e páginas agregadoras (11 páginas, entre elas Quero Home, Padrinho e Café Bugado; desempenho de cada uma no fim de toda rodada). Email no post é bônus, não critério. Do post, entregar o link de inscrição, não o do post ([[busca-decisao-2026-12-09-link-de-inscricao-do-post]]).
  2. Vagas do LinkedIn.
  3. Gupy.
  4. Google (só vaga direta; post do LinkedIn se busca no LinkedIn) e sites abertos direto, com coletor próprio ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]).
  5. A melhor forma que o agente encontrar para ampliar o alcance.
- **Grandes empresas**: minerar os portais de carreira de empresas grandes do Brasil (Itaú, Nestlé, Boticário e outras), que abrem muitas vagas e eu não acompanho. Lista: [[empresas-contexto]].
- Quando um site barrar a busca ou limitar o acesso: **me avisar na hora**, com o site e o que aconteceu. Sempre há um jeito de acessar o todo.

## Como cada rodada funciona
1. Ler [[candidaturas-contexto]] para não repetir vaga já aplicada ou descartada.
2. Rodar só as buscas de [[busca-plano-buscas-validadas]], na ordem das fontes, com os filtros de data de cada uma ([[busca-decisao-2026-12-07-rodada-diaria-usa-buscas-validadas]]).
3. Para cada vaga: título, empresa, nível, modalidade, cidade, data, link, canal (post com email, Easy Apply, Gupy, site), stack pedida e **nota de match** (alta, média, baixa) com o motivo.
4. Entregar duas listas do dia, uma de pleno e outra de júnior, cada uma ordenada por match; vagas de grandes empresas em destaque; post com email antes, como bônus. Vaga repetida de match alto vai para a repescagem ([[busca-decisao-2026-12-17-repescagem-de-match-alto]]). Toda vaga tirada vai para o arquivo de tiradas, com motivo e link ([[busca-decisao-2026-12-17-consolidado-tiradas-com-link]]).
5. Para a vaga que eu escolher: perfil mesclado com as palavras-chave da vaga, categorias e skills ajustadas e email (quando houver), a partir de [[perfil-contexto]] e [[adaptacao-contexto]].
6. Registrar em [[candidaturas-contexto]] o que eu apliquei e a métrica do dia.

## Termos de busca
- O conjunto validado, com strings e filtros prontos: [[busca-plano-buscas-validadas]]. Só ele roda na rodada diária.

## O que já foi feito
- 2026-12-07: regras registradas ([[diario-2026-12-07]]).
- 2026-12-07: 3 rodadas de medição de buscas booleanas (8 agentes); conjunto validado em [[busca-plano-buscas-validadas]].
- 2026-12-09: ajustes do humano: foco em júnior, agregadoras mais ativas, link de inscrição conferido, fora dados, inglês e vaga para fora ([[diario-2026-12-09]]).
- 2026-12-09: rodada com foco júnior, 20 vagas nas listas (júnior 9) ([[Anexos/rodadas/2026-12-09/consolidado|consolidado 2026-12-09]]).
- 2026-12-14: rodada com o BNE e o Padrinho pela origem, 21 vagas nas listas (júnior 5) ([[Anexos/rodadas/2026-12-14/consolidado|consolidado 2026-12-14]]).
- 2026-12-15: rodada com 15 vagas nas listas (júnior 2, pleno 8, nível não informado 5); 9 repetidas saíram ([[Anexos/rodadas/2026-12-15/consolidado|consolidado 2026-12-15]]).
- 2026-12-16: rodada com 12 vagas nas listas (júnior 3, pleno 7, nível não informado 2); 20 repetidas saíram ([[Anexos/rodadas/2026-12-16/consolidado|consolidado 2026-12-16]]).
- 2026-12-17: os 9 sites abertos direto ganham coletor próprio e saem das buscas `site:` do Google ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]).
- 2026-12-17: rodada com 6 coletores, 12 vagas nas listas (júnior 2, pleno 6, nível não informado 4); 14 repetidas saíram ([[Anexos/rodadas/2026-12-17/consolidado|consolidado 2026-12-17]]).
- 2026-12-17: vaga repetida de match alto vai para a repescagem, 3 vagas pleno na primeira ([[busca-decisao-2026-12-17-repescagem-de-match-alto]]).
- 2026-12-18: rodada com 6 coletores, 11 vagas nas listas (júnior 4, pleno 6, nível não informado 1), 5 pleno na repescagem; 22 repetidas saíram ([[Anexos/rodadas/2026-12-18/consolidado|consolidado 2026-12-18]]).
- 2026-12-08: primeira rodada diária oficial, 60 vagas únicas em duas listas ([[Anexos/rodadas/2026-12-08/consolidado|consolidado 2026-12-08]], [[diario-2026-12-08]]).

## Áreas sensíveis
- LinkedIn limita rolagem e buscas em sequência; Google e Gupy às vezes pedem captcha. O agente não resolve captcha: avisa e pede que eu resolva. No Google, sempre pelo Claude in Chrome, e o captcha não cancela a busca: eu libero o acesso ([[busca-decisao-2026-12-08-google-no-claude-in-chrome-com-captcha-assistido]]). Nos sites diretos, captcha ou verificação também espera a minha validação ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]).

## Mapa
- Buscas validadas: [[busca-plano-buscas-validadas]] · Sites diretos: [[busca-plano-buscas-validadas-sites-diretos]] · Descartadas: [[busca-plano-buscas-validadas-descartadas]] · Decisão: [[busca-decisao-2026-12-07-rodada-diaria-usa-buscas-validadas]] · Entrega em duas listas: [[busca-decisao-2026-12-07-entrega-em-duas-listas]] · Lista da rodada nos Anexos: [[busca-decisao-2026-12-08-rodada-em-anexos]] · Google com captcha assistido: [[busca-decisao-2026-12-08-google-no-claude-in-chrome-com-captcha-assistido]] · Incidente: [[bug-leitura-do-cofre-sem-cli-2026-12-07]] · Régua sem dados, inglês e exterior: [[busca-decisao-2026-12-09-regua-sem-dados-ingles-e-exterior]] · Link de inscrição do post: [[busca-decisao-2026-12-09-link-de-inscricao-do-post]] · Foco júnior e agregadoras: [[busca-decisao-2026-12-09-foco-junior-e-agregadoras-ativas]] · Indeed nas plataformas: [[busca-decisao-2026-12-09-indeed-nas-buscas-de-plataformas]] · Google só vaga direta: [[busca-decisao-2026-12-09-google-so-vaga-direta]] · Agregadoras e painel de desempenho: [[busca-decisao-2026-12-09-agregadoras-novas-e-painel-de-desempenho]] · GuiaManeiro e ViUmaVaga: [[busca-decisao-2026-12-09-guiamaneiro-e-viumavaga-como-sites]] · Repostagem não é vaga nova: [[busca-decisao-2026-12-10-repostagem-nao-e-vaga-nova]] · BNE como site de vaga: [[busca-decisao-2026-12-14-bne-como-site-de-vaga]] · Padrinho pela origem: [[busca-decisao-2026-12-14-padrinho-vaga-pela-origem]] · Sai a busca analista: [[busca-decisao-2026-12-14-sai-busca-analista-do-linkedin-vagas]] · BNE home office direto: [[busca-decisao-2026-12-16-bne-home-office-direto]] · Risco de indexação do Google: [[busca-plano-buscas-validadas-indexacao-google]] · Busca direta Recrutei, Abler, ProgramaThor e Sólides: [[busca-decisao-2026-12-16-busca-direta-recrutei-abler-programathor-solides]] · Indeed e Vagas.com com verificação assistida: [[busca-decisao-2026-12-16-indeed-e-vagas-com-direto-com-verificacao-assistida]] · Coletor próprio de sites diretos: [[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]] · Repescagem de match alto: [[busca-decisao-2026-12-17-repescagem-de-match-alto]] · Tiradas com link: [[busca-decisao-2026-12-17-consolidado-tiradas-com-link]]
- Técnicas por fonte: [[busca-plano-tecnicas]]
- Empresas: [[empresas-contexto]] · Histórico: [[candidaturas-contexto]] · Perfil: [[perfil-contexto]]

## Interpretação do agente
- "Até 4 dias" aplicado à data de publicação mostrada pela fonte. Repostagem não conta como vaga nova ([[busca-decisao-2026-12-10-repostagem-nao-e-vaga-nova]]).

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
