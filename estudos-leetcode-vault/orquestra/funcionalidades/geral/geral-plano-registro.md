---
tipo: plano
funcionalidade: geral
status: aprovado
criado: 2026-12-02
aliases: [Registro da trilha de LeetCode, Desempenho em LeetCode, Score de LeetCode, LeetCode performance log]
---
# 📝 Registro de desempenho da trilha de LeetCode

> [!tldr] Em uma linha
> Onde cada questão da [[trilha-leetcode-didatica]] fica registrada, no formato do Registro e score de estudo (no Vault), e a régua que um agente avaliador usa para medir a minha evolução e escolher o próximo reforço. O score mede aprendizado, não aprovação.

## Como registrar (a IA de treino entrega, o orquestrador grava)
Uma linha por questão, no fechamento da sessão. Nada é apagado: refazer gera linha nova.

| Campo | O que vai |
|---|---|
| Data | AAAA-MM-DD e hora de início |
| Item | código da questão do prego (`O1.2`) ou da extra (`X1.2`) |
| Técnica | `certa` ou `errada`, dita na ficha antes de codar |
| Autonomia | código da tabela abaixo |
| Tentativas | quantas submissões até o Accepted |
| Tempo | minutos, só para ver a evolução |
| Erros | códigos do catálogo, separados por vírgula |
| Nota da IA | uma frase: o que ficou bom e o que faltou |

### Autonomia
| Código | Significa | Pontos |
|---|---|---|
| A | certo sozinho na primeira submissão | 4 |
| B | certo sozinho, depois de rodar e corrigir | 3 |
| C | certo com dica de degrau 1 ou 2 (técnica, pré-requisito ou estado) | 2 |
| D | certo com dica de degrau 3 (esqueleto) | 1 |
| E | precisou da solução (depois refaz uma variante) | 0 |
| P | pulada: simples demais ou fora de hora; conta como feita no progresso | fora do score |

### Catálogo de erros
`TECNICA` técnica errada para o sinal · `PREREQ` pré-requisito não conferido (ordenado, contíguo, negativos) · `BRUTA` pulou a força bruta e o gargalo · `ESTADO` guardou a informação errada (mapa, pilha, dp) · `BORDA` caso de borda (vazio, um elemento, duplicata, `None`) · `INDICE` limite errado ou off-by-one · `COMPLEX` solução certa mas não ótima, ou complexidade mal dita · `SINTAXE` erro de Python · `COND` condição do enunciado ignorada.

## Protocolo do agente avaliador
O agente lê só esta nota e a [[trilha-leetcode-didatica]]. Ele não conversa com o humano.

1. **Score do módulo (0 a 100):** soma dos pontos ÷ (4 × itens) × 100, contando só a **última** tentativa de cada item. Todos os pregos pesam igual. Itens `P` e extras ficam fora; módulo só com `P` fica sem score.
2. **Evolução:** para cada item refeito, a diferença de pontos entre a primeira e a última tentativa.
3. **Score geral:** média dos módulos, ponderada pelo número de itens.
4. **Erro recorrente:** código em 3 ou mais itens, em qualquer módulo.
5. **Faixa e tratativa:**

| Score do módulo | Faixa | Tratativa |
|---|---|---|
| < 50 | Reforço | nova aula por outro ângulo e problemas-variantes antes de seguir |
| 50 a 74 | Consolidação | seguir, mas fechar as 2 próximas sessões com 1 variante dos itens C, D ou E, sempre depois da aula |
| 75 a 89 | Pronto, confirmado quando um item volta em outro dia com A ou B | seguir; a técnica entra nos lotes de reconhecimento (etapa 5) |
| ≥ 90 | Domínio | seguir; a técnica só volta como pergunta-relâmpago |

Erro recorrente vira uma **mini-aula de 5 min** com 3 variantes na sessão seguinte. `TECNICA` recorrente também vai para a próxima revisão.

6. **Saída:** tabela (módulo, score, faixa), score geral, erros recorrentes e tratativa. O orquestrador grava em "Histórico de scores" e põe a tratativa no "Onde parei" do diário.

**Quando o agente roda:** a cada 3 módulos (depois de M3, M6, M9, M12 e M15) e sempre que o humano pedir.

## Registro
| Data | Item | Técnica | Autonomia | Tentativas | Tempo | Erros | Nota da IA |
|---|---|---|---|---|---|---|---|

## Histórico de scores
| Data | Agente | Score geral | Módulos | Erros recorrentes | Tratativa |
|---|---|---|---|---|---|

### 🔗 Conexões
- Plano: [[geral-plano]]
- Trilha: [[trilha-leetcode-didatica]]
- Decisão: [[geral-decisao-2026-12-02-padrao-didatico]], [[geral-decisao-2026-12-29-novo-padrao-de-estudo]], [[geral-decisao-2026-12-30-pare-metas-e-rodape]]
- Projeto: [[geral-contexto]]
