---
aliases: [Esqueleto da sessão de estudo, Como roda um módulo do frontend, Cenários fixos do frontend, Study session format]
tags: [carreira/entrevistas, estudos/programacao]
tipo: referencia
tema: treino
status: em-uso
criado: 2026-12-02
origem: [[geral-decisao-2026-12-02-formato-dos-modulos]]; regras fixas no Padrão de módulo de estudo e layout na Estrutura padrão da aula (no Vault)
---
# 🧱 Formato do Módulo (Estudos Frontend)

> [!tldr] Em uma linha
> As regras fixas estão no **Padrão de módulo de estudo**, e o layout das mensagens está na **Estrutura padrão da aula** (no Vault). Aqui ficam só as escolhas deste cofre: o esqueleto da sessão, quantas questões e os cenários fixos.

É como **a planilha de treino da academia**: o método do personal é o mesmo para todo aluno (o padrão do Vault), mas a ficha diz os exercícios, as séries e o tempo de cada um (esta nota).

---

## Esqueleto do módulo (duas sessões de até 4 blocos)
Toda aula segue o PARE: Planejar, Absorver, Revisar/Praticar e Ensinar. As regras estão no Padrão de módulo de estudo e em Metodologia de estudo - Ciclo e blocos (no Vault). Cada bloco tem 15 min de foco, no Pomodoro Curto 15-5 (no Vault).

**Sessão 1: a aula**

| Bloco | PARE | O que acontece |
|---|---|---|
| 1 | Planejar e Absorver | A IA resume o módulo anterior em 3 linhas. Depois envia a abertura no layout padrão, com as 5 questões e as metas, e mostra as "Perguntas que mais caem". No M0 da trilha, a pergunta da abertura pode ser "o que você já sabe deste tema?". Eu começo a leitura, um item por mensagem |
| 2 | Absorver | Termino os itens do "Aprendo". No fim, fecho o material e escrevo o que lembro |
| 3 | Revisar/Praticar | Exercício de fixação com o material fechado, e correção com o motivo |
| 4 | Ensinar | Escrevo a aula no `caderno-vault`, como para quem nunca viu. A IA aponta no chat onde ficou confuso |

**Sessão 2: as questões**

| Bloco | O que acontece |
|---|---|
| 1 | Questão 1, guiada, feita junto |
| 2 | Questões 2 e 3, feitas por mim |
| 3 | Questão 4, feita por mim |
| 4 | Questão 5 (checagem) e a resposta falada: primeiro em partes e sem relógio, depois a versão curta |
| 5 min finais | Fechamento: 1 pergunta-relâmpago, linhas do [[geral-plano-registro]], cada "Pergunta que mais cai" em Não sei, Sei ou Posso ensinar, meta do módulo atualizada e o próximo módulo |

- **Cada item da aula:** uma mensagem por item, no layout de item da Estrutura padrão da aula (no Vault).
- **Não coube na sessão:** continua na seguinte, do ponto em que parou. O Ensinar vem no fim da aula, não no fim do dia.
- **Bônus e extras:** vão para o estudo leve.
- **Bloco semanal de ensinar em voz alta:** a partir da semana 5, com um assunto de outro dia (Metodologia de estudo - Ciclo e blocos, no Vault). Conta como a resposta falada da semana.
- **Origem:** [[geral-decisao-2026-12-30-novo-padrao-de-estudo]].

## Layout das mensagens
O layout é igual ao da Estrutura padrão da aula e do Padrão de módulo de estudo (no Vault). A IA lê as duas notas antes de abrir uma aula. Ela copia o layout e troca só o conteúdo. Vale para a abertura, o item da aula, as metas e o rodapé ([[geral-decisao-2026-12-30-layout-das-aulas]]).

O que este estudo preenche no layout:
- **Ordem do módulo:** Abertura → Aula → Exercício de fixação → Ensinar → `Ox.1` a `Ox.4` → Checagem → Fechamento.
- **Etapas do rodapé:** Abertura · Aula · Fixação · Ensinar · `Ox.1–Ox.4` · Checagem · Fechamento.
- **Etapas da meta do módulo:** aula com exercício de fixação · Ensinar · as 5 questões · explicar sem olhar as "Perguntas que mais caem".
- **Passos da proposta que ficam de fora:** o 2º Ensinar e a pergunta de entrevista separada. A checagem falada já treina a entrevista.

## Quantidade
**5 questões por módulo: 4 operações e a checagem**, mais uma **bônus** (`Ox.B`). A barra de progresso tem 5 blocos.

## Onde se pratica
DevTools do navegador (Network, Elements, Performance, Application), terminal do Windows (`curl`, `nslookup`, `tracert`) ou um arquivo de código. A IA diz qual antes de cada questão.

## Cenários fixos
Reaproveitados por todas as trilhas, para comparar técnicas no mesmo problema:
- **Loja Pixel:** loja online em React (SPA) hospedada numa CDN em `lojapixel.com`, com a API em `api.lojapixel.com`, login com cookie de sessão e uma vitrine de 20 produtos com foto.
- **Blog do Lan:** blog estático (HTML e CSS puros) com 5 posts, sem login.

> [!tip] Quando abrir esta nota
> No começo de toda sessão, junto com o Padrão de módulo de estudo (no Vault) e a trilha da etapa.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** Regras fixas e layout no Vault; aqui, só esqueleto, quantidade e cenários.
* **Ponto 2:** Duas sessões por módulo: a aula, que termina no Ensinar, e as 5 questões (a 5ª é a checagem), mais uma bônus.
* **Ponto 3:** Erro comum: inventar cenário novo a cada questão; use a Loja Pixel e o Blog do Lan.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Relacionadas: [[geral-plano-registro]], [[geral-decisao-2026-12-02-formato-dos-modulos]], [[geral-decisao-2026-12-30-novo-padrao-de-estudo]], [[geral-decisao-2026-12-30-layout-das-aulas]]
- Próxima: [[trilha-internet]]
