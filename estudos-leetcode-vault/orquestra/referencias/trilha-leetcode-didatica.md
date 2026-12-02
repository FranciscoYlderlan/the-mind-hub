---
aliases: [Trilha de LeetCode, Plano didático de LeetCode, Módulos de LeetCode, LeetCode learning path]
tags: [carreira/entrevistas, estudos/programacao]
tipo: referencia
tema: treino
status: em-uso
criado: 2026-12-02
origem: Padrão da trilha-sql-didatica do PrepBTG-vault, adaptado ao LeetCode; técnicas do [[guia-tecnicas-leetcode]]; perfil lido no Vault (Tipos de Dia, AuDHD, Atenção em túnel, Cronotipo matutino, Pomodoro Curto 15-5, Sensibilidade à rejeição)
---
# 🧱 Trilha Didática de LeetCode

> [!tldr] Em uma linha
> Um curso de 15 módulos, um por técnica: cada módulo **ensina** a técnica e **quando usá-la**, me faz praticar com ajuda e mede quanto evoluí, até eu ter base para o reconhecimento misto e as simulações.

A trilha é como **autoescola antes do exame do Detran**. O instrutor explica o pedal, dirige do meu lado, me deixa errar na rua calma e só depois me leva para a baliza. O exame (etapas 5 e 6 do [[geral-plano]]) vem no fim. Durante as aulas, errar é parte do trabalho.

---

## Como cada sessão roda (esqueleto fixo)
O formato é sempre o mesmo, e o conteúdo muda a cada módulo: rotina que acalma, novidade que mantém o interesse (AuDHD, no Vault). Blocos do Pomodoro Curto 15-5 (no Vault). Um módulo cabe num dia A: aula e prática guiada no bloco de teoria (08:00–09:30), prática e checagem no de prática/código (10:00–11:30).

1. **Abertura (3 min):** a IA resume o módulo anterior em 3 linhas e faz 1 pergunta-relâmpago de reconhecimento ("enunciado X: qual técnica e por quê?").
2. **Aula (1º bloco):** a IA ensina cada item do "Aprendo": o que é, **o sinal no enunciado**, o pré-requisito, o molde de código, **um exemplo resolvido** passo a passo (da força bruta à solução ótima), os erros comuns e **quando NÃO usar** (qual técnica vizinha serve no lugar). Pergunto à vontade; aqui não há nota ([[geral-decisao-2026-12-02-padrao-didatico]]).
3. **Prática guiada (1ª questão):** fazemos juntos. A IA pensa em voz alta seguindo a ficha de raciocínio; eu escrevo e rodo.
4. **Prática (demais questões):** antes de codar, eu digo a **ficha curta**: sinal no enunciado, força bruta e complexidade, gargalo, técnica e pré-requisito conferido. Depois escrevo, rodo no LeetCode quantas vezes quiser e colo no chat o código e o resultado. A IA corrige **explicando o porquê**. Travou: dicas em degraus (1 técnica, 2 pré-requisito ou estado a guardar, 3 esqueleto); antes da solução, a IA reensina por outro ângulo. Se eu pedir a solução, ela mostra, e eu refaço uma variante sozinho.
5. **Extras, se eu pedir (1 bloco opcional):** um problema por vez, da mesma técnica em outra situação, nunca conteúdo novo.
6. **Checagem do módulo:** um problema feito por mim, com a ficha completa. Mede quanto aprendi; não aprova nem reprova. Se não sair, a IA reensina o ponto e dá uma variante. Depois, a **bônus**, se eu quiser.
7. **Fechamento (3 min):** a IA entrega as linhas do registro ([[geral-plano-registro]]) e diz o próximo módulo, para o "Onde parei".

> [!warning] Regras do perfil
> - **Um módulo por sessão.** Trocar de técnica no meio custa energia (Atenção em túnel, no Vault).
> - **Módulo novo de manhã; revisão no bloco leve do dia B.** Cronotipo matutino (no Vault).
> - **Medir o que eu fiz e quanto evoluí**, não quanto errei (Sensibilidade à rejeição, no Vault).
> - **Tempo anotado, sem cobrança.** A cobrança de tempo fica para as simulações (etapa 6).
> - **Sempre a solução ótima**, com uma linha ⚡ Complexidade: tempo, espaço e por que não dá para melhorar.
> - **Listar antes de executar e ensinar antes de pedir:** a IA apresenta as 5 questões do módulo antes da primeira e explica o que eu ainda não vi antes de pedir resposta.
> - **5 questões por módulo, checagem incluída, e uma 6ª bônus** sem conteúdo novo; pular a bônus não faz perder nada.
> - **Progresso a cada questão:** feita ou pulada (pulada conta como feita, e a IA não insiste), a IA mostra no fim da mensagem, depois de `---`:
>   ```markdown
>   📊 **Progresso do M1**
>   `▰▰▱▱▱` 2 de 5
>   - **Feitas:** O1.1 ✅ · O1.2 ⏭️
>   - **Agora:** questão 3 (Valid Anagram)
>   - **Falta:** 4 · 5 (checagem) · Bônus (opcional)
>   - **Trilha:** **M1** · M2 · M3 · M4 · M5 · M6–M15
>   ```

---

## Módulos M1 a M5 (Fundamentos, etapa 2)
O nome do problema é o do LeetCode. Cada questão usa só o que já foi ensinado. Transição e Intermediário: [[trilha-leetcode-didatica-avancado]].

### M1. Hash Map / Hash Set
**Aprendo:** trocar busca O(n) por consulta O(1); o que guardar na chave (valor, complemento, caractere) e no valor (índice, contagem); consultar antes de inserir; chave hasheável (tupla, string); `Counter` e `defaultdict`. Quando não: array ordenado com espaço O(1) pedido → dois ponteiros.
- **O1.1** Two Sum (guiada): por que o par de laços é O(n²) e o que o mapa lembra.
- **O1.2** Contains Duplicate: set contra ordenar. Qual custa menos e quando cada um vence?
- **O1.3** Valid Anagram: contagem com `Counter` contra array de 26 posições.
- **O1.4** Group Anagrams: o que vira a chave do grupo e por que precisa ser tupla.
- **Checagem (C1):** Longest Consecutive Sequence, em O(n).
- **Bônus:** Top K Frequent Elements com contagem e baldes (sem heap).

### M2. Dois ponteiros (pontas opostas)
**Aprendo:** `l` e `r` andando para o centro; mover um ponteiro descarta pares; pré-requisito de ordenação para soma; simetria sem ordenação; mover zeros no lugar. Quando não: array desordenado e espaço livre → hash map.
- **O2.1** Valid Palindrome (guiada).
- **O2.2** Two Sum II: por que o array ordenado deixa descartar e o hash map não é preciso.
- **O2.3** Move Zeroes: ponteiro de escrita e de leitura.
- **O2.4** Container With Most Water: qual ponteiro mover e por que o outro não pode melhorar.
- **Checagem (C2):** 3Sum, com ordenação e duplicatas puladas.
- **Bônus:** Trapping Rain Water com dois ponteiros.

### M3. Pilha (Stack)
**Aprendo:** LIFO; empilhar o pendente e desempilhar ao resolver; pilha vazia no fim; pilha de pares (valor, mínimo); avaliar expressão. Quando não: o mais antigo resolve primeiro → fila.
- **O3.1** Valid Parentheses (guiada).
- **O3.2** Min Stack: o que guardar junto para o mínimo ser O(1).
- **O3.3** Evaluate Reverse Polish Notation: ordem dos operandos na subtração e divisão.
- **O3.4** Decode String (`3[a2[c]]`): duas pilhas, número e texto.
- **Checagem (C3):** Simplify Path.
- **Bônus:** Asteroid Collision.

### M4. Busca binária
**Aprendo:** `l`, `r`, `m` e o invariante; `l <= r` contra `l < r`; menor índice que satisfaz (`F F F V V V`); busca **na resposta** com limites e teste barato. Quando não: array desordenado e busca única → linear.
- **O4.1** Binary Search (guiada).
- **O4.2** Search Insert Position: o que `l` aponta quando o laço termina.
- **O4.3** First Bad Version: achar o primeiro V.
- **O4.4** Koko Eating Bananas: busca na resposta; quais são os limites e o teste.
- **Checagem (C4):** Search in Rotated Sorted Array.
- **Bônus:** Find Minimum in Rotated Sorted Array.

### M5. Listas ligadas: reversão e Fast & Slow
**Aprendo:** guardar o próximo, inverter a seta e avançar; nó sentinela (`dummy`); `slow` 1 passo e `fast` 2; checar `fast.next` antes de `fast.next.next`; distância de N nós entre ponteiros. Quando não: precisa de índice → converter para lista só se o espaço permitir.
- **O5.1** Reverse Linked List (guiada), iterativa e depois recursiva.
- **O5.2** Merge Two Sorted Lists com nó sentinela.
- **O5.3** Linked List Cycle: por que eles se encontram.
- **O5.4** Middle of the Linked List: onde `slow` para com tamanho par.
- **Checagem (C5):** Remove Nth Node From End of List, numa passada.
- **Bônus:** Reorder List (meio, reverter e intercalar).

> [!tip] Quando abrir esta nota
> No começo de cada sessão, para ver o módulo da vez, e no fechamento, para marcar a checagem.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** Primeiro a aula com exemplo resolvido e o "quando não usar", depois a prática com ajuda, por último a checagem.
* **Ponto 2:** A ficha curta vem antes do código: sinal, força bruta, gargalo, técnica.
* **Ponto 3:** Errar na prática é o treino; a checagem mede evolução, não aprova.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Relacionadas: [[guia-tecnicas-fase-1]], [[instrucoes-do-coach-leetcode]], [[geral-plano-registro]], [[geral-plano]]
- Próxima: [[trilha-leetcode-didatica-avancado]]
