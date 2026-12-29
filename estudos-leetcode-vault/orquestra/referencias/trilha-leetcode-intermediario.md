---
aliases: [Intermediário de LeetCode, Módulos M10 a M15, LeetCode intermediate modules]
tags: [carreira/entrevistas, estudos/programacao]
tipo: referencia
tema: treino
status: em-uso
criado: 2026-12-02
origem: [[trilha-leetcode-didatica]] e [[guia-tecnicas-fase-3]], no Padrão de módulo de estudo (no Vault)
---
# 🧱 Trilha de LeetCode: Intermediário (M10 a M15)

> [!tldr] Em uma linha
> Grafos, árvores, heap, pilha monotônica, backtracking e DP: o que mais separa candidato em entrevista de nível pleno.

É a **estrada da autoescola**: tudo o que veio antes, em velocidade. Antes do M10, uma sessão de **reforço de recursão** (caso base, confiar na chamada, pilha de chamadas), porque DFS, backtracking e DP dependem dela. Esqueleto, cenários fixos e ficha: [[trilha-leetcode-didatica]].

---

### M10. BFS
> 🧠 **Analogia:** uma pedra no lago: as ondas se espalham anel por anel.

**Aprendo:** fila com `deque`; marcar visitado ao enfileirar; nível por rodada (`len(fila)`); menor caminho sem peso; várias origens.
**Como cai no teste:** "menor número de passos", "por nível". **Pegadinha:** marcar visitado só ao tirar da fila e repetir nós. **Resposta-modelo:** "BFS acha o menor caminho porque visita por distância". **Derruba:** `list.pop(0)`, que é O(n).
**Perguntas que mais caem:** P10.1 percurso por nível · P10.2 vista lateral · P10.3 propagação de várias origens · P10.4 menor caminho na grade · P10.5 transformar palavra · P10.6 (conceitual) BFS ou DFS? · P10.7 distância até a origem mais próxima
- **O10.1 (guiada)** Liste o organograma da empresa nível por nível. LeetCode: Binary Tree Level Order Traversal. → P10.1
- **O10.2** O que se vê olhando a árvore pela direita? LeetCode: Binary Tree Right Side View. → P10.2
- **O10.3** Em quantos minutos todas as laranjas apodrecem? LeetCode: Rotting Oranges. → P10.3
- **O10.4** Menor caminho no mapa da cidade, em 8 direções. LeetCode: Shortest Path in Binary Matrix. → P10.4
- **O10.5** Menor número de trocas de letra entre duas palavras do dicionário. LeetCode: Word Ladder. → P10.5
- **O10.6** No mapa da cidade, 0 é posto de saúde e 1 é casa. Para cada casa, qual a distância até o posto mais perto, andando em 4 direções? LeetCode: 01 Matrix. → P10.7
- **Entrevista (P10.6):** resposta falada, primeiro em partes e sem relógio.

### M11. DFS
> 🧠 **Analogia:** explorar um labirinto com a mão na parede: vai até o fim e volta.

**Aprendo:** caso base, trabalho no nó, chamar filhos e combinar; visitados em grafo e matriz; limite de recursão do Python e pilha explícita.
**Como cai no teste:** árvores (altura, caminho, validação) e ilhas. **Pegadinha:** validar BST só com o pai, sem os limites. **Resposta-modelo:** "O(V + E) de tempo, O(altura) de espaço pela pilha". **Derruba:** usar DFS para menor caminho sem peso.
**Perguntas que mais caem:** P11.1 altura · P11.2 espelhar · P11.3 caminho com soma · P11.4 contar ilhas · P11.5 validar BST · P11.6 (conceitual) recursão ou pilha explícita? · P11.7 ciclo de dependências
- **O11.1 (guiada)** Quantos níveis tem o organograma? LeetCode: Maximum Depth of Binary Tree. → P11.1
- **O11.2** Espelhe a árvore. LeetCode: Invert Binary Tree. → P11.2
- **O11.3** Existe caminho da raiz a uma folha com soma igual ao alvo? LeetCode: Path Sum. → P11.3
- **O11.4** Quantas ilhas há no mapa da cidade? LeetCode: Number of Islands. → P11.4
- **O11.5** A árvore é uma árvore de busca válida? LeetCode: Validate Binary Search Tree. → P11.5
- **O11.6** Um curso tem disciplinas com pré-requisitos. Dá para cursar todas, ou existe um pré-requisito circular? LeetCode: Course Schedule. → P11.7
- **Entrevista (P11.6):** resposta falada, primeiro em partes e sem relógio.

### M12. Heap
> 🧠 **Analogia:** a fila do pronto-socorro: entra quem é mais urgente, não quem chegou antes.

**Aprendo:** `heapq` é min-heap; negativo para max-heap; min-heap de tamanho K para os K maiores; tuplas como prioridade.
**Como cai no teste:** "K-ésimo", "top K", "mesclar K listas". **Pegadinha:** max-heap de tamanho n em vez de min-heap de tamanho K. **Resposta-modelo:** "O(n log k), melhor que ordenar quando K é pequeno". **Derruba:** ordenar tudo quando só o topo importa.
**Perguntas que mais caem:** P12.1 K-ésimo maior · P12.2 simulação com o maior · P12.3 K mais próximos · P12.4 top K frequentes · P12.5 mesclar K listas · P12.6 (conceitual) heap ou sort? · P12.7 mediana em fluxo
- **O12.1 (guiada)** Qual o K-ésimo maior pedido do dia? LeetCode: Kth Largest Element in an Array. → P12.1
- **O12.2** Esmague as duas pedras mais pesadas até sobrar uma. LeetCode: Last Stone Weight. → P12.2
- **O12.3** Os K entregadores mais perto da loja. LeetCode: K Closest Points to Origin. → P12.3
- **O12.4** Os K produtos mais vendidos, agora com heap. LeetCode: Top K Frequent Elements. → P12.4
- **O12.5** Junte K filas ordenadas numa só. LeetCode: Merge k Sorted Lists. → P12.5
- **O12.6** Os tempos de entrega chegam um a um. A qualquer momento, o painel deve mostrar a mediana dos tempos até agora. LeetCode: Find Median from Data Stream. → P12.7
- **Entrevista (P12.6):** resposta falada, primeiro em partes e sem relógio.

### M13. Pilha monotônica
> 🧠 **Analogia:** a fila do show por altura: quando chega alguém mais alto, os mais baixos à frente dele descobrem quem os tapa.

**Aprendo:** guardar índices sem resposta; desempilhar enquanto quebra a ordem; escolher crescente ou decrescente pela pergunta; por que é O(n).
**Como cai no teste:** "próximo maior ou menor", "dias até". **Pegadinha:** guardar valores em vez de índices. **Resposta-modelo:** "cada índice entra e sai uma vez, então o laço interno não vira O(n²)". **Derruba:** laço duplo O(n²).
**Perguntas que mais caem:** P13.1 dias até esquentar · P13.2 próximo maior · P13.3 sequência de alta · P13.4 próximo maior circular · P13.5 maior retângulo · P13.6 (conceitual) crescente ou decrescente? · P13.7 menor número removendo K dígitos
- **O13.1 (guiada)** Quantos dias até uma temperatura mais alta? LeetCode: Daily Temperatures. → P13.1
- **O13.2** Para cada preço de uma lista, o próximo maior noutra. LeetCode: Next Greater Element I. → P13.2
- **O13.3** Há quantos dias seguidos o preço da ação está ≤ hoje? LeetCode: Online Stock Span. → P13.3
- **O13.4** Próximo maior num array circular. LeetCode: Next Greater Element II. → P13.4
- **O13.5** Maior retângulo num histograma de vendas. LeetCode: Largest Rectangle in Histogram. → P13.5
- **O13.6** Um código promocional é um número em texto. Removendo exatamente K dígitos, qual o menor número que sobra? LeetCode: Remove K Digits. → P13.7
- **Entrevista (P13.6):** resposta falada, primeiro em partes e sem relógio.

### M14. Backtracking
> 🧠 **Analogia:** provar combinações de roupa: veste, olha, tira a última peça e tenta outra.

**Aprendo:** escolher, explorar, desfazer; salvar **cópia** do caminho; podar cedo; `start` para não repetir combinação; duplicatas com ordenação.
**Como cai no teste:** "todas as combinações / permutações / subconjuntos". **Pegadinha:** salvar a referência do caminho em vez da cópia. **Resposta-modelo:** "exponencial por natureza; a poda reduz a prática". **Derruba:** não saber dizer a complexidade (2ⁿ, n!).
**Perguntas que mais caem:** P14.1 subconjuntos · P14.2 permutações · P14.3 combinações que somam alvo · P14.4 combinações de teclado · P14.5 parênteses válidos · P14.6 (conceitual) backtracking ou DP? · P14.7 buscar palavra na grade
- **O14.1 (guiada)** Todos os combos possíveis de um cardápio. LeetCode: Subsets. → P14.1
- **O14.2** Todas as ordens de entrega. LeetCode: Permutations. → P14.2
- **O14.3** Combinações de notas que somam o valor do saque. LeetCode: Combination Sum. → P14.3
- **O14.4** Palavras possíveis de um número de telefone. LeetCode: Letter Combinations of a Phone Number. → P14.4
- **O14.5** Todas as sequências válidas de N pares de parênteses. LeetCode: Generate Parentheses. → P14.5
- **O14.6** Num caça-palavras, a palavra existe andando por casas vizinhas (4 direções), sem usar a mesma casa duas vezes? LeetCode: Word Search. → P14.7
- **Entrevista (P14.6):** resposta falada, primeiro em partes e sem relógio.

### M15. Programação Dinâmica (DP 1D)
> 🧠 **Analogia:** anotar a conta no caderno para não refazê-la toda vez.

**Aprendo:** estado, transição, casos base, ordem de preenchimento e espaço; memoização antes de bottom-up; subproblemas repetidos pela árvore de recursão.
**Como cai no teste:** "máximo, mínimo ou número de formas" em sequência. **Pegadinha:** estado mal definido ("`dp[i]` significa o quê?"). **Resposta-modelo:** "subestrutura ótima e subproblemas repetidos, então guardo cada resposta". **Derruba:** não conseguir dizer o estado e a transição em voz alta.
**Perguntas que mais caem:** P15.1 formas de subir · P15.2 roubar sem vizinhos · P15.3 custo mínimo · P15.4 troco mínimo · P15.5 maior subsequência crescente · P15.6 (conceitual) greedy ou DP? · P15.7 quebrar texto em palavras
- **O15.1 (guiada)** De quantas formas subir N degraus de 1 ou 2? LeetCode: Climbing Stairs. → P15.1
- **O15.2** Máximo a roubar sem pegar duas casas vizinhas. LeetCode: House Robber. → P15.2
- **O15.3** Custo mínimo para subir pagando cada degrau. LeetCode: Min Cost Climbing Stairs. → P15.3
- **O15.4** Mínimo de moedas para o troco (o greedy do M9 falha). LeetCode: Coin Change. → P15.4
- **O15.5** Maior sequência de preços estritamente crescente. LeetCode: Longest Increasing Subsequence. → P15.5
- **O15.6** Um campo de busca recebe um texto sem espaços. Dá para dividi-lo em palavras do dicionário? LeetCode: Word Break. → P15.7
- **Entrevista (P15.6):** resposta falada, primeiro em partes e sem relógio.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Nota-mãe: [[trilha-leetcode-didatica]]
- Relacionadas: [[guia-tecnicas-fase-3]], [[geral-plano-registro]]
- Anterior: [[trilha-leetcode-transicao]]
