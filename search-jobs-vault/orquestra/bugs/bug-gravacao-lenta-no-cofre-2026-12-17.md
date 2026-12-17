---
tipo: bug
funcionalidade: geral
status: aberto
criado: 2026-12-17
aliases: [gravação lenta, registro demorado no cofre, slow vault write]
---
# 🐞 Gravar uma mudança no cofre demora

## Contexto
Em 2026-12-17, o humano aprovou o coletor próprio dos sites diretos ([[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]). A thread gravou a decisão e fez o commit `3d045fb`. O humano achou o registro lento e pediu a causa, para acelerar as próximas vezes.

## Sintoma
- Esperado: decisão aprovada → nota gravada e commit em poucos minutos.
- Observado: duas rodadas de pergunta ao humano antes de gravar, 14 chamadas da CLI só para a gravação, 16 notas tocadas e 2 rodadas do `verificar`.

## Impacto
O humano espera, e a thread gasta contexto em leitura e escrita repetida. Cada mudança de regra de busca repete o custo.

## Hipóteses
- **Releitura do CLAUDE.md:** descartada. A thread leu o CLAUDE.md uma vez só, no início.
- **Leitura inicial do cofre:** pesa só quando a thread começa fria (cerca de 26 chamadas da CLI para ler as 18 decisões de busca e os planos). Na gravação, a thread usou o que já tinha lido.
- **Causas medidas:** abaixo, em "Evidências encontradas".

## Linha do tempo técnica
- 09:56: o humano pediu o coletor próprio. A thread propôs e perguntou se podia gravar: o CLAUDE.md diz que só o orquestrador grava, e a thread grava só com aval explícito ([[diario-2026-12-16]]).
- 09:58: o humano não entendeu um ponto da proposta. A thread explicou e abriu a escolha A ou B (`site:` duplicado no Google).
- 09:59: o humano respondeu nos dois cartões.
- 09:59 a 10:03: varredura do impacto (9 chamadas de busca), leitura de 3 modelos e do diário anterior, script de gravação, `verificar` com 1 ERRO, correção, `verificar` limpo, commit.

## Pseudocódigo do problema
```
mudança aprovada
  -> pedir aval de gravação à parte          # rodada extra com o humano
  -> buscar toda nota que cita o estado antigo   # "uma versão só"
       busca com site:  -> erro de operador
       busca com contexto -> 147 mil caracteres, estoura o limite
  -> ler modelos (decisão, diário) e padroes
  -> reescrever o estado em 9 notas além da decisão nova
  -> verificar -> plano passou de 2000 palavras -> encurtar -> verificar
  -> commit
```

## Testes feitos
- Contagem das chamadas desta gravação: 14 da CLI (2 com erro e 1 grande demais) e 5 do shell (script, 2 `verificar`, commit, conferência).
- Contagem das notas: 2 novas (decisão e diário) e 14 alteradas (5 decisões antigas, 2 decisões com ajuste de painel ou captcha, 4 planos, contexto, padroes, plano de sites diretos reescrito).

## Evidências encontradas
1. **Aval em duas etapas:** o humano já tinha pedido a mudança, mas a thread precisou de um segundo sim para gravar. A proposta tinha um ponto aberto (A ou B), o que somou mais uma rodada.
2. **O mesmo fato em muitas notas:** a lista dos sites diretos estava em 5 decisões, no plano, no plano de sites diretos, nas técnicas, na nota de indexação e no contexto. A regra "uma versão só" obriga a reescrever todas.
3. **Limites da CLI:** `obsidian_search` não aceita `site:` sem aspas ("Operator site not recognized"). A busca com contexto num termo amplo devolveu 147 mil caracteres. A CLI não grava: a escrita vai por script no shell, com troca de texto exato.
4. **Plano perto do limite de palavras:** o plano de buscas validadas tinha cerca de 1990 palavras. A seção nova passou de 2000 e exigiu uma segunda passada.
5. **Modelos lidos a cada gravação:** modelo de decisão, modelo de diário e padroes.

## Correção aplicada
Nenhuma ainda. As propostas abaixo dependem do aval do humano.

## Solução
Propostas para acelerar, `[a confirmar]` com o humano:
1. **Aval junto com a decisão:** o sim do humano a uma mudança, num cartão ou na thread, vale também como aval para a thread gravar e commitar. Uma pergunta só, com as opções abertas no mesmo cartão.
2. **Um dono por fato:** a lista de sites diretos e de coletores mora só no plano de sites diretos e no plano de buscas validadas. Decisão antiga recebe só 1 linha "atualizada por" com link para a nota nova, sem reescrever o texto.
3. **Busca certa na CLI:** termo com `:` vai entre aspas (`"bne.com.br"`). Busca com contexto só com `path` estreito.
4. **Dividir o plano agora:** separar as seções de Google e de grandes empresas do plano de buscas validadas em notas próprias, antes do próximo ajuste.
5. **Script reutilizável:** um script de troca com conferência (cada trecho antigo existe uma vez só, senão nada grava) guardado no Vault e trazido pelo `cofre.py sincronizar`.

## Como validar que não voltou
Na próxima mudança de regra de busca: uma rodada de pergunta só, no máximo 5 chamadas da CLI na varredura, `verificar` limpo na primeira passada.

## Logs que deveriam existir
O diário do dia registra, em cada gravação, o número de rodadas de aval, de notas tocadas e de passadas do `verificar`.

## O que aprendi
O custo não veio da leitura do CLAUDE.md. Veio do aval em duas etapas e do mesmo fato copiado em muitas notas.

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Decisões: [[busca-decisao-2026-12-17-coletor-proprio-de-sites-diretos]]
- Outros bugs: [[bug-leitura-do-cofre-sem-cli-2026-12-07]]
- Diário: [[diario-2026-12-17]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
