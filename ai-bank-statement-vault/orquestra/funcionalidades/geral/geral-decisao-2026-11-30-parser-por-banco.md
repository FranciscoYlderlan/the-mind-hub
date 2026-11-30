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
  - Sem saldo inicial declarado (PagBank, Stone), o parser aceita o primeiro dia sem prova de valor. A regra de linha não lida pega a falta de lançamento ali, e o relatório mostra esse limite.
  - A recusa do parser não é erro do usuário: o relatório a mostra com o tratamento "informar", e a IA lê o arquivo.
  - PDF sem texto é fluxo alternativo (FA-10 do UC-04), não exceção: a IA lê o PDF como imagem, e o caso de uso chega ao objetivo.
  - As fixtures saem sem dados pessoais: o `anonimizar.py` troca nomes de contraparte, CPF e CNPJ, e o CNPJ e a razão social reais saem do código para um arquivo local fora do git.
- **Alteração:** o humano exige zero perdas na leitura determinística; aceita o primeiro dia sem prova de valor no PagBank e na Stone; quer a recusa do parser como "informar"; classifica o PDF sem texto como FA; e manda corrigir o `anonimizar.py`.
- **Motivo:** prova forte pelo saldo e recusa segura quando o layout muda.
- **Consequências:** cada parser tem assinatura própria, ordem detectada pelo saldo e testes com fixture anonimizada; aceitar leitura com divergência fica proibido.

### 🔗 Conexões
- Funcionalidade: [[leitura-deterministica-contexto]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
