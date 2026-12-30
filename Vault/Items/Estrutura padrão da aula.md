---
aliases: [Esqueleto da aula, Como montar uma aula, Lesson structure, Estrutura de aula para outros cofres]
tags: [estudos/programacao, ferramentas/obsidian]
tipo: procedimento
status: em-uso
criado: 2026-12-30
origem: Estrutura usada na abertura do M1 do estudos-leetcode-vault, generalizada a meu pedido em 2026-12-30, sem a parte própria do LeetCode
---
# 🎬 Estrutura Padrão da Aula

> [!tldr] Em uma linha
> A ordem e o formato de toda aula, para qualquer cofre de estudo montar a sessão do mesmo jeito.

É como **o roteiro de um programa de TV**: os quadros vêm sempre na mesma ordem, e só o assunto muda. Aqui ficam a ordem e o formato das mensagens. As regras de conteúdo, os layouts das metas e o rodapé moram no [[Padrão de módulo de estudo]].

> [!tip] Quando abrir esta nota
> Ao criar um cofre de estudo, ao ajustar um que já existe e antes de abrir uma aula.

## 📨 O que eu colo na conversa do outro cofre

```text
Leia pela Obsidian CLI, no cofre Vault, as notas "Estrutura padrão da aula" e "Padrão de módulo de estudo". Compare com o esqueleto da sessão deste cofre e mostre só o que falta ou conflita. Mantenha a trilha, a ordem dos módulos, o registro e o que é próprio deste estudo. Antes de gravar, espere o meu aval.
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

## 💬 Formato das mensagens

**Abertura, nesta ordem**
1. Uma frase com o que será aprendido e a temática das analogias.
2. A ordem do módulo, em uma linha.
3. A tabela das questões, com o que cada uma pede.
4. As metas, nos layouts obrigatórios.
5. No máximo uma pergunta, que não segura a aula.
6. O rodapé completo.

**Cada item da aula, nesta ordem**

```markdown
### 1️⃣ Item 1 de 5: <nome do item>

**O que é:** <frase literal: o que é e para que serve>

**Exemplo:** <caso concreto e pequeno>

**Analogia:** <a temática da aula, ligada parte a parte>

**Limite da analogia:** <onde ela deixa de valer>

📝 *O que o código faz:* <explicação curta, antes do código>
<código ou a forma do tema, como a consulta>

⚡ **Por quê:** <que problema a técnica resolve e quanto custa>

**Erros comuns:** <um ou dois, com o motivo>

**Como cai no teste:** <pergunta típica, pegadinha, resposta-modelo e o que derruba>

<convite para perguntar e o que escrever para seguir>
```

O rodapé curto fecha a mensagem. Quando ajudar, mostre o mesmo exemplo sem a técnica e com ela, para comparar.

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
