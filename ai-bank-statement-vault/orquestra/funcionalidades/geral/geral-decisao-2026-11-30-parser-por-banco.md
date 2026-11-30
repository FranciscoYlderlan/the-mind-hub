---
tipo: decisao
funcionalidade: leitura-deterministica
status: aprovada
criado: 2026-11-30
substitui: 
---
# ✅ Um parser determinístico por banco, com zero perdas

- **Proposta (plano):** [[geral-referencia-formatos-extrato#Opções (proposta, sem decisão)]]: opção (a).
- **Decisão:** um parser por banco (iFood, Stone, Itaú), no molde do `pagbankPdf.ts`. O parser só aceita a leitura quando a cadeia de saldo fecha sem divergência e sem linha não lida; se não fechar, a IA lê o arquivo, como hoje.
- **Alteração:** o humano exige zero perdas na leitura determinística.
- **Motivo:** prova forte pelo saldo e recusa segura quando o layout muda.
- **Consequências:** cada parser tem assinatura própria, ordem detectada pelo saldo e testes com fixture anonimizada; aceitar leitura com divergência fica proibido.

### 🔗 Conexões
- Funcionalidade: [[leitura-deterministica-contexto]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
