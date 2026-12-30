---
aliases: [Trilha full stack, Módulos de estudo, Plano didático full stack, Full stack learning path]
tags: [carreira/entrevistas, estudos/programacao]
tipo: referencia
tema: treino
status: em-uso
criado: 2026-12-02
origem: Criada pelo Claude em 2026-12-02 a pedido do humano, seguindo Padrão de módulo de estudo (no Vault); perfil lido no Vault (Tipos de Dia, Pomodoro Curto 15-5, AuDHD, Atenção em túnel, Cronotipo matutino, Sensibilidade à rejeição)
---
# 🧱 Trilha Didática Full Stack

> [!tldr] Em uma linha
> As etapas do [[geral-plano]] viram módulos M0, M1..., na ordem do que **mais cai** em teste técnico e entrevista. Cada módulo ensina, me faz praticar com ajuda e mede quanto eu evoluí.

A trilha é como **autoescola antes do exame**. Primeiro o instrutor explica, depois dirige do meu lado, e só então eu dirijo sozinho. Aqui, o exame é o teste técnico e a entrevista.

---

## Regras
- **Fixas:** Padrão de módulo de estudo (no Vault). Ele cobre a apresentação, a distribuição das questões, a condução da IA, a barra de progresso e o foco em teste técnico. A IA lê o Padrão no começo de cada sessão.
- **Deste cofre:** [[geral-decisao-2026-12-02-formato-dos-modulos]]. Ela define os itens por módulo: O1 a O4, a checagem Cx e a bônus Ox.B. O esqueleto da sessão, com o PARE, está em [[geral-decisao-2026-12-30-novo-padrao-de-estudo]].
- **Registro e score:** [[registro-fullstack]].

## Cenário fixo: a loja Pixel
Todas as questões usam a mesma loja online, a **Pixel**. Ela tem um catálogo de produtos (nome, preço, estoque), um carrinho, um checkout com formulário e uma API `/produtos`. Assim, o mesmo problema é resolvido por técnicas diferentes ao longo da trilha.

---

## Etapa 2: Frontend (M0 a M9)
A ordem segue a frequência em entrevista de frontend: JavaScript e React primeiro, depois CSS e HTML. Os módulos M1 a M9 recebem as operações, a checagem e o "Como cai no teste" de cada item na abertura do módulo. Eles entram nesta nota antes de a aula começar.

### M0. JavaScript: escopo, closures e `this`
**Aprendo:** `var`, `let` e `const`; escopo de bloco e de função; hoisting e a zona morta temporal; closures; os 4 jeitos de definir o `this` (chamada solta, método, `new`, `call`/`apply`/`bind`); arrow function e o `this` dela; `==` contra `===` e a coerção.

**Como cai no teste:**
- **Hoisting:** cai como "o que este código imprime?". A pegadinha é ler `var` antes da declaração e receber `undefined`, enquanto `let` no mesmo lugar dá erro. Resposta-modelo: "a declaração sobe, o valor não".
- **Closure:** cai como "o que é uma closure, e dê um exemplo". A pegadinha é o `for` com `var` e `setTimeout` imprimir o mesmo número 3 vezes. Resposta-modelo: "uma função lembra das variáveis do lugar onde foi criada".
- **`this`:** cai como "qual é o `this` aqui?". A pegadinha é o método passado como callback perder o `this`. Resposta-modelo: "o `this` depende de como a função é chamada, não de onde é escrita, exceto na arrow".
- **Coerção:** cai como "`[] == false`?". O erro que derruba candidato é não saber explicar por que se usa `===`.

**Perguntas que mais caem** (fonte: roadmap.sh/javascript):
- **P0.1** Diferença entre `var`, `let` e `const`.
- **P0.2** O que é closure e para que serve.
- **P0.3** O que é hoisting.
- **P0.4** Como o `this` é definido.
- **P0.5** `==` contra `===`.

**Questões:**
- **O0.1** A Pixel mostra um contador de visitas no catálogo, feito com `var` num `for` e `setTimeout`. Ele imprime 3, 3, 3 em vez de 0, 1, 2. Explique por quê e corrija de dois jeitos. → P0.1, P0.2
- **O0.2** O carrinho precisa de um contador de itens que ninguém de fora consiga alterar. Escreva `criarCarrinho()`, que devolve `adicionar`, `remover` e `total` sem expor a lista. → P0.2
- **O0.3** O botão "Comprar" chama `carrinho.finalizar` como callback, e o `this` chega `undefined`. Diga por que isso acontece e corrija com `bind` e com arrow function. → P0.4
- **O0.4** Um código do checkout lê `desconto` antes de declarar e compara `estoque == "0"`. Diga o que ele imprime em cada linha e reescreva o código com `let`, `const` e `===`. → P0.3, P0.5
- **C0** Escreva `criarCupom(limite)`: o cupom só pode ser usado `limite` vezes. Depois, responda em voz alta, primeiro em partes e sem relógio; depois, em 60 a 90 segundos: "O que é uma closure e quando você usaria uma?" → P0.2
- **O0.B** (bônus) Explique o que `const` impede de verdade: por que `const produto = {}` ainda aceita `produto.preco = 10`.

### M1. JavaScript assíncrono
**Aprendo:** call stack; event loop; microtasks e macrotasks; callbacks; Promises e encadeamento; `async`/`await`; `Promise.all` e `Promise.allSettled`; `fetch` com tratamento de erro.
**Perguntas que mais caem:** como funciona o event loop; ordem de `setTimeout` e `Promise.then`; diferença entre Promise e `async`/`await`; como tratar erro em `async`.

### M2. DOM e eventos
**Aprendo:** selecionar e alterar elementos; `addEventListener`; bubbling e capturing; delegação de eventos; `preventDefault` e `stopPropagation`; debounce.
**Perguntas que mais caem:** o que é delegação de eventos; bubbling contra capturing; como implementar um debounce.

### M3. React: componentes, props e estado
**Aprendo:** JSX; componentes; props; `useState`; listas e a `key`; eventos; Virtual DOM e reconciliação.
**Perguntas que mais caem:** para que serve a `key`; props contra estado; o que é Virtual DOM.

### M4. React: hooks e ciclo de render
**Aprendo:** quando o React renderiza de novo; `useEffect` e as dependências; limpeza do efeito; `useMemo`, `useCallback` e `useRef`; hooks próprios; regras dos hooks.
**Perguntas que mais caem:** ciclo de vida com hooks; quando usar `useMemo` e `useCallback`; por que um `useEffect` entra em loop.

### M5. React: dados e estado compartilhado
**Aprendo:** elevar o estado; Context; prop drilling; buscar dados com loading e erro; formulários controlados e não controlados.
**Perguntas que mais caem:** Context contra uma biblioteca de estado; componente controlado contra não controlado.

### M6. CSS: cascata, especificidade e box model
**Aprendo:** seletores; cascata e especificidade; herança; box model e `box-sizing`; unidades (`px`, `rem`, `%`, `vw`); `display` e `position`.
**Perguntas que mais caem:** como se calcula a especificidade; `position` relative, absolute, fixed e sticky; `rem` contra `em`.

### M7. Layout: Flexbox, Grid e responsividade
**Aprendo:** eixos do Flexbox; Grid com áreas e frações; quando usar cada um; media queries e mobile first; centralizar um elemento.
**Perguntas que mais caem:** Flexbox contra Grid; como centralizar uma `div`; o que é mobile first.

### M8. HTML semântico e acessibilidade
**Aprendo:** tags semânticas contra `div`; títulos em ordem; formulários com `label`; `alt` e `aria-*`; navegação por teclado.
**Perguntas que mais caem:** por que HTML semântico importa; o que é acessibilidade e como testá-la.

### M9. Tailwind CSS
**Aprendo:** classes utilitárias; responsividade e estados (`md:`, `hover:`); tema; prós e contras contra CSS tradicional.
**Perguntas que mais caem:** por que usar CSS utilitário; como manter o HTML legível com Tailwind.

> [!note] Etapas 3 a 9
> Os módulos de cada etapa nascem nesta nota no começo da etapa, no mesmo formato e com o meu aval.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Plano: [[geral-plano]]
- Decisões: [[geral-decisao-2026-12-02-formato-dos-modulos]], [[geral-decisao-2026-12-30-novo-padrao-de-estudo]]
- Registro: [[registro-fullstack]]
- Regras: [[manual-da-orquestra]]
