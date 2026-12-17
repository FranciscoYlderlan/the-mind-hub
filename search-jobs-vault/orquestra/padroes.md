---
tipo: padroes
status: em-uso
criado: 2026-12-07
aliases: [padroes do projeto, padronização]
---
# 📏 Padrões — Search Jobs

> [!tldr] Em uma linha
> O bloco abaixo é lido pelo `cofre.py verificar`: termo fora do padrão, estado substituído (`antigo:`) e limite de palavras por nota dão ERRO.

```padroes
# termo fora do padrão => forma certa   ("re:" no início = expressão regular)
# antigo: termo do estado substituído => estado atual (nota dona)   (ERRO só fora do histórico)
limite-palavras: 2000
antigo: re:de preferência com email|filtrar os que têm email|post com email primeiro => posts de vaga; email é bônus (busca-contexto)
antigo: re:Feed do LinkedIn \(posts de recrutadores\) => Posts de vaga no LinkedIn (busca-plano-tecnicas)
antigo: re:Lista inicial \(proposta do agente\) => Lista com critério e tiers (empresas-contexto)
antigo: re:júnior de qualquer área técnica de TI => júnior de desenvolvimento, sem analista, cientista ou engenheiro de dados (busca-contexto)
antigo: re:sem analista ou cientista de dados => sem analista, cientista ou engenheiro de dados (busca-contexto)
antigo: re:jobs-guest.{0,40}f_WT=2 = remoto => jobs-guest ignora f_WT=2; busca logada direto por /jobs/search-results/ (busca-plano-tecnicas)
antigo: re:linkedin\.com/jobs/search/\?|Entrar por `/jobs/search/` => entrada direta por /jobs/search-results/, com "remote" na string e sem f_WT=2 (busca-plano-tecnicas)
antigo: re:no máximo 800 caracteres|até 800 caracteres => email com corpo de até 950 caracteres (adaptacao-decisao-2026-12-14-curriculo-sucinto-com-match-total)
antigo: re:ou que reforçam o match => só as skills que a vaga cita ou pede de forma direta (adaptacao-decisao-2026-12-14-curriculo-sucinto-com-match-total)
antigo: re:perfil reescrito|Reescrevo o \*\*Perfil\*\*|\*\*Perfil\*\* reescrito => perfil mesclado: texto do humano como base, com palavras-chave e requisitos da vaga que estão no perfil (adaptacao-contexto)
antigo: re:escolheu o BNE pelo Google para os demais recortes => BNE home office aberto direto (busca-decisao-2026-12-16-bne-home-office-direto)
antigo: re:coletor do Google abre|abertos? direto pelo coletor do Google|despacha 5 coletores => coletor de sites diretos abre os 9 sites; rodada com 6 coletores (busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos)
```

## Como usar
- Cada linha cita a nota dona: a decisão em `orquestra/funcionalidades/geral/` que fixou a regra.
- Despadronização achada: primeiro a regra (decisão + linha aqui), depois as notas.
- Mudou um estado: o antigo entra como linha `antigo:` (varredura de impacto, etapas B2 e B6).

## A definir (cada item vira decisão em `geral/`)
- Grafia do nome `Search Jobs` e o documento-fonte dela. [a preencher]
- Documentos-fonte com seções próprias e como são citados. [a preencher]
- Exceções de nome de arquivo, com o motivo. [a preencher]

### 🔗 Conexões
- Índice: [[CLAUDE]]
- Mapa: [[moc-orquestra]]
- Regras: [[manual-da-orquestra]]
