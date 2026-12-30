---
aliases: [Trilha de Engenharia de Software, Módulos do estudo, Software engineering learning path]
tags: [estudos/programacao, carreira/entrevistas]
tipo: referencia
tema: treino
status: em-uso
criado: 2026-12-30
origem: Proposta da IA com aval do humano em 2026-12-30, no Padrão de módulo de estudo (no Vault)
---
# 🧱 Trilha Didática de Engenharia de Software

> [!tldr] Em uma linha
> 6 módulos, um por tema, para eu explicar decisões técnicas em entrevista.

É como **um curso de culinária**: cada módulo é um prato, e no fim eu explico a receita sem olhar. O layout das mensagens e as regras das aulas moram no Vault ([[geral-decisao-2026-12-30-apresentacao-das-aulas]]). Aqui fica só o que é deste estudo.

## Módulos

| Módulo | Tema | Situação |
|---|---|---|
| M1 | POO e SOLID | Em andamento |
| M2 | Código limpo e refatoração | A detalhar no começo do módulo |
| M3 | Padrões de projeto | A detalhar no começo do módulo |
| M4 | Testes | A detalhar no começo do módulo |
| M5 | Arquitetura | A detalhar no começo do módulo |
| M6 | System design básico | A detalhar no começo do módulo |

A ordem está em [[geral-decisao-2026-12-30-roteiro]]. No começo de cada módulo, a IA propõe as aulas e as questões, e eu aprovo.

## Passos do módulo

Abertura → aulas (itens → exercício de fixação → Ensinar) → questões → checagem → pergunta de entrevista → fechamento.

## M1. POO e SOLID

**Linguagem dos exemplos:** TypeScript.

### Aprendo

| Aula | Itens | Temática |
|---|---|---|
| Aula 1 | Encapsulamento e abstração | Uma cafeteria |
| Aula 2 | Herança, polimorfismo e composição | A definir na aula |
| Aula 3 | SOLID, letras S, O e L | A definir na aula |
| Aula 4 | SOLID, letras I e D, e quando não aplicar | A definir na aula |

### Perguntas que mais caem

| ID | Pergunta | Fonte |
|---|---|---|
| P1 | Quais são os pilares da POO? Dê exemplos. | Escolha da IA |
| P2 | Qual a diferença entre interface e classe abstrata? | [Relato no Glassdoor](https://www.glassdoor.com.br/Entrevista/hat-is-the-difference-between-abstract-and-interface-in-C-What-are-access-modifiers-in-C-Explain-Dependency-Injection-QTN_8419305.htm) |
| P3 | O que é SOLID? | [Relato no Glassdoor](https://www.glassdoor.com.br/Entrevista/Do-you-know-what-SOLID-stands-for-QTN_5768855.htm) |
| P4 | O que é injeção de dependência e para que serve? | O mesmo relato da P2 |
| P5 | Quando usar composição em vez de herança? | Escolha da IA |

### Questões

| Questão | O que ela pede | Prepara |
|---|---|---|
| O1.1 (guiada) | Corrigir uma classe que aceita dados inválidos | → P1 |
| O1.2 | Incluir um tipo novo sem mexer no código que já funciona | → P1, P2, P3 |
| O1.3 | Consertar uma classe filha que quebra o sistema | → P3, P5 |
| O1.4 | Reorganizar uma classe que faz coisas demais e é difícil de testar | → P3, P4 |
| C1 (checagem) | Ler um código novo, apontar os problemas e dizer o que eu não mudaria | → todas |

> [!tip] Quando abrir esta nota
> No começo de cada sessão, para ver o módulo e a aula da vez.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** O layout vem do Vault, e o conteúdo vem daqui.
* **Ponto 2:** Cada módulo é detalhado só quando começa.
* **Ponto 3:** Erro comum: usar um problema das questões como exemplo da aula.

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Decisões: [[geral-decisao-2026-12-30-apresentacao-das-aulas]], [[geral-decisao-2026-12-30-roteiro]]
- Relacionadas: [[geral-plano]], [[geral-contexto]]
