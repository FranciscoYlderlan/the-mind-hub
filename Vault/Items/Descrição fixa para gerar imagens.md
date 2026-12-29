---
aliases: [Prompt de imagem, Prompt padrão das imagens, Image generation prompt, Texto que colo no gerador]
tags: [ferramentas/obsidian]
tipo: procedimento
status: em-uso
criado: 2026-12-29
origem: Guias de prompt da OpenAI e do Google, com meu aval em 2026-12-29
---
# 🖼️ Descrição Fixa para Gerar Imagens

> [!tldr] Em uma linha
> Colo a descrição fixa, preencho cinco linhas em português e gero a imagem no meu padrão.

É como **a forma do bolo**: a forma é sempre a mesma, e eu só troco a massa. As cores e as regras estão no [[Padrão visual das imagens de estudo]].

> [!note] Passo a passo
> 1. Copie a descrição fixa, sem mudar nada.
> 2. Preencha a parte que muda e cole na mesma mensagem.
> 3. Gere a imagem em 4:3.
> 4. Confira as cores, o laranja, os rótulos e a leitura em tamanho pequeno.
> 5. Se algo saiu errado, use uma frase de correção por vez.
> 6. Guarde uma imagem boa e anexe nas próximas, só como referência de estilo.

## 1. Descrição fixa

```text
Create one educational illustration. The content is described in Portuguese elsewhere in this message; draw that content in the style below.

SCENE: One idea, shown literally through a concrete everyday action or example. One main object or action plus up to two supporting elements that help explain it. Light, friendly mood. Objects only; when the description asks for a person, draw one simple full-body figure (one per side in a comparison) whose action carries the meaning.

STYLE: Flat, simplified 2D illustration, recognizable objects, solid color fills, one dark outline of uniform thickness around everything.

COLORS: Exactly four flat colors. Plain opaque warm cream background #F5EFE3 (about 60%). Soft dusty blue #8DB3CC for main shapes (25%). Dark slate blue #2F3A45 for outlines, lettering and neutral details (10%). Burnt orange #D2622B (5%) on a single element, the one named in "Destaque", placed centrally or clearly isolated. Objects with typical colors are recolored dusty blue or cream.

LAYOUT: Horizontal 4:3, wide equal margins, read left to right. Use the requested format: single scene; side-by-side comparison, two halves with identical structure and orange only on the difference; or sequence of up to three steps.

TEXT: The only lettering is the words in quotation marks after "Rótulos", copied exactly in Brazilian Portuguese, in large plain sans-serif (at least 4% of image width), beside their element. With no labels given, the image is free of letters and numbers.
```

## 2. A parte que muda

```text
Ideia: [o que quero lembrar, em 1 frase]
Formato: [cena única | comparação | sequência de 2 ou 3 passos]
Cena: [objeto principal + até 2 apoios; na comparação, "Esquerda: … Direita: …"]
Destaque: [o único elemento em laranja]
Rótulos: ["palavra", "palavra"] ou nenhum
```

## 3. Exemplo: anular e revogar um ato

```text
Ideia: anula-se o ato que já nasceu ilegal; revoga-se o ato legal que deixou de ser conveniente.
Formato: comparação
Cena: a mesma barraca de feira, com o mesmo papel de autorização em branco preso na frente, nos dois lados. Esquerda: a barraca está montada em cima de uma rampa de acesso para cadeira de rodas e bloqueia a passagem. Direita: a barraca está em uma calçada livre, e ao lado dela começou uma obra, com um buraco cercado por uma barreira simples.
Destaque: a rampa bloqueada, no lado esquerdo
Rótulos: "anular" no lado esquerdo, "revogar" no lado direito
```

## 4. Frases de correção

| O que saiu errado | O que eu escrevo |
|---|---|
| Cor a mais | Mude apenas as cores: use só as quatro da paleta, com o laranja somente em [destaque]. Mantenha o resto igual. |
| Palavra errada | Mude apenas o texto: o rótulo deve ser exatamente "[palavra]". Mantenha o resto igual. |
| Coisa demais | Deixe apenas [objeto], [apoio 1] e [apoio 2]. Mantenha estilo e cores iguais. |

> [!warning] Armadilhas
> - O gerador pode variar os tons. O código da cor ajuda, mas não garante.
> - O texto errou duas vezes? Gere sem rótulos e escreva a legenda na nota.
> - Em 2026-12-29, a descrição ainda não tinha sido testada em um gerador.

> [!tip] Quando abrir esta nota
> No bloco Ensinar, se eu quiser uma imagem para o resumo do caderno-vault.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** A descrição fixa nunca muda. Só mudam as cinco linhas.
* **Ponto 2:** O inglês é escolha prática. A minha parte continua em português.
* **Ponto 3:** Erro comum: pedir duas ideias na mesma imagem.

### 🔗 Conexões
- Mapa: [[MOC Perfil]]
- Relacionadas: [[Metodologia de estudo - Ciclo e blocos]], [[Metodologia de estudo AuDHD]]
- Fontes: [guia da OpenAI](https://developers.openai.com/api/docs/guides/image-prompting.md), [guia do Google](https://aistudio.google.com/docs/image-generation)
- Próxima: [[Padrão visual das imagens de estudo]]
