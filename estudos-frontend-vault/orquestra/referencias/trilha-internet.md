---
aliases: [Trilha de Internet, Internet e fundamentos, Como a web funciona, Internet learning path]
tags: [carreira/entrevistas, estudos/programacao]
tipo: referencia
tema: treino
status: em-uso
criado: 2026-12-02
origem: Etapa 2 do [[geral-plano]], seção Internet do roadmap.sh/frontend, no Padrão de módulo de estudo (no Vault) e no [[formato-do-modulo]]
---
# 🌐 Trilha de Internet e Fundamentos

> [!tldr] Em uma linha
> Cinco módulos, do que mais cai em entrevista de frontend (HTTP e "o que acontece quando digito uma URL") ao que menos cai (TCP e UDP), fechando com a pergunta da URL respondida inteira.

É como **acompanhar uma encomenda**: o pedido tem regras (HTTP), o endereço vira coordenada (DNS), o pacote vai lacrado (HTTPS), alguém monta o que chegou (navegador) e, por baixo, há caminhões e estradas (rede).

---

## Ordem pela frequência
Ordem de quanto cada tema costuma aparecer em entrevista de frontend: interpretação da IA a partir do roadmap.sh e de guias de entrevista [a confirmar]. A IA revisa a lista "Perguntas que mais caem" de cada módulo na aula e cita a fonte quando houver.

| Módulo | Tema | Frequência |
|---|---|---|
| M0 | HTTP | muito alta |
| M1 | Como o navegador renderiza | muito alta |
| M2 | DNS, CDN e hospedagem | média |
| M3 | HTTPS e TLS | média |
| M4 | Rede por baixo e a pergunta da URL inteira | baixa (a síntese, alta) |

### M0. HTTP
**Aprendo:** requisição e resposta; métodos e idempotência; códigos de status por família; cabeçalhos mais comuns (`Content-Type`, `Authorization`, `Cookie`, `Set-Cookie`); cache (`Cache-Control`, `ETag`, `304`); cookies (`HttpOnly`, `Secure`, `SameSite`).
**Perguntas que mais caem:** P0.1 diferença entre GET e POST · P0.2 PUT contra PATCH, e o que é idempotente · P0.3 401 contra 403 · P0.4 como o cache HTTP funciona · P0.5 cookie contra localStorage.
- **O0.1** (guiada) Na Loja Pixel, a vitrine demora. Rode `curl -v https://lojapixel.com` [a IA troca por um site real] e diga o método, o status e o tipo do conteúdo. → P0.1
- **O0.2** A Loja Pixel precisa de 5 chamadas: listar produtos, criar pedido, trocar só o endereço do pedido, substituir o carrinho inteiro, cancelar o pedido. Dê método e status de sucesso de cada uma e diga quais podem ser repetidas sem efeito extra. → P0.1, P0.2
- **O0.3** Um usuário sem login abre "meus pedidos"; outro, logado, tenta abrir o painel de admin. Que status cada um recebe e por quê? → P0.3
- **O0.4** No DevTools de um site real, ache uma imagem que veio do cache ou com `304`. Explique, pelos cabeçalhos, como o navegador decidiu. → P0.4
- **Checagem C0:** o login da Loja Pixel guarda a sessão. Compare cookie `HttpOnly` e localStorage para isso, com o trade-off. Resposta falada. → P0.5
- **Bônus O0.B:** por que o HTTP/2 deixou de precisar juntar arquivos em um só.

### M1. Como o navegador renderiza
**Aprendo:** critical rendering path (HTML para DOM, CSS para CSSOM, render tree, layout, paint, composite); o que bloqueia a renderização; `<script>`, `defer` e `async`; reflow contra repaint; o papel do event loop em visão geral.
**Perguntas que mais caem:** P1.1 o que é o critical rendering path · P1.2 `defer` contra `async` · P1.3 reflow contra repaint · P1.4 por que o CSS bloqueia a renderização.
- **O1.1** (guiada) Grave o carregamento do Blog do Lan [ou de um site real] na aba Performance e aponte parsing, layout e paint. → P1.1
- **O1.2** A Loja Pixel tem 3 scripts: analytics, o app React e um chat de suporte. Escolha entre normal, `defer` e `async` para cada um. → P1.2
- **O1.3** Na vitrine, o card cresce ao passar o mouse. Para 4 jeitos de animar (`width`, `top`, `transform`, `background-color`), diga se custam reflow, repaint ou só composite, e qual usar. → P1.3
- **O1.4** O Blog do Lan mostra a página em branco por 2 s. O HTML tem o CSS no fim do `<body>` e o script no `<head>`. Diga o problema e a correção. → P1.4
- **Checagem C1:** explique o critical rendering path da vitrine da Loja Pixel, do HTML ao pixel. Resposta falada. → P1.1
- **Bônus O1.B:** o que é o preload scanner.

### M2. DNS, CDN e hospedagem
**Aprendo:** domínio e resolução (caches, recursivo, raiz, TLD, autoritativo); registros A, AAAA e CNAME; TTL; hospedagem estática, servidor e CDN.
**Perguntas que mais caem:** P2.1 como funciona o DNS · P2.2 o que é uma CDN e por que acelera · P2.3 onde hospedar uma SPA.
- **O2.1** (guiada) Consulte com `nslookup` os registros de um site real e diga se é A ou CNAME. → P2.1
- **O2.2** Ordene os passos da resolução de `lojapixel.com`, do navegador ao servidor autoritativo. → P2.1
- **O2.3** A Loja Pixel mudou de servidor, mas parte dos clientes ainda vê o site velho no dia seguinte. Explique pelo TTL. → P2.1
- **O2.4** Escolha onde hospedar a Loja Pixel (só arquivos estáticos) e o Blog do Lan: hospedagem estática com CDN ou servidor próprio, com o trade-off. → P2.2, P2.3
- **Checagem C2:** um cliente no Japão acha a Loja Pixel lenta. Explique o que uma CDN muda. Resposta falada. → P2.2
- **Bônus O2.B:** DNS over HTTPS.

### M3. HTTPS e TLS
**Aprendo:** por que HTTP puro é inseguro; chave simétrica e assimétrica de forma simples; handshake TLS; certificado e autoridade certificadora; HSTS. (XSS, CORS e CSRF ficam na etapa de Segurança.)
**Perguntas que mais caem:** P3.1 como o HTTPS funciona · P3.2 o que acontece no handshake TLS · P3.3 o que é um certificado.
- **O3.1** (guiada) Abra o certificado de um site real e leia emissor, validade e domínio. → P3.3
- **O3.2** Ordene, de forma simples, os passos do handshake da Loja Pixel. → P3.2
- **O3.3** O navegador avisa "não seguro" na Loja Pixel em dois casos: certificado vencido e certificado de `lojapixel.net`. Explique cada um. → P3.3
- **O3.4** Um cliente digita `http://lojapixel.com` num Wi-Fi público. Diga o risco e o que o HSTS faz. → P3.1
- **Checagem C3:** explique, sem jargão, como o HTTPS protege a senha do login da Loja Pixel. Resposta falada. → P3.1, P3.2
- **Bônus O3.B:** por que o TLS usa os dois tipos de chave.

### M4. Rede por baixo e a pergunta da URL
**Aprendo:** cliente e servidor; IP e porta; TCP contra UDP; latência contra largura de banda; HTTP/3 e QUIC em visão geral.
**Perguntas que mais caem:** P4.1 TCP contra UDP · P4.2 o que acontece quando digito uma URL e aperto Enter.
- **O4.1** (guiada) Rode `tracert` até um site real e explique o que cada linha mostra. → P4.2
- **O4.2** Para o vídeo ao vivo do lançamento da Loja Pixel, o download da nota fiscal e o chat de suporte, diga TCP ou UDP, com o trade-off. → P4.1
- **O4.3** No DevTools, ache o IP remoto e a porta de uma requisição da Loja Pixel [ou de um site real]. Por que 443? → P4.2
- **O4.4** A vitrine tem 20 fotos pequenas e carrega devagar numa conexão rápida. Explique por latência e largura de banda. → P4.1
- **Checagem C4:** "O que acontece quando digito `lojapixel.com` e aperto Enter?", ligando M0 a M4. Resposta falada de até 3 min. → P4.2
- **Bônus O4.B:** por que o HTTP/3 roda sobre UDP.

> [!tip] Quando abrir esta nota
> No começo de cada sessão da etapa 2, para ver o módulo da vez, e no fechamento, para marcar a checagem.
> → Commit: `internet`

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** Ordem pela frequência: HTTP e navegador primeiro, rede por baixo no fim.
* **Ponto 2:** Toda questão usa a Loja Pixel ou o Blog do Lan e aponta a pergunta que prepara (→ P).
* **Ponto 3:** Erro comum: decorar códigos de status sem saber explicar o porquê de cada um.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Relacionadas: [[formato-do-modulo]], [[geral-plano-registro]], [[geral-plano]]
- Próxima: [[geral-plano-registro]]
