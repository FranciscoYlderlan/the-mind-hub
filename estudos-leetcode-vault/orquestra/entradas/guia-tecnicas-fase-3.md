---
tipo: entrada
status: em-uso
criado: 2026-12-02
origem: guia colado pelo humano na sessão de 2026-12-02
---
# Fase 3: Intermediário

## 10. BFS (busca em largura)

**Descrição do algoritmo**
- Explora nível por nível usando uma **fila**.
- Enfileire o ponto de partida (marcando como visitado). Enquanto a fila não estiver vazia, retire um nó e enfileire os vizinhos não visitados.
- Para separar por nível, processe `len(fila)` elementos por rodada.
- Complexidade: O(V + E), ou O(n) em árvores.

**Condições para usar**
- Existe uma estrutura de vizinhança (árvore, grafo, matriz).
- Para **menor caminho**, as arestas devem ter o mesmo peso. Com pesos diferentes, use Dijkstra.
- Em grafos com ciclos, é obrigatório um conjunto de **visitados**.
- Use `deque`, porque `list.pop(0)` é O(n).

**Cenários de uso**
- Percurso por níveis em árvore
- Menor número de passos em grafo ou matriz
- Propagação em ondas (laranjas apodrecendo)
- Praticar: Level Order Traversal, Right Side View, Rotting Oranges, Word Ladder.

```python
from collections import deque

def level_order(root):
    if not root:
        return []
    res, q = [], deque([root])
    while q:
        res.append([n.val for n in q])       # valores do nível atual
        for _ in range(len(q)):
            n = q.popleft()
            if n.left:
                q.append(n.left)
            if n.right:
                q.append(n.right)
    return res
```

---

## 11. DFS (busca em profundidade)

**Descrição do algoritmo**
- Vai o mais fundo possível por um caminho antes de voltar, usando recursão ou pilha.
- Modelo mental: (1) defina o caso base, (2) faça o que for preciso no nó atual, (3) chame para filhos/vizinhos e combine os resultados. Confie que a recursão resolve o subproblema.
- Complexidade: O(V + E) tempo, O(altura) de espaço pela pilha de recursão.

**Condições para usar**
- Estrutura navegável (árvore, grafo, matriz).
- Profundidade de recursão razoável. O limite padrão do Python é cerca de 1000; para entradas maiores, use pilha explícita.
- Em grafos e matrizes, controle os **visitados**.
- Não serve para menor caminho em grafo sem peso (use BFS).

**Cenários de uso**
- Árvores: altura, caminho, simetria, validação
- Matrizes: ilhas, regiões conexas, flood fill
- "Existe caminho de A até B?"
- Praticar: Maximum Depth of Binary Tree, Invert Binary Tree, Path Sum, Number of Islands, Validate BST.

```python
def num_islands(grid):
    def dfs(i, j):
        if not (0 <= i < len(grid) and 0 <= j < len(grid[0])) or grid[i][j] != '1':
            return
        grid[i][j] = '0'                     # marca como visitado
        for di, dj in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            dfs(i + di, j + dj)

    count = 0
    for i in range(len(grid)):
        for j in range(len(grid[0])):
            if grid[i][j] == '1':
                dfs(i, j)
                count += 1
    return count
```

---

## 12. Heap (fila de prioridade)

**Descrição do algoritmo**
- Dá acesso ao menor (ou maior) elemento em O(1), com inserção e remoção em O(log n).
- Para "K maiores", mantenha um **min-heap de tamanho K**: se passar de K, remova o menor. Sobram os K maiores.
- Em Python, `heapq` só oferece min-heap. Para max-heap, use valores negativos.
- Complexidade: O(n log k).

**Condições para usar**
- Os elementos devem ser comparáveis.
- Você só precisa do **extremo** ou do top K, não da ordenação completa.
- Compensa quando K é bem menor que n, ou quando os dados chegam em fluxo.
- Se precisa da lista inteira ordenada, use `sort`.

**Cenários de uso**
- K-ésimo maior ou menor
- Top K mais frequentes
- Mesclar K listas ordenadas
- Praticar: Kth Largest Element in an Array, Top K Frequent Elements, Last Stone Weight, K Closest Points to Origin.

```python
import heapq
from collections import Counter

def top_k_frequent(nums, k):
    count = Counter(nums)
    return heapq.nlargest(k, count, key=count.get)
```

---

## 13. Pilha monotônica

**Descrição do algoritmo**
- Uma pilha mantida sempre crescente ou decrescente, guardando **índices** de elementos ainda sem resposta.
- Ao chegar um elemento que quebra a ordem, desempilhe enquanto a condição valer e registre a resposta de cada elemento removido. Depois empilhe o atual.
- Complexidade: O(n). Cada elemento entra e sai uma vez, então o `while` interno não vira O(n²).

**Condições para usar**
- A pergunta é "para cada elemento, qual o **próximo/anterior maior/menor**".
- Você precisa da **posição**, não só do valor. Por isso guarde índices.
- Decida a direção da monotonia a partir da pergunta.

**Cenários de uso**
- Próximo elemento maior
- Dias até uma temperatura mais alta
- Maior retângulo em histograma
- Praticar: Next Greater Element I, Daily Temperatures, Online Stock Span, Largest Rectangle in Histogram.

```python
def daily_temperatures(t):
    res, st = [0] * len(t), []               # st guarda índices
    for i, x in enumerate(t):
        while st and t[st[-1]] < x:
            j = st.pop()
            res[j] = i - j                   # dias até esquentar
        st.append(i)
    return res
```

---

## 14. Backtracking

**Descrição do algoritmo**
- Constrói a solução passo a passo. Quando um caminho termina ou não serve, **desfaz** a última escolha e tenta outra. É DFS sobre uma árvore de decisões.
- Molde de três passos: **escolher** (adicione ao caminho), **explorar** (recursão) e **desfazer** (`pop`).
- Salve uma **cópia** do caminho ao encontrar uma solução completa e pode cedo os caminhos inválidos.
- Complexidade: exponencial (O(2ⁿ) para subconjuntos, O(n!) para permutações).

**Condições para usar**
- O problema pede **todas** as soluções, ou a existência de uma com restrições complexas.
- O espaço é pequeno (em geral n ≤ 15 a 20).
- As decisões são discretas e reversíveis.
- Se só precisa do melhor valor e há subproblemas repetidos, DP é melhor.

**Cenários de uso**
- Gerar subconjuntos, permutações e combinações
- Combinações de letras de telefone
- Gerar parênteses válidos
- Praticar: Subsets, Permutations, Combination Sum, Letter Combinations of a Phone Number, Generate Parentheses.

```python
def subsets(nums):
    res = []
    def bt(start, path):
        res.append(path[:])                  # salva uma cópia
        for i in range(start, len(nums)):
            path.append(nums[i])             # escolhe
            bt(i + 1, path)                  # explora
            path.pop()                       # desfaz
    bt(0, [])
    return res
```

---

## 15. Programação Dinâmica (DP 1D)

**Descrição do algoritmo**
- Recursão com memória: resolve cada subproblema uma vez e reaproveita o resultado.
- Roteiro: (1) defina o **estado** (o que `dp[i]` significa), (2) escreva a **transição**, (3) defina os **casos base**, (4) preencha na ordem certa e (5) otimize o espaço se só usar os últimos valores.
- Caminho de aprendizado: comece com recursão + memoização e depois converta para bottom-up.
- Complexidade: geralmente O(n) tempo, O(n) ou O(1) espaço.

**Condições para usar**
- **Subestrutura ótima:** a resposta de n é construída a partir de respostas menores.
- **Subproblemas sobrepostos:** os mesmos subproblemas se repetem.
- O estado é descrito por poucos parâmetros (um índice, no caso 1D).
- O número de estados é viável (até cerca de 10⁵ ou 10⁶).
- Se uma escolha local sempre basta, greedy é mais simples.

**Cenários de uso**
- "Máximo, mínimo ou número de formas" com decisões em sequência
- Recursão ingênua que recalcula as mesmas coisas
- Greedy falha em algum contraexemplo
- Praticar: Climbing Stairs, House Robber, Min Cost Climbing Stairs, Coin Change, Longest Increasing Subsequence.

```python
def rob(nums):
    prev = cur = 0
    for x in nums:
        prev, cur = cur, max(cur, prev + x)  # rouba ou pula esta casa
    return cur
```

### 🔗 Conexões
- Índice: [[guia-tecnicas-leetcode]]
- Projeto: [[geral-contexto]]
