---
aliases: [Novo padrão de estudo, Como atualizar um cofre de estudo, Study vault migration guide, Reestruturar cofre de estudo]
tags: [estudos/programacao, ferramentas/obsidian]
tipo: procedimento
status: em-uso
criado: 2026-12-29
origem: Mudanças na metodologia com meu aval em 2026-12-29, reunidas a meu pedido para os outros cofres de estudo
---
# 🧳 Guia do Novo Padrão de Estudo

> [!tldr] Em uma linha
> O que mudou na metodologia em 2026-12-29 e como cada cofre de estudo se ajusta a ela.

É como **a circular que a escola manda para todas as turmas**: uma folha só, com o que mudou e o que cada turma faz. As regras completas moram nas notas ligadas aqui. Este guia só resume e aponta.

> [!tip] Quando abrir esta nota
> Quando eu for atualizar um cofre de estudo ou criar um novo.

## 📨 O que eu colo na conversa do outro cofre

```text
Leia pela Obsidian CLI, no cofre Vault, a nota "Guia do novo padrão de estudo" e siga a seção "Passo a passo do agente" neste cofre. Antes de gravar, mostre o que vai mudar e espere o meu aval.
```

## ✨ O que mudou

| Mudança | Em poucas palavras | Regra completa |
|---|---|---|
| **Não sei, Sei, Posso ensinar** | O nome é do assunto, nunca meu, e vem de um fato | [[Metodologia de estudo AuDHD]] |
| **Bloco semanal de ensinar** | Um assunto de outro dia, explicado em voz alta, a partir da semana 5 | [[Metodologia de estudo - Ciclo e blocos]] |
| **PARE em toda aula** | Planejar, Absorver, Revisar/Praticar e Ensinar | [[Metodologia de estudo - Ciclo e blocos]] |
| **Estrutura da aula** | O layout das mensagens da aula, igual em todo estudo. Os passos do módulo, cada estudo define | [[Estrutura padrão da aula]] |
| **Técnica Feynman** | No Ensinar: escrevo a aula no caderno-vault como para quem nunca viu | [[Metodologia de estudo - Ciclo e blocos]] |
| **Active Recall** | Fecho o material no fim do Absorver e nos exercícios | [[Metodologia de estudo AuDHD]] |
| **Repetição espaçada** | Cada aula volta em 1, 3, 7, 15 e 30 dias, nunca antes das aulas | [[Metodologia de estudo - Repetição espaçada]] |
| **Metas SMART** | Meta geral por estudo e meta por módulo, com progresso e calendário | [[Metodologia de estudo - Metas SMART]]. Formatos prontos: [[Padrão de módulo de estudo]] |
| **Pomodoro 15/5** | Continua igual, em todos os blocos | [[Pomodoro Curto 15-5]] |
| **Flowtime adaptado** | Até dois blocos juntos, uma vez por sessão, depois de 26/02/2027 | [[Metodologia de estudo - Pressão e opcionais]] |
| **Lembrete da técnica** | O rodapé da aula diz a técnica do momento, uma por vez | [[Padrão de módulo de estudo]] |

**O PARE por dentro**

| Etapa | Quem faz | O que acontece |
|---|---|---|
| **Planejar** | IA | Explica o que será aprendido na aula |
| **Absorver** | Eu | Leio ou assisto. No fim, fecho e escrevo o que lembro |
| **Revisar/Praticar** | Eu, com a IA | Faço os exercícios que já existem depois da aula e corrijo |
| **Ensinar** | Eu | Escrevo a revisão da aula no caderno-vault. A IA lê e aponta no chat onde ficou confuso |

## 🤖 Passo a passo do agente
1. Leia pela CLI o `CLAUDE.md` do cofre e as notas do `Vault` da tabela acima.
2. Busque no cofre o que contradiz o padrão novo: esqueleto da sessão, número de blocos, rodapé, revisão, fichas, envelopes, metas e resposta falada da semana.
3. Mostre ao humano uma lista curta: o que fica, o que muda e o que conflita. Espere o aval.
4. Com o aval, registre uma decisão em `funcionalidades/geral/`, pelo modelo do cofre. Cite as notas do `Vault` como texto, sem wikilink.
5. Ajuste o esqueleto da sessão para caber o bloco **Ensinar**, e a apresentação da aula pela [[Estrutura padrão da aula]]. Se o tempo estourar, a aula continua na próxima sessão, do ponto em que parou.
6. Reescreva no estado novo toda nota que cita a regra antiga e registre o antigo no `padroes`.
7. Confira a nota `Meta geral - <Estudo>` no `caderno-vault`. Revise a proposta com o humano na primeira sessão.
8. No começo de cada módulo, proponha a `Meta - <Módulo>`, uma pergunta SMART por vez. Mostre as metas nos formatos do [[Padrão de módulo de estudo]].
9. Rode o `cofre.py verificar` com zero ERRO e faça o commit do cofre.

**O que não fazer**
- Não copie as regras para o cofre. Ele aponta para as notas do `Vault`, para haver uma versão só.
- Não mude a trilha, a ordem dos módulos nem o registro que já existe.
- Não escreva nas aulas do `caderno-vault`. A IA escreve só nas notas de meta.
- Não ligue a repetição espaçada antes de 26/02/2027 fora do concurso.
- Não mexa em cofre concluído.

## 🗺️ Situação de cada cofre em 2026-12-29

| Cofre | Situação |
|---|---|
| `concurseiro-vault` | Atualizado |
| `caderno-vault` | Atualizado: metas gerais, lista Revisar hoje e modelos |
| `estudos-leetcode-vault` | Atualizado: recomeça pelo M1 |
| `estudos-backend-vault`, `estudos-frontend-vault`, `estudos-fullstack-vault` | Atualizado em 2026-12-30 |
| `estudo-software-engineer-vault` | Criado no padrão novo em 2026-12-30, com os 6 temas escolhidos |

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** Colo a mensagem pronta na conversa do cofre e dou o aval.
* **Ponto 2:** As regras moram nas notas do método. O guia só mostra o caminho.
* **Ponto 3:** Erro comum: atualizar vários cofres no mesmo dia. Um por vez.

### 🔗 Conexões
- Mapa: [[MOC Perfil]], [[MOC Programação]]
- Relacionadas: [[Metodologia de estudo AuDHD]], [[Manual da Orquestra - Perfil estudo]], [[Criar um novo cofre]], [[Plano da metodologia de estudo AuDHD]]
- Próxima: [[Metodologia de estudo AuDHD]]
