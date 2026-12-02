---
aliases: [Trilha full stack, Módulos de estudo, Plano didático full stack, Full stack learning path]
tags: [carreira/entrevistas, estudos/programacao]
tipo: referencia
tema: treino
status: em-uso
criado: 2026-12-02
origem: Criada pelo Claude em 2026-12-02 a pedido do humano, no padrão da trilha didática de SQL do PrepBTG-vault; perfil lido no Vault (Tipos de Dia, Pomodoro Curto 15-5, AuDHD, Atenção em túnel, Cronotipo matutino, Sensibilidade à rejeição)
---
# 🧱 Trilha Didática Full Stack

> [!tldr] Em uma linha
> Cada etapa do [[geral-plano]] vira módulos curtos. Cada módulo **ensina** um conjunto de técnicas, me faz praticar com ajuda e termina comigo explicando o assunto como numa entrevista.

A trilha é como **autoescola antes do exame**. Primeiro o instrutor explica, depois dirige do meu lado, e só então eu dirijo sozinho. Aqui, o exame é a entrevista técnica. Durante as aulas, errar faz parte do trabalho.

---

## Como cada sessão roda (esqueleto fixo)
O formato é sempre o mesmo e o conteúdo muda a cada módulo ([[geral-decisao-2026-12-02-formato-dos-modulos]]). A sessão usa um bloco de 1 h 30 do [[geral-contexto]], dividido em Pomodoros de 15 min de foco e 5 de pausa (Pomodoro Curto 15-5, no Vault).

1. **Abertura (3 min):** a IA resume o módulo anterior em 3 linhas e faz 1 pergunta-relâmpago de revisão. Depois lista as 5 questões do módulo e a bônus.
2. **Aula (1º Pomodoro):** a IA ensina cada item do "Aprendo": o que é, para que serve, um exemplo de código rodado e os erros comuns. Eu pergunto à vontade; aula não vale nota.
3. **Prática guiada (questão 1):** fazemos juntos. A IA pensa em voz alta, e eu escrevo e rodo o código no navegador ou no Node.
4. **Prática (questões 2 a 4):** eu escrevo, rodo e colo no chat o código e o resultado. A IA corrige **explicando o porquê**. Se eu travar, ela ensina de novo por outro ângulo antes de dar a resposta.
5. **Checagem (questão 5):** um exercício parecido, feito sozinho, mais a **resposta de entrevista**: eu explico o conceito em até 1 minuto. A checagem mede quanto aprendi, não aprova nem reprova. Depois dela vem a **bônus**, se eu quiser.
6. **Fechamento (3 min):** a IA escreve o registro do módulo no diário do dia e atualiza o "Onde parei" com o próximo módulo.

> [!warning] Regras do perfil
> - **Um módulo por sessão.** Trocar de assunto no meio custa energia (Atenção em túnel, no Vault).
> - **Módulo novo no pico da manhã** (tipo A ou C); **revisão e bônus no bloco leve** do tipo B (Cronotipo matutino, no Vault).
> - **Medir o que eu fiz e quanto evoluí**, não quanto errei (Sensibilidade à rejeição, no Vault).
> - **Ensinar antes de pedir:** a IA nunca pede resposta sobre algo que ainda não ensinou, e sempre mostra o formato que espera receber.
> - **Questão pulada conta como feita**, e a IA não insiste nela.
> - **Progresso a cada questão:** feita ou pulada, a IA mostra o progresso antes da próxima, no fim da mensagem, depois de um `---`:
>   ```markdown
>   📊 **Progresso do M1**
>   `▰▰▱▱▱` 2 de 5
>   - **Feitas:** Q1.1 ✅ · Q1.2 ✅
>   - **Agora:** questão 3 (formulário acessível)
>   - **Falta:** 4 · 5 (checagem)
>   - **Trilha:** **M1** · M2 · M3 · M4–M10
>   ```
>   A bônus fica fora da barra e aparece numa linha "Bônus (opcional)".

---

## Etapa 2: Frontend (M1 a M10)
Cada módulo usa só o que já foi ensinado. As questões de M2 em diante são escritas pela IA na abertura do módulo, cobrindo todo o "Aprendo", e entram nesta nota antes de a aula começar.

### M1. HTML semântico e acessibilidade
**Aprendo:** estrutura de um documento; tags semânticas (`header`, `nav`, `main`, `article`, `section`, `footer`) contra `div`; títulos em ordem; formulários (`label`, `input`, `button`, tipos de input); atributos `alt` e `aria-*`; por que semântica importa para SEO, leitor de tela e entrevista.
- **Q1.1** Reescrever uma página feita só de `div` com tags semânticas (guiada).
- **Q1.2** Montar a hierarquia de títulos de um artigo e explicar por que não se pula nível.
- **Q1.3** Formulário de cadastro acessível: `label` ligado ao `input`, tipos certos e mensagem de erro.
- **Q1.4** Quando usar `button` e quando usar `a`; corrigir um `div` clicável.
- **Q1.5 Checagem:** marcar um card de produto com semântica e acessibilidade e responder: "Por que HTML semântico importa?"
- **Bônus:** testar a página navegando só pelo teclado (`Tab`, `Enter`) e listar o que quebra.

### M2. CSS: cascata, especificidade e box model
**Aprendo:** seletores; cascata e especificidade; herança; box model (`content`, `padding`, `border`, `margin`) e `box-sizing`; unidades (`px`, `rem`, `%`, `vw`); `display` e `position`.

### M3. Layout: Flexbox, Grid e responsividade
**Aprendo:** eixos do Flexbox; Grid com áreas e frações; quando usar cada um; media queries e mobile first; imagens responsivas.

### M4. Tailwind CSS
**Aprendo:** classes utilitárias; responsividade e estados (`md:`, `hover:`); configuração do tema; prós e contras contra CSS tradicional.

### M5. JavaScript: fundamentos
**Aprendo:** tipos e coerção; `let`, `const` e `var`; escopo e hoisting; closures; `this`; arrays e objetos (`map`, `filter`, `reduce`, desestruturação, spread).

### M6. JavaScript assíncrono
**Aprendo:** event loop, call stack, microtasks e macrotasks; callbacks; Promises; `async`/`await`; `fetch` e tratamento de erro.

### M7. DOM e eventos
**Aprendo:** selecionar e alterar elementos; eventos; bubbling e capturing; delegação de eventos; `preventDefault`.

### M8. React: componentes, props e estado
**Aprendo:** JSX; componentes; props; `useState`; renderização de listas com `key`; eventos no React.

### M9. React: hooks e ciclo de render
**Aprendo:** quando o React renderiza de novo; `useEffect` e as dependências; `useMemo`, `useCallback` e `useRef`; hooks próprios.

### M10. React: dados e estado compartilhado
**Aprendo:** elevar o estado; Context; buscar dados com loading e erro; formulários controlados.

> [!note] Etapas 3 a 9
> Os módulos de cada etapa nascem nesta nota no começo da etapa, no mesmo formato, e com o meu aval.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Plano: [[geral-plano]]
- Decisão: [[geral-decisao-2026-12-02-formato-dos-modulos]]
- Regras: [[manual-da-orquestra]]
