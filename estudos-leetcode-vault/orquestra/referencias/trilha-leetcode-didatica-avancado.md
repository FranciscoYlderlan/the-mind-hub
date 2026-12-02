---
aliases: [Trilha de LeetCode avançada, Módulos M6 a M15, LeetCode advanced modules]
tags: [carreira/entrevistas, estudos/programacao]
tipo: referencia
tema: treino
status: em-uso
criado: 2026-12-02
origem: Continuação da [[trilha-leetcode-didatica]]; técnicas do [[guia-tecnicas-fase-2]] e do [[guia-tecnicas-fase-3]]
---
# 🧱 Trilha Didática de LeetCode: M6 a M15

> [!tldr] Em uma linha
> Os módulos de Transição (M6–M9) e Intermediário (M10–M15), no mesmo esqueleto, regras e formato da [[trilha-leetcode-didatica]].

Mesma autoescola, agora na rua movimentada: as técnicas começam a se parecer, então cada aula gasta tempo extra no **"quando não usar"**.

---

## Transição (etapa 3)

### M6. Sliding Window
**Aprendo:** janela fixa e variável; `r` expande, `l` encolhe enquanto inválida; estado da janela (soma, mapa); validade monotônica. Quando não: soma com negativos → prefix sum (M7).
- **O6.1** Maximum Average Subarray I (guiada, janela fixa).
- **O6.2** Longest Substring Without Repeating Characters.
- **O6.3** Minimum Size Subarray Sum: por que só funciona com não negativos.
- **O6.4** Longest Repeating Character Replacement.
- **Checagem (C6):** Permutation in String.
- **Bônus:** Minimum Window Substring.

### M7. Prefix Sum + Hash Map
**Aprendo:** `soma(i..j) = p[j] - p[i-1]`; "já vi `s - k`?"; começar com `{0: 1}`; operação inversível; prefixo e sufixo. Quando não: máximo/mínimo do trecho → não é inversível.
- **O7.1** Running Sum of 1d Array (guiada).
- **O7.2** Range Sum Query - Immutable.
- **O7.3** Subarray Sum Equals K: por que sliding window falha aqui.
- **O7.4** Product of Array Except Self.
- **Checagem (C7):** Contiguous Array.
- **Bônus:** Subarray Sums Divisible by K.

### M8. Ordenação + Intervalos
**Aprendo:** ordenar pelo início; comparar com o último do resultado; estender com `max`; bordas que se tocam; ordenar pelo fim para remoções. Quando não: precisa das posições originais → guardar o índice.
- **O8.1** Merge Intervals (guiada).
- **O8.2** Insert Interval.
- **O8.3** Non-overlapping Intervals: por que ordenar pelo fim.
- **O8.4** Meeting Rooms.
- **Checagem (C8):** Meeting Rooms II.
- **Bônus:** Minimum Number of Arrows to Burst Balloons.

### M9. Greedy
**Aprendo:** decisão local sem voltar atrás; a informação mínima a guardar; testar com contraexemplo; escolha segura e subestrutura ótima. Quando não: achou contraexemplo → DP (M15).
- **O9.1** Best Time to Buy and Sell Stock (guiada).
- **O9.2** Jump Game.
- **O9.3** Assign Cookies.
- **O9.4** Gas Station: por que um só reinício basta.
- **Checagem (C9):** Jump Game II.
- **Bônus:** Coin Change com moedas [1, 3, 4] e alvo 6: achar o contraexemplo do guloso.

## Intermediário (etapa 4)
Antes do M10: uma sessão de reforço de recursão (caso base, confiar na chamada, pilha de chamadas), pedida pela etapa 4 do [[geral-plano]].

### M10. BFS
**Aprendo:** fila com `deque`; marcar visitado ao enfileirar; nível por rodada (`len(fila)`); menor caminho sem peso; BFS de várias origens. Quando não: arestas com peso → Dijkstra.
- **O10.1** Binary Tree Level Order Traversal (guiada).
- **O10.2** Binary Tree Right Side View.
- **O10.3** Rotting Oranges: várias origens ao mesmo tempo.
- **O10.4** Shortest Path in Binary Matrix.
- **Checagem (C10):** Word Ladder.
- **Bônus:** 01 Matrix.

### M11. DFS
**Aprendo:** caso base, trabalho no nó, chamar filhos e combinar; visitados em grafo e matriz; limite de recursão do Python e pilha explícita. Quando não: menor caminho sem peso → BFS.
- **O11.1** Maximum Depth of Binary Tree (guiada).
- **O11.2** Invert Binary Tree.
- **O11.3** Path Sum.
- **O11.4** Number of Islands.
- **Checagem (C11):** Validate Binary Search Tree.
- **Bônus:** Course Schedule (ciclo com DFS e três estados).

### M12. Heap
**Aprendo:** `heapq` é min-heap; negativo para max-heap; min-heap de tamanho K para os K maiores; tuplas como prioridade. Quando não: precisa da lista toda ordenada → `sort`.
- **O12.1** Kth Largest Element in an Array (guiada).
- **O12.2** Last Stone Weight.
- **O12.3** K Closest Points to Origin.
- **O12.4** Top K Frequent Elements: heap contra baldes (bônus do M1).
- **Checagem (C12):** Merge k Sorted Lists.
- **Bônus:** Find Median from Data Stream.

### M13. Pilha monotônica
**Aprendo:** guardar índices sem resposta; desempilhar enquanto quebra a ordem; escolher crescente ou decrescente pela pergunta; por que é O(n). Quando não: só o valor máximo, sem posição → laço simples.
- **O13.1** Daily Temperatures (guiada).
- **O13.2** Next Greater Element I.
- **O13.3** Online Stock Span.
- **O13.4** Next Greater Element II (array circular).
- **Checagem (C13):** Largest Rectangle in Histogram.
- **Bônus:** Remove K Digits.

### M14. Backtracking
**Aprendo:** escolher, explorar, desfazer; salvar cópia do caminho; podar cedo; `start` para não repetir combinação; duplicatas com ordenação. Quando não: só o melhor valor com subproblemas repetidos → DP.
- **O14.1** Subsets (guiada).
- **O14.2** Permutations.
- **O14.3** Combination Sum.
- **O14.4** Letter Combinations of a Phone Number.
- **Checagem (C14):** Generate Parentheses.
- **Bônus:** Word Search.

### M15. Programação Dinâmica (DP 1D)
**Aprendo:** estado, transição, casos base, ordem de preenchimento e espaço; memoização antes de bottom-up; reconhecer subproblemas repetidos pela árvore de recursão. Quando não: escolha local sempre basta → greedy (M9).
- **O15.1** Climbing Stairs (guiada), da recursão ingênua à memo e ao bottom-up.
- **O15.2** House Robber.
- **O15.3** Min Cost Climbing Stairs.
- **O15.4** Coin Change: por que o greedy do bônus do M9 falha.
- **Checagem (C15):** Longest Increasing Subsequence.
- **Bônus:** Word Break.

> [!tip] Quando abrir esta nota
> Ao chegar ao M6, no começo de cada sessão.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** Nas técnicas parecidas, a aula passa mais tempo no "quando não usar".
* **Ponto 2:** Pares que confundem: M6 × M7, M9 × M15, M10 × M11, M14 × M15.
* **Ponto 3:** Recursão reforçada antes do M10.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Nota-mãe: [[trilha-leetcode-didatica]]
- Relacionadas: [[guia-tecnicas-fase-2]], [[guia-tecnicas-fase-3]], [[geral-plano-registro]]
