---
aliases: [formatos de extrato, leitura determinística, statement formats]
tags: [estudos/programacao]
tipo: referencia
tema: formatos-extrato
status: rascunho
criado: 2026-11-30
origem: 4 PDFs de exemplo enviados pelo humano em 2026-11-30 e código de src/adapters/parsers, lidos por pesquisador
---
# 📚 Formatos de extrato e leitura determinística

> [!tldr] Em uma linha
> Dos 4 modelos de PDF de exemplo, só o PagBank é lido por código; iFood, Stone e Itaú caem na IA, mas os três têm texto extraível e cadeia de saldo que fecha.

## Como o código decide hoje
- `src/adapters/parsers/hybrid.ts:184-225`: detecta o tipo pelos bytes e escolhe o leitor (PDF → `tryPdf`; planilha e CSV → `tabularStatement.ts`, que exige saldo; OFX → `ofxStatement.ts`).
- No PDF, o único parser é o do PagBank (`hybrid.ts:265`). Não reconhecido, ou prova falhou: a IA lê o arquivo inteiro.
- Reconhecimento do PagBank: "pagseguro" ou "pagbank" + "extrato da conta" + colunas (`pagbankPdf.ts:69-75`). Aceite: 0 divergências de saldo, 0 datas fora do período, 0 linhas não lidas (`pagbankPdf.ts:299-307`).
- PDF escaneado vai para a IA como documento nativo (`aiStatementParser.ts:526`).
- Detalhe da arbitragem: [[geral-referencia-sistema-entregue]].

## Os 4 modelos de exemplo
Todos têm camada de texto (nenhum é imagem). Sem dados pessoais aqui.

| Modelo | Tipo | Ordem | Estrutura | Prova possível | Lido por código? |
|---|---|---|---|---|---|
| PagBank | Extrato da conta | antigo → novo | `data · descrição · valor`; "Saldo do dia" fecha cada data; colunas mudam de posição da página 2 em diante | cadeia diária: 0 divergências | **sim** |
| iFood (Conta Digital) | Extrato de conta | novo → antigo | `data · movimentação · descrição · ±R$`; "Saldo do dia dd/mm" com rótulo antes da data; saldo final no cabeçalho; período do cabeçalho vazio | cadeia diária fecha e bate com o saldo final | não |
| Stone | Extrato de conta corrente | novo → antigo | `dd/mm/aa · Entrada/Saída · descrição · valor · saldo · contraparte`; descrição em 2 a 3 linhas acima e abaixo da data; tarifa com o mesmo saldo da venda | saldo por linha; agrupada por saldo: 0 rupturas | não |
| Itaú Empresas | Lançamentos do período | novo → antigo | `data · lançamento · razão social · CNPJ/CPF · valor · saldo`, sem "R$"; descrição em 2 linhas com a data no meio; colunas mudam muito por página | saldo anterior, saldo diário e saldo em conta: 0 rupturas | não |

## O que um parser de cada um precisa
- **iFood:** assinatura "Extrato da Conta Digital iFood"; regex de lançamento e de "Saldo do dia" antes da data; cadeia em ordem invertida, ancorada no saldo final.
- **Stone:** assinatura "Extrato de conta corrente" + "Stone Instituição de Pagamento"; ano com 2 dígitos; descrição montada pelas linhas vizinhas por coordenada x; prova por grupos de saldo, com tarifa somada à venda.
- **Itaú:** assinatura "Lançamentos do período" + cabeçalho de colunas; valor numérico sem "R$"; montagem por bloco e posição x; prova pelo saldo anterior, diário e final.
- Em todos: detectar a ordem (crescente ou decrescente) pelo próprio saldo, sem presumir.

## Opções (proposta, sem decisão)
- **(a) Um parser por banco**, no molde do `pagbankPdf.ts`: simples e com prova forte; quebra se o banco mudar o layout, mas recusa com segurança.
- **(b) Motor genérico configurável por perfil** (assinatura, colunas por x, formato de data e valor, regra da cadeia): uma prova para todos; mais complexo e com mais risco de reconhecimento falso.
- **(c) Manter a IA e conferir só a cadeia de saldo do texto**: barato; não resolve lançamento perdido por página.

## Lacunas de conferência
- Ninguém confronta o total do arquivo com o saldo inicial ou final declarado (iFood e Itaú trazem).
- `importStatement.ts` não confere saldo; a IA só usa a cadeia para descartar repetidos (`aiStatementParser.ts:323-347`).
- OFX confere só a contagem de registros.
- `docs/MANUTENCAO.md` §3.4 diz que a Stone não tem saldo para conferir; o exemplo tem saldo por linha. `docs/comparativo-formatos.html` já registra isso.
- Risco: o reconhecimento do PagBank só procura palavras; "PagSeguro" na contraparte de outro banco pode enganar o reconhecimento (a prova recusa, mas o motivo no relatório confunde).
- Ressalva: as contagens vieram do `pdftotext`; o produto usa o pdf.js (`pdfText.ts:88-106`). Confirmar com o extrator real antes de implementar.

> [!warning] Fonte, não regra
> A escolha entre (a), (b) e (c) vira decisão em `funcionalidades/geral/`, com aval do humano.

### 🔗 Conexões
- Projeto: [[geral-contexto]]
- Sistema: [[geral-referencia-sistema-entregue]]
- Mapa: [[moc-orquestra]]
- Regras: [[manual-da-orquestra]]
