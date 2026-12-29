# caderno-vault: guia para agentes

Caderno de estudo do humano. **Quem escreve as aulas é o humano. A IA escreve só nas notas de meta.** Este cofre é diferente dos outros: sem `orquestra/`, sem `cofre.py`, sem MOC e sem o esqueleto do Manual do Cérebro.

## Leitura
- Leia e busque pela Obsidian CLI, com `vault="caderno-vault"`. Busque primeiro e leia só a nota indicada.

## Estrutura
- O caderno é generalista: serve para **qualquer projeto de estudo**, não só para concurso.
- Cada pasta é um projeto de estudo. Dentro dele ficam as matérias (opcional) e os módulos: `Concurso/Português/Interpretação de textos`. A nota fica na pasta do módulo, e o nome dela é o título da aula. Sem projeto certo, vai para `Outros estudos`.
- `Início.md`: página de entrada. `Painel.base`: cartões por projeto. `Metas.base`: metas gerais e dos módulos. `Modelos/`: `Aula`, `Meta geral` e `Meta do módulo`. `Imagens/`: fotos e desenhos.
- Projeto novo: a pasta já aparece na visão `Todos os projetos`. Quando o humano pedir, crie também a visão dele no `Painel.base` e o link no `Início.md`.

## A nota de aula
O humano escreve **um só tipo de nota: a aula**, por escolha dele. É breve, porque serve para revisar. Ele a escreve no bloco Ensinar, no fim da aula, com a Técnica Feynman. A IA lê depois e aponta no chat onde ficou confuso, sem mexer no texto.
- `pergunta-chave`: no topo. Pergunta curta que faz o humano lembrar rápido da aula já vista e do que aprendeu nela. Use algo marcante da própria aula. Aparece no cartão da aula.
- `## 🗣️ Explico com minhas palavras`: de 3 a 5 linhas sobre a aula recém-estudada, em palavras simples, com um exemplo do humano.
- `## ✨ Pontos de interesse e ideias`: opcional, de 1 a 3 itens. Só o humano escreve. Não transforme em tarefa.
- `aprendizado`: opcional. Valores: `não sei`, `sei`, `posso ensinar` ou vazio. Preencha só com pedido, a partir de um fato que o humano contou. Não cobre e não pergunte por ele. Os fatos estão na nota "Metodologia de estudo AuDHD", no cofre `Vault`.
- `data`: preenchida pelo modelo. A aula aparece sozinha em `Aulas da semana` (7 dias) e `Aulas do mês` (31 dias).
- `revisões` e `última-revisão`: preenchidas pelo humano na lista `Revisar hoje`. A aula volta em 1, 3, 7, 15 e 30 dias. Não lembrou: `revisões` vai para 0. Depois da quinta, a aula sai da lista.
- `Revisar hoje` começa em 2027-01-11 com o concurso. Nos outros estudos, só entram aulas depois de 2027-02-26.

Seção vazia é normal. Modelo ou seção nova, só com pedido do humano.

## As notas de meta
São as únicas notas em que a IA escreve sem pedido, por decisão do humano em 2026-12-29. Método SMART.
- **`Meta geral - <Estudo>`**, na pasta do estudo: meta grande, meta do ciclo (até 6 meses), progresso, pontos fortes, pontos a melhorar e calendário. A IA atualiza na revisão do mês. Estudo novo ganha a sua na primeira sessão.
- **`Meta - <Módulo>`**, na pasta do módulo: a IA propõe no começo do módulo, com as etapas. O humano adiciona, tira ou muda, e só então a nota é criada. A IA atualiza depois de cada aula.
- Ao atualizar, mude junto a barra, `feitas`, `ritmo`, "Falta" e o calendário. Módulo concluído avança a Meta geral.
- `ritmo`: `dentro do plano` ou `ajustar data`. Em `ajustar data`, proponha uma data nova. Nunca conte dias de atraso.
- `situação`: `não iniciada`, `em andamento` ou `concluída`. O prazo só conta depois que o humano começa o estudo.
- A meta mede o que o humano faz, nunca nota de prova, aprovação ou resposta de empresa.
- Os fatos vêm do cofre de cada estudo (progresso e registro) e do que o humano contou. Não invente.

## Quando o humano pedir cabeçalho e rodapé
1. **Cabeçalho:** preencha `pergunta-chave` (uma pergunta curta, até 60 caracteres, para caber no cartão).
2. **Corpo:** deixe as seções do modelo vazias para o humano. Se já houver texto, **não mude nada nele**. Escreva no corpo só com pedido claro.
3. **Rodapé:** em `## 🔗 Ver também`, ponha de 1 a 4 links para notas que **já existem** aqui. Busque antes. Mantenha o link `[[Início]]` por último.

## Escrita
- Português simples, frase curta e literal, sem cobrança e sem contagem de atraso.
- Nome do arquivo: o título da aula, com acentos, sem emoji e sem os caracteres `# ^ [ ] | \ / :`.
- Tarefa vai para o TickTick. Registro de questões e histórico de aulas ficam no cofre de cada estudo; as notas de meta mostram só o resumo. O campo `aprendizado` descreve o assunto da nota, nunca a pessoa, e não vira score, meta nem contagem.
- Não apague nem renomeie nota sem confirmação. Não instale plugin sem pedido.
