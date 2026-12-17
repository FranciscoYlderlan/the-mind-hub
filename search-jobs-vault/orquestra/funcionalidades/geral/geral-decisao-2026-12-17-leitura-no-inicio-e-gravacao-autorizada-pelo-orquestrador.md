---
tipo: decisao
funcionalidade: geral
status: aprovada
criado: 2026-12-17
substitui:
---
# ✅ Leitura do CLAUDE.md no início; gravação só com autorização pelo orquestrador

- **Proposta (plano):** o `CLAUDE.md` e as instruções do projeto mandam ler o `CLAUDE.md` e as decisões de `funcionalidades/geral/` antes de mexer em qualquer coisa. Na prática, a thread relia antes de cada decisão e pedia um segundo aval para gravar.
- **Decisão:**
  1. **Leitura no início:** o `CLAUDE.md` e as decisões de `funcionalidades/geral/` são lidos uma vez, no começo de cada thread ou conversa. Antes de cada decisão ou gravação, não há releitura. Dado necessário de novo: busca pontual pela CLI.
  2. **Leitura em paralelo pode:** threads e subagentes leem o cofre em paralelo, sempre pela CLI.
  3. **Gravação só com autorização pelo orquestrador:** a thread não grava em paralelo nem por conta própria. Para gravar, ela pede ao orquestrador (a conversa do projeto); o orquestrador pede ao humano, e o humano autoriza por ele. Esse aval vale para gravar e commitar, sem um segundo sim. Uma gravação por vez.
  4. **Pesquisa múltipla em paralelo:** várias coisas para pesquisar: disparar um ou mais pesquisadores em paralelo, uma pergunta cada. Pesquisador só lê.
- **Alteração:** nenhuma; o humano pediu a regra.
- **Motivo:** o humano pediu em 2026-12-17. A releitura e o aval em duas etapas atrasavam o registro no cofre.
- **Consequências:** onde o `CLAUDE.md` diz "antes de tocar em qualquer coisa, leia o CLAUDE.md" ou "só o orquestrador escreve", vale esta decisão. O `CLAUDE.md` é regenerado do modelo do Vault pelo `cofre.py sincronizar`: o texto dele não muda aqui. As instruções do projeto no claude.ai são do humano: ele troca o texto lá. Pedido explícito do humano segue valendo como decisão ([[geral-decisao-2026-12-08-plano-pergunta-decisao-executa]]).

### 🔗 Conexões
- Projeto: [[geral-contexto]]
- Decisão relacionada: [[geral-decisao-2026-12-08-plano-pergunta-decisao-executa]]
- Diário: [[diario-2026-12-17]]
- Regras: [[manual-da-orquestra]]
