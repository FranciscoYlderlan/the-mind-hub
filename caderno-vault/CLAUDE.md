# caderno-vault: guia para agentes

Caderno de estudo do humano. **Quem escreve é o humano.** Este cofre é diferente dos outros: sem `orquestra/`, sem `cofre.py`, sem MOC e sem o esqueleto do Manual do Cérebro.

## Leitura
- Leia e busque pela Obsidian CLI, com `vault="caderno-vault"`. Busque primeiro e leia só a nota indicada.

## Estrutura
- O caderno é generalista: serve para **qualquer projeto de estudo**, não só para concurso.
- Cada pasta é um projeto de estudo. Dentro dele, cada subpasta é um tópico, como `Concurso/Direito`. Tópico é opcional e só o humano decide. Sem projeto certo, a nota vai para `Outros estudos`.
- `Início.md`: página de entrada. `Painel.base`: cartões por projeto. `Modelos/`: um modelo por tipo de anotação. `Imagens/`: fotos e desenhos.
- Projeto novo: a pasta já aparece na visão `Todos os projetos`. Quando o humano pedir, crie também a visão dele no `Painel.base` e o link no `Início.md`.

## Tipos de anotação
| Modelo | `tipo` | Para quê |
|---|---|---|
| Aula | `aula` | O que foi visto no dia. Não volta na revisão |
| Assunto | `assunto` | Uma ideia só, para revisar. É o tipo principal |
| Tipo de questão | `questão` | Um jeito de cobrar que se repete: banca, LeetCode ou entrevista |
| Dúvida | `dúvida` | Pergunta e resposta. `resumo` vazio significa dúvida aberta |
| Revisão rápida | `revisão` | Uma tela só, para reler um tema em 1 minuto. Junta o essencial de várias notas |
| Nota livre | sem tipo | O que não cabe nos outros |

Nenhum modelo é obrigatório, e seção vazia é normal. Modelo novo, só com pedido do humano.

## Quando o humano pedir cabeçalho e rodapé
1. **Cabeçalho:** preencha `pergunta` (até 60 caracteres, para caber no cartão) e `resumo` (uma frase simples, até 60 caracteres). Os modelos Aula e Revisão rápida não têm `pergunta`.
2. **Corpo:** deixe as seções do modelo vazias para o humano. Se já houver texto, **não mude nada nele**. Escreva no corpo só com pedido claro.
3. **Rodapé:** em `## 🔗 Ver também`, ponha de 1 a 4 links para notas que **já existem** aqui. Busque antes. Mantenha o link `[[Início]]` por último.
4. `revisar`: preencha só com pedido. Valores: `semana`, `mês`, `guardada` ou vazio.

## Escrita
- Português simples, frase curta e literal, sem cobrança e sem contagem de atraso.
- Nome do arquivo: o assunto, com acentos, sem emoji e sem os caracteres `# ^ [ ] | \ / :`.
- Tarefa vai para o TickTick. Registro de questões e progresso ficam no cofre de cada estudo.
- Não apague nem renomeie nota sem confirmação. Não instale plugin sem pedido.
