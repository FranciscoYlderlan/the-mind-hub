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
Um módulo cabe num dia A, em blocos do Pomodoro Curto 15-5 (no Vault): aula e prática guiada no bloco de teoria (08:00–09:30), prática e checagem no de prática/código (10:00–11:30). O bloco leve do dia B é só revisão.

1. **Abertura (3 min):** resumo do módulo anterior em 3 linhas, 1 pergunta-relâmpago de reconhecimento ("neste enunciado, qual técnica e por quê?") e a lista das questões do módulo.
2. **Aula (1º bloco):** cada item do "Aprendo" com analogia, o que é, para que serve, molde de código, um exemplo resolvido num **cenário fixo**, erros comuns e **Como cai no teste**.
3. **Prática guiada (Ox.1):** juntos; a IA pensa em voz alta pela ficha de raciocínio.
4. **Prática (Ox.2 a Ox.4):** antes de codar, eu digo a **ficha curta** (sinal no enunciado, força bruta e complexidade, gargalo, técnica e pré-requisito). Escrevo, submeto no LeetCode e colo código e resultado. A IA corrige explicando o porquê; dicas em degraus (1 técnica, 2 estado a guardar, 3 esqueleto).
5. **Pergunta de entrevista:** a conceitual do módulo, com a minha resposta falada de 60 a 90 s.
6. **Checagem (Cx):** um problema com a ficha completa. Depois, a bônus, se eu quiser.
7. **Fechamento (3 min):** linhas do [[geral-plano-registro]], quais "Perguntas que mais caem" já respondo sozinho e o próximo módulo, para o "Onde parei".

## Número de questões (definido por este estudo)
**5 por módulo:** 4 operações (`Ox.1` a `Ox.4`) e a checagem (`Cx`), que juntas cobrem todo o "Aprendo". Mais 1 **bônus** (`Ox.B`) sem conteúdo novo, e extras só se eu pedir.

## Cenários fixos (reaproveitados em todas as aulas)
| Cenário | Dado de brinquedo | Serve para |
|---|---|---|
| 🧾 Extrato | `[3, -1, 4, 1, 5, -9, 2, 6]` (valores do dia) | hash map, ponteiros, janela, prefix sum, greedy, DP |
| 📜 Log de acessos | `"abcabcbb"` (usuários na ordem de chegada) | hash map, janela, pilha |
| 🗺️ Mapa da cidade | grade 4×4 de `1` (terra) e `0` (água) | BFS, DFS, backtracking |

O mesmo cenário resolvido por técnicas diferentes mostra a troca de custo sem encher a cabeça.

## Ficha de raciocínio
1. Sinal no enunciado. 2. Força bruta e complexidade. 3. Gargalo. 4. Técnica e pré-requisito conferido. 5. Por que as vizinhas não servem. 6. ⚡ Complexidade final, casos de borda e trade-off.
Na prática, a ficha curta (1 a 4); na checagem, a completa.

> [!tip] Quando abrir esta nota
> No começo de cada sessão, para ver o esqueleto e o módulo da vez.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** A forma é a do Padrão de módulo de estudo (no Vault); aqui ficam esqueleto, 5 questões e cenários fixos.
* **Ponto 2:** A ficha curta vem antes do código: sinal, força bruta, gargalo, técnica.
* **Ponto 3:** Todo módulo fecha dizendo quais perguntas de entrevista já sei responder.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Relacionadas: [[instrucoes-do-coach-leetcode]], [[geral-plano-registro]], [[geral-plano]], [[guia-tecnicas-leetcode]]
- Próxima: [[trilha-leetcode-fundamentos]]
