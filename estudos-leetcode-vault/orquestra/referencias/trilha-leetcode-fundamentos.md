---
aliases: [Fundamentos de LeetCode, Módulos M1 a M5, LeetCode fundamentals modules]
tags: [carreira/entrevistas, estudos/programacao]
tipo: referencia
tema: treino
status: em-uso
criado: 2026-12-02
origem: [[trilha-leetcode-didatica]] e [[guia-tecnicas-fase-1]], no Padrão de módulo de estudo (no Vault)
---
# 🧱 Trilha de LeetCode: Fundamentos (M1 a M5)

> [!tldr] Em uma linha
> As cinco técnicas que mais aparecem em teste técnico de entrada: hash map, dois ponteiros, pilha, busca binária e listas ligadas.

É a **primeira semana de autoescola**: pedais, volante e espelhos. Tudo o que vem depois usa estas peças. Esqueleto, cenários fixos e ficha: [[trilha-leetcode-didatica]].

---

### M1. Hash Map / Hash Set
> 🧠 **Analogia:** a lista de presença com nomes em ordem alfabética: em vez de olhar a sala inteira, eu vou direto ao nome.

**Aprendo:** consulta O(1) no lugar da busca O(n); o que vai na chave (valor, complemento, caractere) e no valor (índice, contagem); consultar antes de inserir; chave hasheável (tupla, string); `Counter` e `defaultdict`.
**Como cai no teste:** "ache o par / a duplicata / a frequência" em O(n). **Pegadinha:** inserir antes de consultar e casar o elemento com ele mesmo. **Resposta-modelo:** "troco tempo por memória: O(n) de tempo e O(n) de espaço". **Derruba:** dizer que lista com `in` é O(1).
**Perguntas que mais caem:** P1.1 par que soma um alvo · P1.2 existe duplicata · P1.3 agrupar por assinatura (anagramas) · P1.4 sequência consecutiva em O(n) · P1.5 (conceitual) quando hash map piora as coisas? · P1.6 os K mais frequentes
- **O1.1 (guiada)** Um app de pagamentos recebe os valores do dia e um alvo; devolva as posições dos dois valores que somam o alvo. LeetCode: Two Sum. → P1.1
- **O1.2** Um sistema de cadastro precisa saber se algum CPF se repete na lista. LeetCode: Contains Duplicate. → P1.2
- **O1.3** Duas palavras usam exatamente as mesmas letras, nas mesmas quantidades? LeetCode: Valid Anagram. → P1.3
- **O1.4** Agrupe palavras de busca que são anagramas entre si. LeetCode: Group Anagrams. → P1.3
- **O1.5** Dado um conjunto de IDs de pedido, qual a maior sequência de IDs consecutivos, em O(n)? LeetCode: Longest Consecutive Sequence. → P1.4
- **O1.6** Os K produtos mais vendidos do dia, sem ordenar a lista inteira. LeetCode: Top K Frequent Elements. → P1.6
- **Entrevista (P1.5):** resposta falada, primeiro em partes e sem relógio.

### M2. Dois ponteiros (pontas opostas)
> 🧠 **Analogia:** dois amigos procurando um ao outro numa rua, um de cada ponta; cada passo elimina um trecho.

**Aprendo:** `l` e `r` andando para o centro; mover um ponteiro descarta possibilidades; ordenação como pré-requisito da soma; simetria sem ordenação; ponteiro de leitura e de escrita.
**Como cai no teste:** "em O(1) de espaço" ou "array ordenado". **Pegadinha:** mover o ponteiro errado; duplicatas no 3Sum. **Resposta-modelo:** "a ordenação me deixa descartar o par inteiro de uma vez". **Derruba:** usar dois ponteiros para soma em array desordenado.
**Perguntas que mais caem:** P2.1 palíndromo · P2.2 par em array ordenado · P2.3 reorganizar no lugar · P2.4 maximizar área · P2.5 triplas sem repetir · P2.6 (conceitual) dois ponteiros ou hash map? · P2.7 água presa entre barreiras
- **O2.1 (guiada)** Um campo de busca aceita frases; diga se a frase é palíndromo, ignorando pontuação e maiúsculas. LeetCode: Valid Palindrome. → P2.1
- **O2.2** Preços em ordem crescente e um orçamento exato: quais dois itens fecham o valor, sem memória extra? LeetCode: Two Sum II. → P2.2
- **O2.3** Uma fila de pedidos tem pedidos vazios (0); mova-os para o fim sem mudar a ordem dos outros, no lugar. LeetCode: Move Zeroes. → P2.3
- **O2.4** Postes de alturas diferentes: quais dois formam o maior reservatório? LeetCode: Container With Most Water. → P2.4
- **O2.5** Ache todas as triplas de transações que somam zero, sem repetir tripla. LeetCode: 3Sum. → P2.5
- **O2.6** Prédios de alturas diferentes lado a lado: depois da chuva, quanta água fica presa entre eles? LeetCode: Trapping Rain Water. → P2.7
- **Entrevista (P2.6):** resposta falada, primeiro em partes e sem relógio.

### M3. Pilha (Stack)
> 🧠 **Analogia:** a pilha de pratos: o último que entrou é o primeiro que sai.

**Aprendo:** LIFO; empilhar o pendente e desempilhar ao resolver; pilha vazia no fim; guardar par (valor, mínimo); avaliar expressão; duas pilhas para aninhamento.
**Como cai no teste:** parênteses, desfazer, expressão aninhada. **Pegadinha:** `pop` em pilha vazia; ordem dos operandos na subtração. **Resposta-modelo:** "o mais recente resolve primeiro, então é pilha". **Derruba:** esquecer de checar se sobrou algo na pilha.
**Perguntas que mais caem:** P3.1 parênteses balanceados · P3.2 pilha com mínimo O(1) · P3.3 avaliar expressão · P3.4 decodificar aninhamento · P3.5 (conceitual) pilha ou fila? · P3.6 colisões em cadeia
- **O3.1 (guiada)** Um editor de código valida se `( [ {` fecham na ordem certa. LeetCode: Valid Parentheses. → P3.1
- **O3.2** O histórico de preços precisa responder o menor preço até agora em O(1). LeetCode: Min Stack. → P3.2
- **O3.3** Uma calculadora recebe a expressão em notação polonesa reversa. LeetCode: Evaluate Reverse Polish Notation. → P3.3
- **O3.4** Um compressor grava `3[a2[c]]`; devolva o texto expandido. LeetCode: Decode String. → P3.4
- **O3.5** Normalize um caminho de arquivo Unix com `.`, `..` e barras repetidas. LeetCode: Simplify Path. → P3.1, P3.4
- **O3.6** Num simulador, drones voam numa linha: o número é o tamanho e o sinal é a direção (positivo para a direita). Quando dois se chocam, o menor cai; se forem iguais, caem os dois. Quais sobram? LeetCode: Asteroid Collision. → P3.6
- **Entrevista (P3.5):** resposta falada, primeiro em partes e sem relógio.

### M4. Busca binária
> 🧠 **Analogia:** adivinhar um número de 1 a 100 com "maior" ou "menor": cada palpite corta metade.

**Aprendo:** `l`, `r`, `m` e o invariante; `l <= r` contra `l < r`; primeiro verdadeiro em `F F F V V V`; busca **na resposta** (limites e teste barato).
**Como cai no teste:** "ordenado" ou "O(log n)" no enunciado, ou "menor valor que satisfaz". **Pegadinha:** laço infinito com `l = m`; off-by-one no retorno. **Resposta-modelo:** "o espaço é monotônico, então descarto metade a cada passo". **Derruba:** não reconhecer busca na resposta.
**Perguntas que mais caem:** P4.1 achar um valor · P4.2 posição de inserção · P4.3 primeira versão ruim · P4.4 menor velocidade que cumpre o prazo · P4.5 array rotacionado · P4.6 (conceitual) quando a busca linear compensa? · P4.7 mínimo em array rotacionado
- **O4.1 (guiada)** Ache um ID num catálogo ordenado. LeetCode: Binary Search. → P4.1
- **O4.2** Onde inserir um novo preço para manter a lista ordenada? LeetCode: Search Insert Position. → P4.2
- **O4.3** Entre N versões de um app, ache a primeira com bug, com o mínimo de testes. LeetCode: First Bad Version. → P4.3
- **O4.4** Qual a menor velocidade para comer todas as pilhas de bananas em H horas? LeetCode: Koko Eating Bananas. → P4.4
- **O4.5** Ache um valor num array ordenado que foi rotacionado. LeetCode: Search in Rotated Sorted Array. → P4.5
- **O4.6** Um catálogo de preços estava em ordem crescente, mas uma importação girou a lista a partir de um ponto. Ache o menor preço sem olhar todos. LeetCode: Find Minimum in Rotated Sorted Array. → P4.7
- **Entrevista (P4.6):** resposta falada, primeiro em partes e sem relógio.

### M5. Listas ligadas: reversão e Fast & Slow
> 🧠 **Analogia:** uma caça ao tesouro em que cada pista diz onde está a próxima; não dá para pular direto para a pista 7.

**Aprendo:** guardar o próximo, inverter a seta e avançar; nó sentinela (`dummy`); `slow` 1 passo e `fast` 2; checar `fast.next` antes de `fast.next.next`; distância de N nós entre ponteiros.
**Como cai no teste:** inverter, ciclo, meio, N-ésimo do fim. **Pegadinha:** perder o resto da lista ao inverter a seta; lista vazia. **Resposta-modelo:** "dois ponteiros com velocidades diferentes, O(n) de tempo e O(1) de espaço". **Derruba:** usar set para ciclo quando pedem O(1) de espaço.
**Perguntas que mais caem:** P5.1 inverter · P5.2 juntar ordenadas · P5.3 detectar ciclo · P5.4 achar o meio · P5.5 remover o N-ésimo do fim · P5.6 (conceitual) por que os ponteiros se encontram no ciclo? · P5.7 reordenar a lista no lugar
- **O5.1 (guiada)** Inverta a ordem de uma lista de tarefas encadeadas. LeetCode: Reverse Linked List. → P5.1
- **O5.2** Junte duas filas de pedidos já ordenadas numa só. LeetCode: Merge Two Sorted Lists. → P5.2
- **O5.3** Uma cadeia de redirecionamentos de URL entra em laço? LeetCode: Linked List Cycle. → P5.3
- **O5.4** Ache o vagão do meio de um trem, numa passada. LeetCode: Middle of the Linked List. → P5.4
- **O5.5** Remova o N-ésimo nó a partir do fim, numa passada. LeetCode: Remove Nth Node From End of List. → P5.5
- **O5.6** Uma playlist encadeada deve tocar na ordem primeira, última, segunda, penúltima..., mudando os encadeamentos no lugar. LeetCode: Reorder List. → P5.7
- **Entrevista (P5.6):** resposta falada, primeiro em partes e sem relógio.

> [!tip] Quando abrir esta nota
> No começo de cada sessão dos módulos M1 a M5.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** Cada módulo começa pela frase literal, usa a analogia como apoio e termina na resposta falada.
* **Ponto 2:** Enunciado em cenário, sem dica de técnica; o `→` diz que pergunta de teste ele prepara.
* **Ponto 3:** O avaliador roda depois do M3 e do M6, ver [[geral-plano-registro]].

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Nota-mãe: [[trilha-leetcode-didatica]]
- Relacionadas: [[guia-tecnicas-fase-1]], [[geral-plano-registro]], [[instrucoes-do-coach-leetcode]]
- Próxima: [[trilha-leetcode-transicao]]
