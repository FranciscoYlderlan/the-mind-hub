---
tipo: entrada
status: em-uso
criado: 2026-12-02
origem: guia colado pelo humano na sessão de 2026-12-02
---
# Guia completo de técnicas LeetCode

Cada técnica segue o mesmo formato: **descrição do algoritmo**, **condições para usar**, **cenários de uso** e **código**. A ordem é da mais simples para a mais complexa.

- Fase 1, Fundamentos (1–5): [[guia-tecnicas-fase-1]]
- Fase 2, Transição (6–9): [[guia-tecnicas-fase-2]]
- Fase 3, Intermediário (10–15): [[guia-tecnicas-fase-3]]

---

# Tabela de decisão rápida

| Técnica | Sinal no enunciado | Pré-requisito principal | Complexidade típica |
|---|---|---|---|
| Hash Map | "Já vi isso?", contagem, complemento | Elementos hasheáveis | O(n) |
| Dois ponteiros | Par que soma X, palíndromo | Ordenado (soma) ou simétrico | O(n) |
| Pilha | Parênteses, desfazer, aninhamento | Lógica LIFO | O(n) |
| Busca binária | Ordenado, O(log n), "menor valor que..." | Ordenado ou resposta monotônica | O(log n) |
| Lista ligada | Ciclo, meio, inverter | Nós com `next` | O(n) |
| Sliding window | Substring/subarray contíguo com condição | Contíguo + janela monotônica | O(n) |
| Prefix sum | Soma de subarray = K, com negativos | Contíguo + operação inversível | O(n) |
| Intervalos | Mesclar, sobrepor, reuniões | Pode reordenar | O(n log n) |
| Greedy | Melhor escolha local, "chega ao fim?" | Escolha local segura | O(n) a O(n log n) |
| BFS | Níveis, menor caminho sem peso | Vizinhança + visitados | O(V + E) |
| DFS | Árvore, ilhas, existe caminho | Vizinhança + recursão controlada | O(V + E) |
| Heap | Top K, K-ésimo | Só o extremo importa | O(n log k) |
| Pilha monotônica | Próximo maior/menor | Acesso por índice | O(n) |
| Backtracking | "Todas as combinações" | n pequeno + estado reversível | Exponencial |
| DP 1D | Máx/mín/formas com subproblemas repetidos | Subestrutura ótima + sobreposição | O(n) |

**Ordem de estudo sugerida:** faça de 3 a 5 problemas por técnica antes de avançar. Reforce recursão antes da Fase 3, pois DFS, Backtracking e DP dependem dela.

---

# Mapa de dependência (o que estudar antes de quê)

- **Recursão** é base de DFS, Backtracking e DP. Se estiver fraco nisso, reforce antes da Fase 3.
- **Hash map** aparece junto com Prefix sum e Sliding window.
- **Pilha simples** vem antes da Pilha monotônica.
- **Dois ponteiros** vêm antes de Sliding window.
- **DFS** vem antes de Backtracking.
- **Greedy** deve ser estudado antes de DP, para você saber quando a decisão local basta.

### 🔗 Conexões
- Projeto: [[geral-contexto]]
- Roteiro: [[geral-plano]]
