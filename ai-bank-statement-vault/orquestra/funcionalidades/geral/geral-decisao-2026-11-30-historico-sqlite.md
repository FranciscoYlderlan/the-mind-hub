---
tipo: decisao
funcionalidade: historico-extratos
status: aprovada
criado: 2026-11-30
substitui: 
---
# ✅ Histórico de totais dos extratos em SQLite

- **Proposta (plano):** [[geral-referencia-sistema-entregue#Persistência hoje]]: o agente sugeriu um JSON no app data; o roadmap do repositório já previa SQLite.
- **Decisão:** guardar o histórico em SQLite pelo `tauri-plugin-sql`, atrás da porta `LedgerRepository`. Cada extrato tem a chave banco + conta + competência, o hash do arquivo, o período e os totais. Na reimportação de uma chave que já existe, o sistema pergunta antes: mostra o total registrado e o novo; o usuário substitui ou cancela. Cancelar não grava nada: nem histórico, nem planilha. Arquivo com o mesmo hash gera aviso com a data da importação anterior e não grava nada. Sem conta identificável, o usuário escolhe ou digita banco e conta antes de gravar. O total registrado soma entradas e saídas de todos os lançamentos lidos do arquivo, por competência. Na substituição, o registro guarda o valor antigo.
- **Alteração:** SQLite no lugar do JSON; guardar os valores macro de cada extrato, não as transações.
- **Motivo:** a regra `UNIQUE(banco, conta, competencia)` impede a duplicação no próprio banco de dados; sem servidor, um arquivo só na máquina.
- **Consequências:** o total de um mês é a soma de um registro por banco e conta; somar importações repetidas fica proibido.

### 🔗 Conexões
- Funcionalidade: [[historico-extratos-contexto]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
