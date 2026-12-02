---
tipo: entrada
status: em-uso
criado: 2026-12-02
origem: guia colado pelo humano na sessão de 2026-12-02
---
# Fase 2: Transição

## 6. Sliding Window (janela deslizante)

**Descrição do algoritmo**
- Mantém uma janela contínua sobre o array ou string.
- `r` expande a janela e atualiza o estado (soma, contagem, mapa). Enquanto a janela está inválida, `l` avança para encolher. Registre o melhor resultado a cada passo.
- Existem duas versões: tamanho fixo (mais simples) e tamanho variável (mais comum).
- Complexidade: O(n) tempo, pois cada elemento entra e sai uma vez.

**Condições para usar**
- O trecho deve ser **contíguo**.
- A validade da janela deve ser **monotônica**: encolher pela esquerda ajuda a restaurá-la.
- Em problemas de soma "≥ alvo", os números devem ser **não negativos**. Com negativos, use prefix sum.

**Cenários de uso**
- Maior ou menor substring/subarray com condição
- "Sem caracteres repetidos"
- "No máximo K distintos"
- Praticar: Maximum Average Subarray I, Longest Substring Without Repeating Characters, Minimum Size Subarray Sum.

```python
def length_of_longest_substring(s):
    last, l, best = {}, 0, 0
    for r, c in enumerate(s):
        if c in last and last[c] >= l:   # repetiu dentro da janela
            l = last[c] + 1              # encolhe
        last[c] = r
        best = max(best, r - l + 1)
    return best
```

---

## 7. Prefix Sum + Hash Map

**Descrição do algoritmo**
- Acumule somas parciais: `soma(i..j) = prefixo[j] - prefixo[i-1]`.
- Ao percorrer, pergunte: "já vi um prefixo igual a `s - k`?". Se sim, existe um subarray terminando aqui com soma `k`.
- Guarde a frequência dos prefixos num hash map, começando com `{0: 1}`.
- Complexidade: O(n) tempo, O(n) espaço.

**Condições para usar**
- O trecho deve ser **contíguo**.
- A operação deve ser **inversível** (soma, XOR). Não serve para máximo/mínimo.
- O array deve ser essencialmente estático.
- Funciona com números **negativos**, ao contrário do sliding window.

**Cenários de uso**
- "Soma de subarray igual a K"
- Muitas consultas de soma em intervalos
- Arrays com negativos
- Praticar: Running Sum of 1d Array, Range Sum Query, Subarray Sum Equals K, Product of Array Except Self.

```python
def subarray_sum(nums, k):
    count, s, freq = 0, 0, {0: 1}
    for x in nums:
        s += x
        count += freq.get(s - k, 0)      # quantos prefixos formam soma k?
        freq[s] = freq.get(s, 0) + 1
    return count
```

---

## 8. Ordenação + Intervalos

**Descrição do algoritmo**
- Ordene os intervalos pelo **início**. Depois só é preciso comparar com o último intervalo do resultado.
- Se o próximo começa antes de o último terminar, há sobreposição: estenda o fim com `max`. Senão, adicione como novo intervalo.
- Complexidade: O(n log n), dominado pela ordenação.

**Condições para usar**
- Cada intervalo tem a forma `[início, fim]`.
- Você pode reordenar os dados. Se precisar das posições originais, guarde o índice junto.
- Defina se intervalos que só se tocam na borda (`[1,2]` e `[2,3]`) contam como sobrepostos.

**Cenários de uso**
- Mesclar intervalos
- Contar reuniões simultâneas
- Menor número de remoções para eliminar sobreposição
- Praticar: Merge Intervals, Insert Interval, Non-overlapping Intervals, Meeting Rooms.

```python
def merge(intervals):
    intervals.sort()
    res = [intervals[0]]
    for s, e in intervals[1:]:
        if s <= res[-1][1]:                       # sobrepõe
            res[-1][1] = max(res[-1][1], e)
        else:
            res.append([s, e])
    return res
```

---

## 9. Greedy (guloso)

**Descrição do algoritmo**
- A cada passo, toma a melhor decisão local sem voltar atrás.
- Identifique a informação mínima a guardar (ex.: alcance máximo até agora) e atualize-a numa passada.
- Teste a ideia com um contraexemplo. Se achar um, greedy não serve.
- Complexidade: geralmente O(n) ou O(n log n), quando precisa ordenar antes.

**Condições para usar**
- **Escolha gulosa segura:** a melhor decisão local nunca compromete o ótimo global.
- **Subestrutura ótima:** depois da escolha, sobra um problema menor do mesmo tipo.
- Decisões irreversíveis são aceitáveis.
- Se houver contraexemplo, mude para DP.

**Cenários de uso**
- "Consegue chegar ao fim?"
- "Menor número de..." onde a decisão passo a passo parece funcionar
- Praticar: Best Time to Buy and Sell Stock, Jump Game, Assign Cookies, Gas Station.

```python
def can_jump(nums):
    far = 0                          # alcance máximo até agora
    for i, x in enumerate(nums):
        if i > far:                  # não dá para chegar aqui
            return False
        far = max(far, i + x)
    return True
```

### 🔗 Conexões
- Índice: [[guia-tecnicas-leetcode]]
- Projeto: [[geral-contexto]]
