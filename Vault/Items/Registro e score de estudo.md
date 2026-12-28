---
aliases: [Score de estudo, Registro de desempenho, Agente avaliador, Study score log]
tags: [estudos/programacao, carreira/entrevistas]
tipo: conceito
status: em-uso
criado: 2026-12-02
origem: banco-mocado-plano-registro-sql do PrepBTG-vault (2026-11-06 a 2026-11-08), generalizado a pedido do humano em 2026-12-02
---
# 📝 Registro e Score de Estudo

> [!tldr] Em uma linha
> Cada questão de um [[Padrão de módulo de estudo|módulo]] vira uma linha de registro, e um agente avaliador usa a régua de autonomia para medir a minha **evolução** e escolher o próximo reforço. O score mede aprendizado, não aprovação.

É como **o caderno do personal trainer**: ele anota a carga e quanto precisou me ajudar em cada série. O número não me aprova nem reprova; mostra onde treinar mais. Medir o que eu fiz, e não o que errei, protege da [[Sensibilidade à rejeição]].

---

> [!note] Como registrar (a IA de treino entrega, o orquestrador grava)
> Uma linha por questão, no fechamento da sessão. Nada é apagado: refazer gera linha nova.
> - **Data** (e hora de início) · **Item** (`O3.4`, extra `X3.2`, checagem `C3`) · **Autonomia** · **Tentativas** · **Tempo** (minutos, sem cobrança) · **Erros** (códigos do catálogo do estudo) · **Nota da IA** (uma frase: o que ficou bom e o que faltou).
> - Cada estudo tem o próprio **catálogo de erros** (ex.: `SINTAXE`, `COND` condição do enunciado esquecida, `CONCEITO` conceito do domínio). Código novo entra quando nenhum descreve o erro.

> [!note] Autonomia
> | Código | Significa | Pontos |
> |---|---|---|
> | A | certo sozinho na primeira tentativa | 4 |
> | B | certo sozinho, depois de testar e corrigir | 3 |
> | C | certo com dica de degrau 1 ou 2 (onde olhar, qual técnica) | 2 |
> | D | certo com dica de degrau 3 (esqueleto ou exemplo parecido) | 1 |
> | E | precisou da solução (depois refaz uma variante) | 0 |
> | P | pulada; conta como feita no progresso | fora do score |

> [!note] Protocolo do agente avaliador
> Lê só o registro e a trilha; não conversa comigo. Roda a cada 3 módulos e quando eu pedir. No concurso, roda também na revisão do mês.
> 1. **Score do módulo (0 a 100):** soma dos pontos ÷ (4 × itens) × 100, só a **última** tentativa de cada item; checagem pesa 2; `P`, extras e variantes de mini-aula ficam fora.
> 2. **Evolução:** diferença de pontos entre a primeira e a última tentativa de um item refeito.
> 3. **Score geral:** média dos módulos, ponderada pelo número de itens.
> 4. **Erro recorrente:** código em 3 ou mais itens vira **mini-aula de 5 min** com variantes na sessão seguinte, e o tema volta em outro dia. A IA registra a causa: conteúdo, leitura ou pressa.
> 5. **Faixa:** < 50 **Reforço** (nova aula por outro ângulo e variantes antes de seguir) · 50 a 74 **Consolidação** (seguir, abrindo as 2 próximas sessões com 1 variante de um item C, D ou E) · 75 a 89 **Pronto**, confirmado quando um item volta em outro dia com A ou B · ≥ 90 **Domínio** (volta só como pergunta-relâmpago).
> 6. **Saída:** tabela (módulo, score, faixa), score geral, erros recorrentes e tratativa. O orquestrador grava em "Histórico de scores" e põe a tratativa no "Onde parei" do diário.

> [!info] Por que (perfil)
> A régua de autonomia e a pulada fora do score vêm da [[Sensibilidade à rejeição]]: erro não é nota. O registro escrito é a estrutura externa da [[Cegueira temporal]]: a evolução fica visível, não depende de eu lembrar.

> [!tip] Quando abrir esta nota
> Ao criar o registro de uma trilha nova e no fechamento de cada sessão de módulo.

### 🛠️ Resumo direto para o cérebro
* **Ponto 1:** A régua é **autonomia** (quanto precisei de ajuda), não acerto.
* **Ponto 2:** A evolução de um item refeito é o número que mostra aprendizado.
* **Ponto 3:** Erro comum: tratar o score como nota. Ele só escolhe o próximo reforço ([[Sensibilidade à rejeição]]).

### 🔗 Conexões
- Mapa: [[MOC Programação]]
- Relacionadas: [[Metodologia de estudo AuDHD]], [[Metodologia de estudo - Revisão com fichas]], [[Padrão de módulo de estudo]], [[Revisão antes da prova]], [[Manual da Orquestra - Perfil estudo]]
- Próxima: [[Revisão antes da prova]]
