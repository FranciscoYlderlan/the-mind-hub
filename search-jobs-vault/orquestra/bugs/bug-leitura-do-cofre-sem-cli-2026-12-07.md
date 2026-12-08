---
tipo: bug
funcionalidade: busca
status: resolvido
criado: 2026-12-07
aliases: [leitura sem obsidian cli, consumo 10x, cat no cofre]
---
# 🐞 Leitura do cofre sem a Obsidian CLI multiplicou o consumo

## Contexto
Teste ponta a ponta do minerador (rodada de 2026-12-07, 5 coletores + consolidador), em sessão nova de projeto.

## Sintoma
O orquestrador leu as notas do cofre com `cat`, `find` e `grep` pelo shell, em vez da Obsidian CLI exigida no `CLAUDE.md`, e leu contexto que a tarefa não pedia. Os coletores também gravaram JSON no cofre, que é papel só do orquestrador.

## Impacto
Consumo cerca de 10x maior que o normal: entrada 397, saída 130,3 mil, gravação de cache 902 mil, leitura de cache 15,5 milhões de tokens.

## Hipóteses
- Causa: o orquestrador não leu o `CLAUDE.md` do cofre antes de tocar nas notas; seguiu o caminho do shell por padrão.
- Descartada: falha da CLI. A CLI respondia normalmente (`obsidian_search` e `obsidian_read` funcionaram quando usados).

## Linha do tempo técnica
1. Pastas conectadas; leitura direta de 5 notas e do `CLAUDE.md` com `cat`.
2. 5 coletores e consolidador despachados; coletores gravaram JSON em `Anexos/rodadas/2026-12-07/`.
3. O humano apontou a regra; a CLI foi carregada e passou a ser usada (consolidador leu `candidaturas-contexto` com `obsidian_read`).

## Pseudocódigo do problema
`ler nota → cat arquivo.md` em vez de `ler nota → obsidian_read(vault="search-jobs-vault", file=...)`.

## Testes feitos
`obsidian_search` em `search-jobs-vault` e `Vault`: respostas corretas.

## Evidências encontradas
Histórico de chamadas da sessão: `device_bash` com `cat`/`find`/`grep` antes de qualquer `obsidian_*`.

## Correção aplicada
Leitura de notas só pela CLI; shell só para escrever notas e rodar o `cofre.py`.

## Solução
Início de sessão: carregar as ferramentas `obsidian_*` por ToolSearch e ler o `CLAUDE.md` pela CLI antes de qualquer outra leitura. Briefing de coletor: devolver o resultado no relatório, sem gravar no cofre. Ler só as notas que a tarefa precisa.

## Como validar que não voltou
Na próxima rodada, nenhuma chamada `cat`/`grep`/`find` em `.md` do cofre; nenhum arquivo novo gravado por subagente; consumo comparável às rodadas normais.

## Logs que deveriam existir
Relatório do orquestrador e dos subagentes dizendo quais comandos da CLI usaram e se algo foi lido pelo shell.

## O que aprendi
Ler pelo caminho errado custa caro: além de quebrar a regra, puxa contexto demais e repete leitura em cache a cada chamada.

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Decisões: [[busca-decisao-2026-12-07-entrega-em-duas-listas]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
