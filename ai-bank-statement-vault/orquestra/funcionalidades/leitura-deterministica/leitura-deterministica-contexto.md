---
tipo: contexto
funcionalidade: leitura-deterministica
status: planejada
etapa: 4
criado: 2026-11-30
aliases: [leitura determinística, parser por banco, deterministic parsing]
---
# 🧭 Leitura determinística dos extratos PDF

> [!tldr] Em uma linha
> Ler por código os PDFs do iFood, da Stone, do Itaú e do PagBank, com prova de saldo e zero perdas; a IA lê só quando o código recusa.

## Objetivo e motivação
Hoje só o PDF do PagBank é lido por código. iFood, Stone e Itaú vão para a IA, que custa chamadas e pode inventar ou repetir linhas. Os três têm texto extraível e saldo que permite provar a leitura. Esta funcionalidade cria um parser por banco e mantém a IA como plano B.

## Fatos que eu informei
- Melhoria (2) do cliente, 2026-11-30: leitura determinística dos PDFs de extrato, com IA só quando o código não reconhece. Modelos de exemplo: iFood, Stone, Itaú e PagBank ([[geral-contexto]]).
- Decisão: um parser por banco, no molde do `pagbankPdf.ts`; aceite só com a cadeia de saldo fechada, sem divergência e sem linha não lida; senão a IA lê, como hoje ([[geral-decisao-2026-11-30-parser-por-banco]]).
- Exigência do humano: zero perdas na leitura determinística.

## O que já foi feito
- 2026-11-30: formatos dos 4 PDFs levantados em [[geral-referencia-formatos-extrato]].
- 2026-11-30: decisão aprovada ([[geral-decisao-2026-11-30-parser-por-banco]]).
- 2026-11-30: rascunho do contrato (ENT-03, ENT-04, UC-04, ERR-15 a ERR-23, AC-21 a AC-32) e do plano, por pesquisador.

## Tempo disponível
- [a preencher]

## Dial e modelo de IA
- Dial: o do [[geral-contexto]].
- Modelo de IA: o do [[geral-contexto]].

## Áreas sensíveis
- Roteador e arbitragem: `src/adapters/parsers/hybrid.ts` e `arbitrate.ts`; `docs/MANUTENCAO.md` §3.4 e §3.8.
- Extração de texto: `src/adapters/pdf/pdfText.ts`. Agrupa palavras pela altura arredondada; o valor do iFood às vezes cai na linha seguinte.
- Identidade da conta: `src/domain/accountRef.ts`. A conta entra no hash de dedup; o parser e a IA precisam gerar a mesma.
- Dados pessoais nas fixtures: `anonimizar.py`. Os PDFs reais trazem nomes, CPF e CNPJ de terceiros.

## Mapa
- Plano: [[leitura-deterministica-plano]]
- Decisões: [[geral-decisao-2026-11-30-parser-por-banco]]
- Bugs: (nenhum ainda)
- Referências: [[geral-referencia-formatos-extrato]], [[geral-referencia-sistema-entregue]]
- Contrato: `Anexos/contrato/` (UC-04, ENT-03, ENT-04, ERR-15 a ERR-23, AC-21 a AC-32)

## Interpretação do agente
- Os números do exemplo vêm de um protótipo que reproduz o `pdfText.ts` com pdfjs-dist 4.7.76 (build legacy). O implementador confirma com o extrator do produto.
  - PagBank: 130 lançamentos, 74 dias conferidos, 0 divergências.
  - iFood: 57 lançamentos, 25 elos, 0 divergências; saldo final R$ 253,54 bate com o cabeçalho.
  - Stone: 898 lançamentos, 850 grupos de saldo, 0 rupturas.
  - Itaú: 218 lançamentos, 52 elos, 0 divergências; saldo anterior e final batem com o declarado.
- A prova por data (saldo do dia contra o anterior) não depende da ordem da página. Isso resolve a ordem decrescente do iFood e do Itaú.
- Sem saldo inicial declarado (PagBank, Stone), o valor do primeiro elo não é provado pela cadeia. A falta de linha ali é pega pela regra de linha não lida. O humano aceitou esse limite ([[geral-decisao-2026-11-30-parser-por-banco]]).
- O texto do iFood contém "Extrato da Conta". Com "PagSeguro" em qualquer descrição, o reconhecimento atual do PagBank casaria. A Stone traz "PAGSEGURO INTERNET" na contraparte. O reconhecimento precisa olhar o cabeçalho.
- `shortInstitution` não acha "itau" em "Itaú" (acento) e não conhece "ifood" [a confirmar].

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
