---
aliases: [Esqueleto da aula, Layout da aula, Lesson structure, Estrutura de aula para outros cofres]
tags: [estudos/programacao, ferramentas/obsidian]
tipo: procedimento
status: em-uso
criado: 2026-12-30
origem: Estrutura usada na abertura do M1 do estudos-leetcode-vault, generalizada a meu pedido em 2026-12-30, sem a parte própria do LeetCode
---
# 🎬 Estrutura Padrão da Aula

> [!tldr] Em uma linha
> A ordem e o layout de toda aula, para qualquer cofre de estudo montar a sessão com a mesma aparência.

É como **o roteiro de um programa de TV**: os quadros vêm sempre na mesma ordem, e só o assunto muda. Aqui ficam a ordem e o layout das mensagens. As regras de conteúdo, os layouts das metas e o rodapé moram no [[Padrão de módulo de estudo]].

> [!tip] Quando abrir esta nota
> Ao criar um cofre de estudo, ao ajustar um que já existe e antes de abrir uma aula.

## 📨 O que eu colo na conversa do outro cofre

```text
Leia pela Obsidian CLI, no cofre Vault, as notas "Estrutura padrão da aula" e "Padrão de módulo de estudo". Quero que as aulas deste cofre sejam apresentadas do mesmo jeito: a estrutura (os oito passos do módulo, com o PARE) e o layout das mensagens de abertura, de item, das metas e do rodapé. Copie só a estrutura e o layout. O conteúdo, a trilha, as questões, o registro e as partes próprias continuam os deste estudo. Mostre a primeira mensagem de uma aula deste estudo já no layout, como amostra, e diga quais notas precisam mudar. Antes de gravar, espere o meu aval.
```

## 🧱 A ordem do módulo

| Passo | PARE | O que acontece |
|---|---|---|
| **1. Abertura** | Planejar | A IA diz o que será aprendido, a temática das analogias, a ordem do módulo e a lista das questões. Mostra a meta do módulo e, na primeira sessão, a Meta geral |
| **2. Aula** | Absorver | Um item do "Aprendo" por mensagem. No fim, eu fecho o material e escrevo o que lembro |
| **3. Exercício de fixação** | Revisar/Praticar | Curto, com o material fechado e sem nota. A correção traz o motivo |
| **4. 1º Ensinar** | Ensinar | Escrevo a aula no caderno-vault, com a Técnica Feynman. A IA aponta no chat onde ficou confuso |
| **5. Questões** | Revisar/Praticar | Uma por vez, na ordem da trilha. A 1ª é guiada: a IA pensa em voz alta comigo |
| **6. 2º Ensinar** | Ensinar | Escrevo quando usar cada técnica do módulo: a situação, a técnica e o motivo |
| **7. Pergunta de entrevista** | Revisar/Praticar | Respondo falando, primeiro em partes e sem relógio. A versão de 60 a 90 s vem depois |
| **8. Fechamento** | | Uma pergunta-relâmpago, as linhas do registro, o estado de cada "Pergunta que mais cai" e o próximo módulo |

- **Módulo com mais de uma aula:** repita os passos 2 a 4 em cada aula. O último Ensinar do módulo é o do passo 6.
- **Sem revisão antes da aula:** a sessão abre direto no Planejar.
- **Parei no meio:** a IA registra o ponto exato no "Onde parei", e a próxima sessão continua dali.
- **Pergunta de entrevista:** respeita o limite de uma resposta falada por semana. Se a semana já teve uma, ela passa para a próxima.

## 🎨 Layout das mensagens

**Regra para a IA:** copie o layout e troque só o que está entre `< >`. Mantenha os títulos, os emojis, os negritos, as tabelas e a ordem. O conteúdo é sempre o do próprio estudo.

**Abertura do módulo**

```markdown
**<Mx. Título>: abertura (Planejar)**

Hoje você aprende <o que será aprendido, em uma frase>. A temática de todas as analogias desta aula é **<temática>**.

**Ordem do módulo:** <os passos, em uma linha>

**As <N> questões:**

| Questão | O que ela pede |
|---|---|
| <código> (guiada) | <pedido, em uma linha> |
| <código> | <pedido, em uma linha> |

**Sua meta geral:** (só na primeira sessão)
<layout da Meta geral>

**Minha proposta de meta para o <Mx>:**
<layout da Meta do módulo>

**Uma pergunta, que não segura a aula:** <pergunta, com a minha recomendação>

---
<rodapé completo>
```

**Item da aula, um por mensagem**

```markdown
**Aula do <Mx>, parte <n>: <assunto>**

### 1️⃣ Item 1 de <total>: <nome do item>

**O que é:** <frase literal: o que é e para que serve>

**Exemplo:** <caso concreto e pequeno>

**Analogia:** <a cena, em uma frase>
- <parte da cena> é **<parte da técnica>**.
- <parte da cena> é **<parte da técnica>**.

**Limite da analogia:** <onde ela deixa de valer>

**Sem a técnica**

📝 *O que o código faz:* <explicação curta, antes do código>
<código ou a forma do tema, como a consulta>

**Com a técnica**

📝 *O que o código faz:* <explicação curta, antes do código>
<código ou a forma do tema, como a consulta>

⚡ **Por quê:** <que problema a técnica resolve e quanto custa>

**Erros comuns**
- <erro, com o motivo>

**Como cai no teste**
- **Pergunta típica:** <pergunta>
- **Pegadinha:** <pegadinha>
- **Resposta-modelo:** <resposta curta>
- **O que derruba:** <erro que elimina>

<convite para perguntar>. Quando estiver claro, escreva **"segue"** e vamos ao item 2: <nome>.

---
<rodapé curto>
```

- **Conceito que vem antes do item 1:** use um título `###` com emoji e uma tabela pequena, com a temática da aula numa coluna.
- **Sem comparação possível:** use um bloco de código só.

**Rodapé curto**

```markdown
---
`▱▱▱▱▱▱` 0 de 6 · ▶ **Aula** (item 1 de 5, Absorver)
**Agora:** <o que fazer> · **Depois:** <próximo passo>
```

O rodapé completo e os layouts das metas estão no [[Padrão de módulo de estudo]].

> [!warning] O que cada estudo define
> - **Decisão do próprio cofre, com o meu aval:** o número de questões, os cenários fixos, o tempo de cada passo e as partes próprias do tema.
> - **Parte própria entra dentro dos passos.** Ela não muda a ordem deles.
> - **Não copie do LeetCode:** a divisão das questões daquele estudo, o custo em cada linha, a ficha de raciocínio, os cenários e os códigos de erro. Eles valem só lá.
> - **Cofre novo** já nasce com esta estrutura. **Cofre que já existe** só muda com o meu aval, pela mensagem acima.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** Oito passos, sempre na mesma ordem, com o PARE por dentro.
* **Ponto 2:** Um item por mensagem: frase literal, exemplo, analogia, limite, código e como cai no teste.
* **Ponto 3:** Erro comum: copiar a parte própria de outro estudo junto com a estrutura.

### 🔗 Conexões
- Mapa: [[MOC Programação]]
- Regras de conteúdo: [[Padrão de módulo de estudo]], [[Metodologia de estudo - Ciclo e blocos]], [[Metodologia de estudo - Metas SMART]]
- Onde se aplica: [[Manual da Orquestra - Perfil estudo]], [[Criar um novo cofre]], [[Guia do novo padrão de estudo]]
- Próxima: [[Padrão de módulo de estudo]]
