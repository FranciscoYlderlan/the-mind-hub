---
aliases: [Esqueleto da aula, Layout da aula, Lesson structure, Estrutura de aula para outros cofres]
tags: [estudos/programacao, ferramentas/obsidian]
tipo: procedimento
status: em-uso
criado: 2026-12-30
origem: Estrutura usada na abertura do M1 do estudos-leetcode-vault, generalizada a meu pedido em 2026-12-30, sem os passos e as partes próprias do LeetCode
---
# 🎬 Estrutura Padrão da Aula

> [!tldr] Em uma linha
> O jeito de apresentar toda aula, para qualquer cofre de estudo usar o mesmo layout, com os próprios passos.

É como **o roteiro de um programa de TV**: a vinheta e o cenário são sempre os mesmos, e cada episódio tem os próprios quadros. Aqui fica o layout das mensagens. Os passos do módulo são uma proposta, e cada estudo define os seus. As regras de conteúdo, os layouts das metas e o rodapé moram no [[Padrão de módulo de estudo]].

> [!tip] Quando abrir esta nota
> Ao criar um cofre de estudo, ao ajustar um que já existe e antes de abrir uma aula.

## 📨 O que eu colo na conversa do outro cofre

```text
Leia pela Obsidian CLI, no cofre Vault, as notas "Estrutura padrão da aula" e "Padrão de módulo de estudo". Quero que as aulas deste cofre sejam apresentadas do mesmo jeito: o PARE em toda aula e o layout das mensagens de abertura, de item, das metas e do rodapé. O layout deve ser igual, e só o bloco do exercício e da questão muda conforme o tipo (múltipla escolha, certo ou errado, código, aberta) e a origem (real ou criada). Os passos do módulo que aparecem na nota são só uma proposta: nenhum é obrigatório, e você sugere os que combinam com este estudo. O conteúdo, a trilha, as questões, o registro e as partes próprias continuam os deste estudo. Mostre a primeira mensagem de uma aula deste estudo já no layout, como amostra, e diga quais notas precisam mudar. Antes de gravar, espere o meu aval.
```

## 🅿️ O que toda aula tem

| Etapa | Na apresentação da aula |
|---|---|
| **Planejar** | A IA abre com o que será aprendido e a tarefa |
| **Absorver** | Um item por mensagem. No fim, eu fecho o material e escrevo o que lembro |
| **Revisar/Praticar** | Exercício de fixação com o material fechado, e correção com o motivo |
| **Ensinar** | Escrevo a aula no caderno-vault, e a IA aponta no chat onde ficou confuso |

O detalhe do PARE está em [[Metodologia de estudo - Ciclo e blocos]].

## 💡 Proposta de passos do módulo

É um exemplo de como fazer, não uma regra. **Nenhum passo é obrigatório.** Cada estudo escolhe, tira, troca ou acrescenta passos, conforme o módulo.

| Passo sugerido | Para que serve | Como pode variar |
|---|---|---|
| **Abertura** | Dizer o que será aprendido e mostrar as metas | Mais curta, se o módulo já começou |
| **Aula** | Explicar um item por mensagem | Uma ou várias aulas no módulo |
| **Exercício de fixação** | Praticar o que acabou de ser ensinado | Prever, completar, comparar dois casos |
| **1º Ensinar** | Escrever a aula com as minhas palavras | Pode ser o único do módulo |
| **Questões** | Aplicar o que aprendi | Código, consulta, questão do QConcursos, projeto |
| **2º Ensinar** | Juntar tudo: quando usar cada parte e por quê | Pode não existir |
| **Pergunta de entrevista** | Treinar a resposta falada | Pode não existir, ou dar lugar a uma questão do QConcursos |
| **Fechamento** | Registrar e dizer o próximo passo | Com ou sem pergunta-relâmpago |

A IA propõe os passos que combinam com o módulo, e eu aprovo. O que não muda é o layout abaixo.

## 🎨 Layout das mensagens

**Abertura, item da aula, metas e rodapé são iguais em todos os estudos.** Passo que o módulo não tem não aparece na mensagem. O bloco do exercício e da questão muda conforme o tipo e a origem dela.

**Regra para a IA:** copie o layout e troque só o que está entre `< >`. Mantenha os títulos, os emojis, os negritos, as tabelas e a ordem. O conteúdo é sempre o do próprio estudo.

**Abertura do módulo**

```markdown
**<Mx. Título>: abertura (Planejar)**

Hoje você aprende <o que será aprendido, em uma frase>. A temática de todas as analogias desta aula é **<temática>**.

**Ordem do módulo:** <os passos deste estudo, em uma linha>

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

**Exercício ou questão, uma por mensagem**

O cabeçalho, o pedido e o rodapé são iguais. O miolo muda conforme o tipo.

```markdown
**<Exercício de fixação ou código da questão>: <assunto>**

**Origem:** <criada para esta aula, ou os dados da questão real>

<enunciado>

<miolo do tipo escolhido>

**Como responder:** <o formato da resposta>

---
<rodapé curto>
```

| Tipo | Miolo | Como responder |
|---|---|---|
| **Múltipla escolha** | Alternativas em lista: **A)**, **B)**, **C)**, **D)**, **E)**, na quantidade da prova | A letra e o motivo em uma frase. Sem motivo, ponha "?" |
| **Certo ou errado** | A afirmação a julgar | Certo ou Errado, e o motivo |
| **Código ou consulta** | Dados de entrada e saída esperada | O código e o resultado |
| **Aberta ou falada** | A pergunta, separada em partes | Uma resposta curta para cada parte |

**Origem da questão**
- **Real** (QConcursos, prova anterior, LeetCode): a IA busca na fonte e mostra código, banca ou site, órgão, ano e link, quando existirem.
- **Questão real nunca é inventada nem alterada.** Se a IA não achar, ela avisa.
- **Criada:** a IA escreve e diz que criou. Serve bem para o exercício de fixação.
- Cada estudo define onde usa cada origem.

**Correção, depois da minha resposta**

```markdown
**Resposta certa:** <letra, julgamento ou solução> · **A sua:** <a que eu dei>

**Por quê:** <a regra, em uma ou duas frases>

**As outras alternativas:** (só em múltipla escolha)
- **A)** <por que está errada>

---
<rodapé curto>
```

O gabarito só aparece depois da minha resposta.

**Rodapé curto**

```markdown
---
`▱▱▱▱▱▱` 0 de 6 · ▶ **Aula** (item 1 de 5, Absorver)
**Agora:** <o que fazer> · **Depois:** <próximo passo>
```

O rodapé completo e os layouts das metas estão no [[Padrão de módulo de estudo]].

> [!warning] O que cada estudo define
> - **Decisão do próprio cofre, com o meu aval:** os passos do módulo e a ordem deles, o número, o tipo e a origem das questões, os cenários fixos, o tempo e as partes próprias do tema.
> - **Módulo sem questões:** a tabela da abertura continua no layout e lista as atividades.
> - **Não copie do LeetCode:** a divisão das questões, o custo em cada linha, a ficha de raciocínio, os cenários e os códigos de erro. Eles valem só lá.
> - **Cofre novo** já nasce com este jeito de apresentar. **Cofre que já existe** só muda com o meu aval, pela mensagem acima.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** O layout é igual em todo estudo, e só o bloco da questão muda com o tipo. Nenhum passo do módulo é obrigatório.
* **Ponto 2:** Um item por mensagem: frase literal, exemplo, analogia, limite, código e como cai no teste.
* **Ponto 3:** Erro comum: tratar a proposta de passos como regra.

### 🔗 Conexões
- Mapa: [[MOC Programação]]
- Regras de conteúdo: [[Padrão de módulo de estudo]], [[Metodologia de estudo - Ciclo e blocos]], [[Metodologia de estudo - Metas SMART]]
- Onde se aplica: [[Manual da Orquestra - Perfil estudo]], [[Criar um novo cofre]], [[Guia do novo padrão de estudo]]
- Próxima: [[Padrão de módulo de estudo]]
