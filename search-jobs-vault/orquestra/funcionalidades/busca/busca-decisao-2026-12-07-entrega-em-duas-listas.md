---
tipo: decisao
funcionalidade: busca
status: aprovada
criado: 2026-12-07
substitui: 
---
# ✅ Entrega de vagas em duas listas: pleno e júnior

- **Proposta (plano):** [[busca-plano-buscas-validadas]] o consolidador devolvia um ranking geral único.
- **Decisão:** ao retornar vagas, entregar sempre duas listas ranqueadas separadas: uma de vagas **Pleno** e outra de vagas **Júnior** (trainee e recém-formado entram na de Júnior). Cada lista segue a ordem do ranking (match alto > médio > baixo; grandes empresas em destaque; post com email antes).
- **Alteração:** o ranking geral único passa a ser dividido por nível.
- **Motivo:** o humano pediu em 2026-12-07, depois do teste ponta a ponta do minerador.
- **Consequências:** o consolidador monta as duas listas; vaga sem nível declarado vai para um bloco "nível não informado" ao fim, com a lista mais provável indicada. Nenhuma entrega mistura os dois níveis numa tabela só.

### 🔗 Conexões
- Funcionalidade: [[busca-contexto]]
- Plano: [[busca-plano-buscas-validadas]]
- Decisão relacionada: [[busca-decisao-2026-12-07-rodada-diaria-usa-buscas-validadas]]
- Incidente da rodada: [[bug-leitura-do-cofre-sem-cli-2026-12-07]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
