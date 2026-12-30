# 🧠 The Mind Hub

> Um lugar para guardar o que eu sei e penso, dividido em vários segundos cérebros.

Pense numa **estante com vários cadernos**. São três tipos de caderno: o da minha vida, o das minhas anotações de estudo e um para cada projeto. A estante é este repositório. Os cadernos são os cofres do [Obsidian](https://obsidian.md).

## 🗺️ Mapa de cofres

Qual memória abrir para cada projeto:

| Cofre | Projeto | Para quê | Quando abrir |
|---|---|---|---|
| `Vault/` | Minha vida | Quem eu sou, como eu funciono, meus estudos e padrões que valem para todos os projetos | Rotina, perfil, estudos, padrão de commit |
| `stonebid-vault/` | StoneBid | Regras de negócio, decisões e estudos do projeto | Antes de trabalhar no StoneBid |
| `myHarness-vault/` | MyHarness | Roteiro, decisões, diários e bugs do app desktop que governa agentes do Claude CLI | Antes de trabalhar no MyHarness ou no repositório `my-harness` |
| `estudos-fullstack-vault/` | Estudos Full Stack | Roteiro e notas de estudo da stack full stack do roadmap.sh, com foco em entrevistas técnicas | Antes de estudar full stack nos blocos de Programação |
| `estudos-backend-vault/` | Estudos Backend | Roteiro de estudo da stack backend do roadmap.sh, com foco em entrevistas técnicas | Antes de um bloco de Programação dedicado a backend |
| `estudos-frontend-vault/` | Estudos Frontend | Roteiro de estudo da stack frontend do roadmap.sh, com foco em entrevistas técnicas | Antes de um bloco de Programação dedicado a frontend |
| `estudo-software-engineer-vault/` | Estudos Software Engineer | Base geral de engenharia de software, com foco em entrevistas técnicas | Antes de um bloco de Programação dedicado a engenharia de software |
| `estudos-leetcode-vault/` | Estudos LeetCode | Trilha didática das 15 técnicas de LeetCode, com treino de quando aplicar cada uma, para entrevistas técnicas | Antes de um bloco de Programação dedicado a LeetCode |
| `concurseiro-vault/` | Concurseiro | Mapa e previsão de concursos no Maranhão, decisões e estudo pela banca com questões do QConcursos | Antes de estudar para concurso ou refazer a varredura de editais |
| `caderno-vault/` | Caderno de estudos | Anotações que eu mesmo escrevo, de qualquer projeto de estudo, com painel para revisar | Ao anotar ou revisar um estudo |

> Regra: cofre novo só para **projeto novo** ou **estudo com plano** (perfil estudo). Estudo solto fica no `Vault/`, e estudo de um projeto fica no cofre dele. Anotação minha, de qualquer estudo, fica no `caderno-vault/`.

## ➕ Novo cofre

1. Na raiz: `python Vault/Modelos/Orquestra/cofre.py criar nome-do-cofre --projeto "Nome" --para-que "meia frase" --repo LINK`. O script monta a estrutura `orquestra/`, o `CLAUDE.md`, o mapa e o contexto geral.
2. Preencho o contexto geral e rodo `python Vault/Modelos/Orquestra/cofre.py verificar nome-do-cofre` até dar zero ERRO.
3. Adiciono **uma linha** no Mapa de cofres acima.
4. Faço dois commits: um para o cofre e outro para este README.

O passo a passo completo está nas notas **Criar um novo cofre**, **Atualizar a memória** e **Registrar cofre no README**, dentro do `Vault/`.

## 🧭 Como cada cofre funciona

- Cada cofre tem um `CLAUDE.md` na raiz: o índice que os agentes de IA leem primeiro, com as etapas vitais.
- O `Vault/` guarda as notas em `Items/` e os mapas em `MOCs/`, e começa pela nota **Home**.
- Cofres de projeto usam a estrutura `orquestra/` (contexto, plano, decisões, bugs e diários) e começam por `MOCs/moc-orquestra.md`. As regras estão no **Manual da Orquestra**.
- As regras de escrita estão no **Manual do Meu Cérebro no Obsidian**.
- O `caderno-vault/` é diferente: eu escrevo nele, sem `orquestra/` e sem `cofre.py`. Começa pela página **Início**.
- Toda escrita num cofre termina com `cofre.py verificar` com zero ERRO, menos no `caderno-vault/`.
- Minhas tarefas não moram aqui: ficam no TickTick. Tarefas de agente ficam no plano de cada funcionalidade.

## 🌿 Commits

Formato único: `{emoji} {tipo}(escopo): Descrição`. A regra completa está na nota **Padrão de commit**, dentro do `Vault/`.

Os cofres não têm `.git` próprio: os commits são feitos da raiz deste repositório. Ver **Commitar no the-mind-hub**.
