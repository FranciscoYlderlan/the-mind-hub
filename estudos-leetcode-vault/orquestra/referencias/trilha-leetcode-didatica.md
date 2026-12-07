---
aliases: [Trilha de LeetCode, Plano didático de LeetCode, Módulos de LeetCode, LeetCode learning path]
tags: [carreira/entrevistas, estudos/programacao]
tipo: referencia
tema: treino
status: em-uso
criado: 2026-12-02
origem: Padrão de módulo de estudo (no Vault), aplicado ao LeetCode; técnicas do [[guia-tecnicas-leetcode]]; perfil lido no Vault (Tipos de Dia, AuDHD, Atenção em túnel, Cronotipo matutino, Pomodoro Curto 15-5, Sensibilidade à rejeição)
---
# 🧱 Trilha Didática de LeetCode

> [!tldr] Em uma linha
> 15 módulos, um por técnica, no Padrão de módulo de estudo (no Vault): cada módulo ensina a técnica e **quando usá-la**, mira o que mais cai em teste técnico e mede quanto evoluí.

A trilha é como **autoescola antes do exame**: aula, direção com o instrutor do lado e só depois a baliza. A forma (apresentação, distribuição das questões, condução da IA e barra de progresso) vem do Padrão de módulo de estudo (no Vault). Esta nota fixa só o que o padrão deixa para cada estudo: o esqueleto da sessão, o número de questões e os cenários fixos ([[geral-decisao-2026-12-02-padrao-didatico]]).

---

## Módulos
| Fase | Módulos | Nota |
|---|---|---|
| Fundamentos (etapa 2) | M1 Hash Map · M2 Dois ponteiros · M3 Pilha · M4 Busca binária · M5 Listas ligadas | [[trilha-leetcode-fundamentos]] |
| Transição (etapa 3) | M6 Sliding window · M7 Prefix sum · M8 Intervalos · M9 Greedy | [[trilha-leetcode-transicao]] |
| Intermediário (etapa 4) | M10 BFS · M11 DFS · M12 Heap · M13 Pilha monotônica · M14 Backtracking · M15 DP 1D | [[trilha-leetcode-intermediario]] |

A ordem segue a dependência do guia e a frequência em entrevista: Hash Map, dois ponteiros, sliding window, árvores (BFS/DFS) e DP são os temas que mais caem.

## Esqueleto da sessão (definido por este estudo)
O módulo não tem horário: começo, continuo ou paro quando quiser, e a sessão seguinte retoma do "Onde parei". A ordem é a da trilha; os blocos da minha rotina ficam no [[geral-contexto]] só como informação ([[geral-decisao-2026-12-07-horario-flexivel]]). Pausas pelo Pomodoro Curto 15-5 (no Vault).

1. **Abertura (3 min):** resumo do módulo anterior em 3 linhas, 1 pergunta-relâmpago de reconhecimento ("neste enunciado, qual técnica e por quê?") e a lista dos pregos do módulo.
2. **Aula da técnica (o martelo):** abre com "técnica × problema" e, no M1, com a nota de como ler o custo. Cada item do "Aprendo" traz história, analogia, o que é, para que serve, exemplo com código (explicação em cima e custo em cada linha), erros comuns e **Como cai no teste**. Os exemplos são próprios: nenhum problema dos pregos entra na aula ([[geral-decisao-2026-12-07-custo-por-linha]]). A aula fecha com um **exercício de fixação** sobre os itens ensinados (sem nota).
3. **Pregos, um de cada vez:** para cada tipo de problema, uma **mini-aula** curta (sinal no enunciado, o que guardar, pegadinha e pseudocódigo explicativo de uma variante parecida), um **exercício de fixação** sobre a mini-aula (sem nota) e só então a **questão** daquele prego ([[geral-decisao-2026-12-07-pregos]]).
   - **1º prego (guiado):** juntos; a IA pensa em voz alta pela ficha de raciocínio.
   - **Demais pregos:** antes de codar, eu digo a **ficha curta** (sinal no enunciado, força bruta e complexidade, gargalo, técnica e pré-requisito). Escrevo, submeto no LeetCode e colo código e resultado. A IA corrige explicando o porquê; dicas em degraus (1 técnica, 2 estado a guardar, 3 esqueleto).
4. **Pergunta de entrevista:** a conceitual do módulo, com a minha resposta falada de 60 a 90 s.
5. **Fechamento (3 min):** linhas do [[geral-plano-registro]], quais "Perguntas que mais caem" já respondo sozinho e o próximo módulo, para o "Onde parei".

Ordem do módulo:
```
Aula da técnica → exercício de fixação
Prego 1: mini-aula → exercício de fixação → questão Ox.1 (guiada)
Prego 2…N: mini-aula → exercício de fixação → questão Ox.n
Pergunta de entrevista → fechamento
```

## Número de questões (definido por este estudo)
**Uma por prego:** `Ox.1` a `Ox.N`, na ordem da nota da fase. O número de questões é o número de pregos do módulo: hoje, 6 em todos, menos o M9, que tem 5; prego além do 5º entra como etapa nova do módulo. Não há checagem nem bônus à parte; extras só se eu pedir ([[geral-decisao-2026-12-07-pregos]]).

## Cenários fixos (reaproveitados em todas as aulas)
| Cenário | Dado de exemplo | Serve para |
|---|---|---|
| 🧾 Extrato | `[3, -1, 4, 1, 5, -9, 2, 6]` (valores do dia) | hash map, ponteiros, janela, prefix sum, greedy, DP |
| 📜 Log de acessos | `"abcabcbb"` (usuários na ordem de chegada) | hash map, janela, pilha |
| 🗺️ Mapa da cidade | grade 4×4 de `1` (terra) e `0` (água) | BFS, DFS, backtracking |

O mesmo cenário resolvido por técnicas diferentes mostra a troca de custo sem encher a cabeça.

## Ficha de raciocínio
1. Sinal no enunciado. 2. Força bruta e complexidade. 3. Gargalo. 4. Técnica e pré-requisito conferido. 5. Por que as vizinhas não servem. 6. ⚡ Complexidade final, casos de borda e trade-off.
Todo prego começa pela ficha curta (1 a 4); técnica ou prego mais complexo pede mais passos, até a completa ([[geral-decisao-2026-12-07-pregos]]).

> [!tip] Quando abrir esta nota
> No começo de cada sessão, para ver o esqueleto e o módulo da vez.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** A forma é a do Padrão de módulo de estudo (no Vault); aqui ficam esqueleto, uma questão por prego e cenários fixos.
* **Ponto 2:** A ficha curta vem antes do código: sinal, força bruta, gargalo, técnica.
* **Ponto 3:** Todo módulo fecha dizendo quais perguntas de entrevista já sei responder.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Relacionadas: [[instrucoes-do-coach-leetcode]], [[geral-plano-registro]], [[geral-plano]], [[guia-tecnicas-leetcode]]
- Próxima: [[trilha-leetcode-fundamentos]]
