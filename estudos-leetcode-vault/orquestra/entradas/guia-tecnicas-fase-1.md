---
tipo: entrada
status: em-uso
criado: 2026-12-02
origem: guia colado pelo humano na sessão de 2026-12-02
---
# Fase 1: Fundamentos

## 1. Hash Map / Hash Set

**Descrição do algoritmo**
- Troca uma busca lenta O(n) por uma consulta O(1), guardando o que já foi visto.
- Percorra os dados uma vez. Para cada elemento, consulte o mapa antes de inserir o atual.
- A chave costuma ser o valor, o complemento ou o caractere. O valor guardado costuma ser o índice ou a contagem.
- Complexidade: O(n) tempo, O(n) espaço.

**Condições para usar**
- Os elementos precisam ser hasheáveis. Em Python, converta listas para tupla ou string.
- Deve ser possível gastar memória extra.
- Não exige array ordenado.

**Cenários de uso**
- "Existe duplicata?"
- "Dois números que somam X"
- "Conte a frequência de..."
- "São anagramas?"
- Praticar: Two Sum, Contains Duplicate, Valid Anagram, Group Anagrams.

```python
def two_sum(nums, target):
    seen = {}                      # valor -> índice
    for i, x in enumerate(nums):
        if target - x in seen:     # o complemento já apareceu?
            return [seen[target - x], i]
        seen[x] = i
```

---

## 2. Dois ponteiros (pontas opostas)

**Descrição do algoritmo**
- Um ponteiro `l` no início e outro `r` no fim, andando em direção ao centro.
- A cada passo, avalie a condição e mova um dos ponteiros, descartando possibilidades em vez de testar todos os pares.
- Complexidade: O(n) tempo, O(1) espaço.

**Condições para usar**
- Para soma de pares, o array precisa estar **ordenado**.
- Para simetria (palíndromo, inverter), a ordenação não é necessária.
- Precisa de acesso por índice (array ou string, não lista ligada).

**Cenários de uso**
- Palíndromo
- Par que soma X em array ordenado
- Inverter no lugar
- Restrição de O(1) de espaço extra
- Praticar: Valid Palindrome, Two Sum II, Container With Most Water, Move Zeroes.

```python
def is_palindrome(s):
    s = [c.lower() for c in s if c.isalnum()]
    l, r = 0, len(s) - 1
    while l < r:
        if s[l] != s[r]:
            return False
        l += 1
        r -= 1
    return True
```

---

## 3. Pilha (Stack)

**Descrição do algoritmo**
- Estrutura LIFO: o último a entrar é o primeiro a sair.
- Empilhe o que está "aberto" ou pendente. Ao encontrar o que resolve a pendência, desempilhe e verifique.
- No final, a pilha vazia indica que nada ficou pendente.
- Complexidade: O(n) tempo, O(n) espaço.

**Condições para usar**
- O elemento **mais recente** deve ser resolvido primeiro.
- A ordem importa (aninhamento, desfazer, expressões).
- Se o mais antigo é que deve ser resolvido primeiro, o caso é de fila.

**Cenários de uso**
- Parênteses balanceados
- Desfazer a última operação
- Expressões aninhadas (`3[a2[c]]`)
- Avaliar expressões
- Praticar: Valid Parentheses, Min Stack, Evaluate Reverse Polish Notation.

```python
def is_valid(s):
    pairs = {')': '(', ']': '[', '}': '{'}
    st = []
    for c in s:
        if c in pairs:
            if not st or st.pop() != pairs[c]:
                return False
        else:
            st.append(c)
    return not st
```

---

## 4. Busca binária

**Descrição do algoritmo**
- A cada passo, descarta metade do espaço de busca.
- Defina `l` e `r`, calcule o meio `m` e teste. Se `m` é pequeno demais, `l = m + 1`. Se é grande demais, `r = m - 1`.
- Também funciona **na resposta**: você busca num intervalo de respostas possíveis, não num array.
- Complexidade: O(log n) tempo, O(1) espaço.

**Condições para usar**
- **Clássica:** array ordenado com acesso por índice.
- **Na resposta:** espaço monotônico (`F F F V V V`), com limites inferior e superior definidos e um teste barato de "esse valor funciona?".
- Se o array não está ordenado e você busca só uma vez, a busca linear O(n) compensa mais.

**Cenários de uso**
- Buscar um valor em array ordenado
- "Menor valor que satisfaz uma condição"
- O enunciado pede O(log n)
- Praticar: Binary Search, Search Insert Position, First Bad Version, Koko Eating Bananas.

```python
def search(nums, target):
    l, r = 0, len(nums) - 1
    while l <= r:
        m = (l + r) // 2
        if nums[m] == target:
            return m
        if nums[m] < target:
            l = m + 1
        else:
            r = m - 1
    return -1
```

---

## 5. Listas ligadas: reversão e Fast & Slow

**Descrição do algoritmo**
- **Reversão:** guarde o próximo nó, aponte o atual para trás e avance os dois ponteiros.
- **Fast & Slow:** `slow` anda 1 nó e `fast` anda 2. Se houver ciclo, eles se encontram. Se `fast` chega ao fim, `slow` está no meio.
- Complexidade: O(n) tempo, O(1) espaço.

**Condições para usar**
- Estrutura de nós com `node.next`, sem acesso por índice.
- Não exige ordenação.
- Cuidado com `None` e lista vazia. Cheque `fast.next` antes de `fast.next.next`.

**Cenários de uso**
- Inverter uma lista
- Detectar ciclo
- Achar o meio
- N-ésimo nó do fim
- Praticar: Reverse Linked List, Linked List Cycle, Middle of the Linked List, Merge Two Sorted Lists.

```python
def reverse_list(head):
    prev = None
    while head:
        nxt = head.next      # guarda o próximo
        head.next = prev     # inverte a seta
        prev = head          # avança prev
        head = nxt            # avança head
    return prev

def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
        if slow is fast:
            return True
    return False
```

### 🔗 Conexões
- Índice: [[guia-tecnicas-leetcode]]
- Projeto: [[geral-contexto]]
