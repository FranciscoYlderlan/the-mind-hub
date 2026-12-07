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
- Nível: júnior ou pleno. Júnior: qualquer área e linguagem, se home office. Pleno: backend, frontend ou full stack com Node/TypeScript, C#/.NET ou Python.
- Modalidade: home office; presencial ou híbrido só em São Luís - MA.
- Só vagas nacionais.
- Fontes, em ordem:
  1. Feed do LinkedIn (linkedin.com/feed/foryou/): posts de recrutadores, de preferência com email.
  2. Vagas do LinkedIn.
  3. Gupy.
  4. Google (vagas em geral).
  5. A melhor forma que o agente encontrar para ampliar o alcance.
- **Grandes empresas**: minerar os portais de carreira de empresas grandes do Brasil (Itaú, Nestlé, Boticário e outras), que abrem muitas vagas e eu não acompanho. Lista: [[empresas-contexto]].
- Quando um site barrar a busca ou limitar o acesso: **me avisar na hora**, com o site e o que aconteceu. Sempre há um jeito de acessar o todo.

## Como cada rodada funciona
1. Ler [[candidaturas-contexto]] para não repetir vaga já aplicada ou descartada.
2. Varrer as fontes na ordem, com filtro de data (LinkedIn: `f_TPR=r345600` = 4 dias; posts: ordenar por recentes; Gupy: data de publicação).
3. Para cada vaga: título, empresa, nível, modalidade, cidade, data, link, canal (post com email, Easy Apply, Gupy, site), stack pedida e **nota de match** (alta, média, baixa) com o motivo.
4. Entregar a lista do dia, ordenada por match e por canal (post com email primeiro).
5. Para a vaga que eu escolher: perfil reescrito, categorias e skills ajustadas e email (quando houver), a partir de [[perfil-contexto]] e [[adaptacao-contexto]].
6. Registrar em [[candidaturas-contexto]] o que eu apliquei e a métrica do dia.

## Termos de busca (ponto de partida)
- Júnior: "desenvolvedor júnior", "desenvolvedora júnior", "dev junior", "software engineer junior", "full stack júnior", "QA júnior", "analista de testes júnior", "#vagajunior", "vaga júnior remoto".
- Pleno: "desenvolvedor pleno node", "backend pleno typescript", "full stack pleno", "desenvolvedor .NET pleno", "C# pleno remoto", "react pleno remoto".
- Posts: combinar o termo com "remoto" ou "home office" e "enviar currículo para" / "@" (email).

## O que já foi feito
- 2026-12-07: regras registradas ([[diario-2026-12-07]]).

## Áreas sensíveis
- LinkedIn limita rolagem e buscas em sequência; Google e Gupy às vezes pedem captcha. O agente não resolve captcha: avisa e pede que eu resolva.

## Mapa
- Técnicas por fonte: [[busca-plano-tecnicas]]
- Empresas: [[empresas-contexto]] · Histórico: [[candidaturas-contexto]] · Perfil: [[perfil-contexto]]

## Interpretação do agente
- "Até 4 dias" aplicado à data de publicação mostrada pela fonte. [a confirmar] se repostagem conta como nova.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
