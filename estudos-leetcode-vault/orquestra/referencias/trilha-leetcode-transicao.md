---
aliases: [Transição de LeetCode, Módulos M6 a M9, LeetCode transition modules]
tags: [carreira/entrevistas, estudos/programacao]
tipo: referencia
tema: treino
status: em-uso
criado: 2026-12-02
origem: [[trilha-leetcode-didatica]] e [[guia-tecnicas-fase-2]], no Padrão de módulo de estudo (no Vault)
---
# 🧱 Trilha de LeetCode: Transição (M6 a M9)

> [!tldr] Em uma linha
> Técnicas que se parecem entre si: janela deslizante, prefix sum, intervalos e greedy. Cada aula gasta tempo extra no **quando não usar**.

É a **rua movimentada da autoescola**: os sinais começam a se parecer, e errar a placa é o erro mais comum. Pares que confundem: M6 × M7 (números negativos) e M9 × M15 (contraexemplo). Esqueleto, cenários fixos e ficha: [[trilha-leetcode-didatica]].

---

### M6. Sliding Window
> 🧠 **Analogia:** a janela do ônibus passando pela rua: entra um prédio pela frente, sai um por trás.

**Aprendo:** janela fixa e variável; `r` expande, `l` encolhe enquanto inválida; estado da janela (soma, mapa de contagem); validade monotônica.
**Como cai no teste:** "maior/menor substring ou subarray contíguo com condição". **Pegadinha:** números negativos quebram a janela de soma. **Resposta-modelo:** "cada elemento entra e sai uma vez, então é O(n)". **Derruba:** recalcular a janela inteira a cada passo.
**Perguntas que mais caem:** P6.1 média máxima de tamanho K · P6.2 maior substring sem repetição · P6.3 menor subarray com soma ≥ alvo · P6.4 substituir até K letras · P6.5 permutação dentro da string · P6.6 (conceitual) sliding window ou prefix sum? · P6.7 menor janela que cobre tudo
- **O6.1 (guiada)** Qual a maior média de vendas em K dias seguidos? LeetCode: Maximum Average Subarray I. → P6.1
- **O6.2** No log de acessos, qual o maior trecho sem usuário repetido? LeetCode: Longest Substring Without Repeating Characters. → P6.2
- **O6.3** Qual o menor número de dias seguidos para a receita bater a meta? LeetCode: Minimum Size Subarray Sum. → P6.3
- **O6.4** Trocando até K letras, qual o maior trecho de letras iguais? LeetCode: Longest Repeating Character Replacement. → P6.4
- **O6.5** Algum trecho da string é uma permutação da senha? LeetCode: Permutation in String. → P6.5
- **O6.6** No log de acessos, qual o menor trecho que contém todos os usuários de uma lista de auditoria, com as repetições? LeetCode: Minimum Window Substring. → P6.7
- **Entrevista (P6.6):** resposta falada, primeiro em partes e sem relógio.

### M7. Prefix Sum + Hash Map
> 🧠 **Analogia:** o hodômetro do carro: a distância entre duas cidades é a diferença entre as duas leituras.

**Aprendo:** `soma(i..j) = p[j] - p[i-1]`; "já vi `s - k`?"; começar com `{0: 1}`; operação inversível; produto de prefixo e sufixo.
**Como cai no teste:** "quantos subarrays somam K", com negativos. **Pegadinha:** esquecer o `{0: 1}` e perder o subarray que começa no índice 0. **Resposta-modelo:** "a soma do trecho é diferença de prefixos, então conto prefixos num mapa". **Derruba:** tentar sliding window com negativos.
**Perguntas que mais caem:** P7.1 soma acumulada · P7.2 soma de intervalo em O(1) · P7.3 subarrays com soma K · P7.4 produto sem divisão · P7.5 maior trecho equilibrado · P7.6 (conceitual) por que não serve para máximo? · P7.7 subarrays com soma divisível por K
- **O7.1 (guiada)** Saldo acumulado do extrato, dia a dia. LeetCode: Running Sum of 1d Array. → P7.1
- **O7.2** Responda muitas consultas de "quanto entrou entre o dia i e o dia j". LeetCode: Range Sum Query - Immutable. → P7.2
- **O7.3** Quantos trechos do extrato (com estornos negativos) somam exatamente K? LeetCode: Subarray Sum Equals K. → P7.3
- **O7.4** Para cada produto, o produto dos outros, sem divisão. LeetCode: Product of Array Except Self. → P7.4
- **O7.5** O maior trecho com o mesmo número de aprovações (1) e recusas (0). LeetCode: Contiguous Array. → P7.5
- **O7.6** Quantos trechos seguidos do extrato têm soma múltipla de K, para fechar lotes de K reais? LeetCode: Subarray Sums Divisible by K. → P7.7
- **Entrevista (P7.6):** resposta falada, primeiro em partes e sem relógio.

### M8. Ordenação + Intervalos
> 🧠 **Analogia:** a agenda do consultório: com as consultas em ordem de início, basta comparar cada uma com a anterior.

**Aprendo:** ordenar pelo início; comparar com o último do resultado; estender com `max`; bordas que só se tocam; ordenar pelo fim para remover o mínimo.
**Como cai no teste:** reuniões, reservas, mesclar faixas. **Pegadinha:** `[1,2]` e `[2,3]` se sobrepõem? O enunciado diz. **Resposta-modelo:** "ordeno em O(n log n) e depois basta uma passada". **Derruba:** comparar todos os pares (O(n²)).
**Perguntas que mais caem:** P8.1 mesclar · P8.2 inserir um novo · P8.3 mínimo de remoções · P8.4 há conflito de agenda · P8.5 quantas salas · P8.6 (conceitual) ordenar pelo início ou pelo fim? · P8.7 mínimo de pontos que cobrem os intervalos
- **O8.1 (guiada)** Junte os horários de uso de uma sala que se sobrepõem. LeetCode: Merge Intervals. → P8.1
- **O8.2** Encaixe uma nova reserva numa agenda já mesclada. LeetCode: Insert Interval. → P8.2
- **O8.3** Quantas reservas cancelar para não haver conflito? LeetCode: Non-overlapping Intervals. → P8.3
- **O8.4** Uma pessoa consegue ir a todas as reuniões? LeetCode: Meeting Rooms. → P8.4
- **O8.5** Quantas salas são necessárias para todas as reuniões? LeetCode: Meeting Rooms II. → P8.5
- **O8.6** Cada promoção fica ativa num período [início, fim]. Um disparo de e-mail num dia alcança todas as promoções ativas naquele dia. Qual o menor número de disparos para cobrir todas? LeetCode: Minimum Number of Arrows to Burst Balloons. → P8.7
- **Entrevista (P8.6):** resposta falada, primeiro em partes e sem relógio.

### M9. Greedy
> 🧠 **Analogia:** dar troco com a maior moeda possível: funciona com o real, falha com moedas estranhas.

**Aprendo:** decisão local sem voltar atrás; a informação mínima a guardar; testar com contraexemplo; escolha segura e subestrutura ótima.
**Como cai no teste:** "consegue chegar?", "mínimo de passos", "melhor compra e venda". **Pegadinha:** greedy que parece certo e tem contraexemplo. **Resposta-modelo:** "a escolha local nunca piora o ótimo, e mostro por quê". **Derruba:** não testar contraexemplo.
**Perguntas que mais caem:** P9.1 melhor compra e venda · P9.2 chega ao fim · P9.3 distribuir para o máximo de pessoas · P9.4 de onde partir no circuito · P9.5 mínimo de saltos · P9.6 (conceitual) como provar que o greedy funciona?
- **O9.1 (guiada)** Com os preços do dia, qual o maior lucro numa compra e numa venda? LeetCode: Best Time to Buy and Sell Stock. → P9.1
- **O9.2** Cada posição diz quanto se pode avançar; dá para chegar ao fim? LeetCode: Jump Game. → P9.2
- **O9.3** Distribua biscoitos para satisfazer o máximo de crianças. LeetCode: Assign Cookies. → P9.3
- **O9.4** De qual posto partir para dar a volta no circuito? LeetCode: Gas Station. → P9.4
- **O9.5** O menor número de saltos até o fim. LeetCode: Jump Game II. → P9.5
- **O9.6** Moedas [1, 3, 4] e troco 6: ache o contraexemplo do greedy (ponte para o M15).
- **Entrevista (P9.6):** resposta falada, primeiro em partes e sem relógio.

> [!tip] Quando abrir esta nota
> No começo de cada sessão dos módulos M6 a M9.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** Negativos no enunciado: prefix sum, não janela.
* **Ponto 2:** Intervalos: ordenar primeiro, comparar só com o último.
* **Ponto 3:** Greedy sem contraexemplo testado é palpite.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Nota-mãe: [[trilha-leetcode-didatica]]
- Relacionadas: [[guia-tecnicas-fase-2]], [[geral-plano-registro]]
- Anterior: [[trilha-leetcode-fundamentos]]
- Próxima: [[trilha-leetcode-intermediario]]
