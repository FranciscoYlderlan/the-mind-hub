---
tipo: plano
funcionalidade: leitura-deterministica
status: proposta
criado: 2026-11-30
---
# 📋 Leitura determinística — plano

> [!warning] Proposta da IA
> Nada aqui é decisão. Decisões ficam nas notas `-decisao-` linkadas abaixo.

## Objetivo desta rodada
Ler por código os PDFs do iFood, da Stone e do Itaú, endurecer o PagBank e conferir o saldo declarado. Zero perdas: a leitura só vale com a prova fechada (UC-04, ENT-03, ENT-04).

## Decisões que este plano respeita
- [[geral-decisao-2026-11-30-parser-por-banco]]

(O dial vem do [[geral-contexto]].)

## Regras para todas as tarefas
- Cada parser segue o molde do `pagbankPdf.ts`: `isXStatement`, `parseXPages`, `isTrustworthy`, `rejectionReason`, `X_PARSER_ID`.
- A prova usa o módulo comum da T2. Nenhum parser escreve a própria regra de aceite.
- Fixture é o texto por página do pdf.js, anonimizado (T1). PDF real nunca entra no repositório.
- Só a T6 toca em `hybrid.ts`.

## Tarefas

### T1: fixtures anonimizadas dos 4 PDFs
- **Faz:**
  - Script que extrai o texto por página com o `PdfjsTextExtractor` do produto e o carregador legacy (como em `tests/arquivosReais.test.ts:66`). Lê o PDF de uma pasta fora do repositório.
  - Modo novo no `anonimizar.py` para texto de PDF: troca nome de pessoa e de empresa token a token, de forma estável; troca CPF, CNPJ do titular, agência, conta e código de autenticação por fictícios no mesmo formato.
  - Mantém datas, valores, saldos, rótulos do layout e nomes de instituição da contraparte (ex.: "PAGSEGURO INTERNET", usado no AC-29).
  - Identidade real do titular vem de um arquivo local fora do git, nunca do código. O CNPJ e a razão social reais saem do `anonimizar.py`.
  - Grava `tests/fixtures/{ifood,stone,itau,pagbank7}_pages.json`.
- **Toca em:** `scripts/extrair-paginas-pdf.mjs` (novo), `anonimizar.py`, `tests/fixtures/*_pages.json` (novos), `.gitignore`
- **Depende de:** nenhuma
- **Paralelo:** sim, com T2
- **Pronto quando:**
  - [x] as 4 fixtures existem e cada página tem o mesmo número de linhas antes e depois da anonimização
  - [ ] nenhum CPF, CNPJ, conta ou nome real fica na fixture (busca pelos valores reais do arquivo local dá zero)
  - [ ] o protótipo de contagem dá o mesmo resultado antes e depois: PagBank 130, iFood 57, Stone 898, Itaú 218 lançamentos
- **Prova:** `npm test`, `npx tsc --noEmit`, relatório da busca de dados reais
- **Verificação:**
  - Entrega (2026-12-01): `feat/leitura-t1-fixtures` em `d36803a` (`d620a81` corrige o `anonimizar.py`). Contagens 130/57/898/218 antes e depois; linhas por página iguais; busca de dados reais 0 de 752 valores. Verificação na rodada final.
  - Data:
  - Critérios ✔/✘ com a prova de cada um:
  - Devolvido para correção:

### T2: módulo comum da prova
- **Faz:** tipo da prova (ENT-04), cálculo por data ou por grupo de saldo, conferência do saldo declarado, regra de aceite e códigos ERR-16 a ERR-23. Funções puras, com teste.
- **Toca em:** `src/adapters/parsers/statementProof.ts` (novo), `tests/statementProof.test.ts` (novo)
- **Depende de:** nenhuma
- **Paralelo:** sim, com T1
- **Pronto quando:**
  - [x] aceite exige: elos > 0, 0 divergências, 0 linhas não lidas, 0 fora do período, declarado = calculado, soma = final − inicial
  - [x] a mesma sequência em ordem crescente e decrescente dá a mesma prova
  - [x] cada condição de recusa devolve o seu código
- **Prova:** `npm test`, `npx tsc --noEmit`
- **Verificação:**
  - Data: 2026-11-30
  - Critérios ✔/✘ com a prova de cada um: aceite com as seis condições ✔ (`provaFechada`, teste muda uma condição por vez); crescente = decrescente ✔ (`toEqual` em 4 casos); um código por recusa ✔ (ERR-16 a ERR-23). `npm test` 518 passam; `tsc` limpo; diff só nos 2 arquivos da tarefa.
  - Devolvido para correção: não. Pendente para o lote final: mensagem do ERR-16 ainda diz "dia(s)" (`statementProof.ts:381`, contrato M-02 diz "elo(s)"); a segunda mensagem do ERR-16 (l. 385-394) nunca dispara e foge do texto do contrato.

### T3: parser iFood
- **Faz:** reconhece pelo cabeçalho "Extrato da Conta Digital iFood"; junta a linha de data com o valor da linha seguinte; lê "Saldo do dia dd/mm/aaaa" com o valor na mesma linha ou na seguinte; ignora rodapé e cabeçalho repetido; ancora no saldo final do cabeçalho.
- **Toca em:** `src/adapters/parsers/ifoodPdf.ts` (novo), `tests/ifoodPdf.test.ts` (novo)
- **Depende de:** T1, T2
- **Paralelo:** sim, com T4, T5 e T6
- **Pronto quando:**
  - [ ] 0 perdas: os 57 lançamentos da fixture lidos; 25 elos sem divergência; 0 linhas não lidas
  - [ ] soma = saldo final − inicial (R$ 253,54 − R$ 0,00); saldo final calculado = declarado
  - [ ] linha removida, linha duplicada, linha estranha e saldo final trocado são recusados com o código certo
  - [ ] AC-22 e AC-28 passam pelo parser
- **Prova:** `npm test`, `npx tsc --noEmit`
- **Entrega (2026-12-01):** `feat/leitura-t3-ifood` em `434f468` (merge das fixtures); 22 testes; `npm test` 540 passam; `tsc` limpo. Export `IFOOD_PDF_PARSER` para o registro. Verificação na rodada final.

### T4: parser Stone
- **Faz:** reconhece por "Extrato de conta corrente" + "Stone Instituição de Pagamento" no bloco "Dados da conta"; lê a âncora `dd/mm/aa Entrada|Saída … R$ valor R$ saldo`; monta descrição e contraparte pelas linhas vizinhas; agrupa linhas de mesma data e mesmo saldo (tarifa com a venda).
- **Toca em:** `src/adapters/parsers/stonePdf.ts` (novo), `tests/stonePdf.test.ts` (novo)
- **Depende de:** T1, T2
- **Paralelo:** sim, com T3, T5 e T6
- **Pronto quando:**
  - [ ] 0 perdas: os 898 lançamentos lidos; 850 grupos, 48 com tarifa; 0 rupturas; 0 linhas não lidas
  - [ ] soma = saldo final − inicial calculado (−R$ 119,99)
  - [ ] ano de 2 dígitos vira 20aa; tipo "Saída" bate com o sinal
  - [ ] linha estranha dentro da tabela é recusada (AC-27)
  - [ ] AC-23 passa pelo parser
- **Prova:** `npm test`, `npx tsc --noEmit`
- **Entrega (2026-12-01):** `feat/leitura-t4-stone` em `6bd19be` (merge das fixtures em `ab0d12d`); 21 testes; `npm test` 539 passam; `tsc` limpo. 898 lançamentos, 850 grupos, 48 com tarifa, 0 divergências. Export `STONE_PDF_PARSER`. Verificação na rodada final.

### T5: parser Itaú
- **Faz:** reconhece por "Lançamentos do período:" + cabeçalho das colunas; lê valor sem "R$"; monta a descrição do bloco de até 3 linhas com a data no meio; usa "SALDO ANTERIOR", "SALDO TOTAL DISPONÍVEL DIA" e "SALDO EM CONTA CORRENTE"; confere o "Saldo total" do cabeçalho.
- **Toca em:** `src/adapters/parsers/itauPdf.ts` (novo), `tests/itauPdf.test.ts` (novo)
- **Depende de:** T1, T2
- **Paralelo:** sim, com T3, T4 e T6
- **Pronto quando:**
  - [ ] 0 perdas: os 218 lançamentos lidos; 52 elos sem divergência; 0 linhas não lidas
  - [ ] soma = saldo final − inicial (R$ 377,03 − R$ 0,00); os dois batem com o declarado
  - [ ] linha removida é recusada com ERR-16 (AC-26)
  - [ ] AC-24 passa pelo parser
- **Prova:** `npm test`, `npx tsc --noEmit`
- **Entrega (2026-12-01):** `feat/leitura-t5-itau` em `e16cc50` (merge das fixtures em `40000cd`); 21 testes; `npm test` 539 passam; `tsc` limpo. Export `ITAU_PDF_PARSER` para o registro. Verificação na rodada final.

### T6: roteamento, PagBank endurecido e saldo declarado
- **Faz:**
  - `tryPdf` passa a testar as 4 assinaturas; mais de uma casando → ERR-23; nenhuma → IA (FA-06).
  - PagBank: reconhecimento pelo cabeçalho da 1ª página, antes da tabela; aceite passa pelo módulo da T2.
  - Motivo da recusa com o código ERR em `StrategyInfo.reason`.
  - `accountRef.ts`: "ifood" na lista e busca sem acento ("Itaú") [a confirmar].
  - `docs/MANUTENCAO.md` §3.4 descreve os 4 parsers.
- **Toca em:** `src/adapters/parsers/hybrid.ts`, `src/adapters/parsers/pagbankPdf.ts`, `src/domain/accountRef.ts`, `tests/pagbankPdf.test.ts`, `tests/hybridRouting.test.ts` (novo), `docs/MANUTENCAO.md`
- **Depende de:** T2; registra T3, T4 e T5 quando eles chegarem na branch
- **Paralelo:** sim, com T3, T4 e T5 (o registro dos parsers é o último commit)
- **Pronto quando:**
  - [ ] 0 perdas no PagBank de 7 páginas: 130 lançamentos, 74 dias conferidos (AC-21)
  - [ ] Stone com "PAGSEGURO INTERNET" na contraparte e iFood com "PagSeguro" na descrição não caem no PagBank (AC-29)
  - [ ] AC-21 a AC-32 passam pelo roteador
  - [ ] os testes antigos do PagBank seguem passando
- **Prova:** `npm test`, `npx tsc --noEmit`
- **Entrega final (2026-12-01):** `feat/leitura-t6-roteamento` em `83e2ab2` (merges de T1, T3, T4, T5 sem conflito); 4 parsers em `PARSERS_PDF`; AC-21 a AC-32 pelo roteador com as 4 fixtures; `npm test` 620 passam; `tsc` limpo; `docs/MANUTENCAO.md` §3.4, §3.7, §3.8, §5 e §6 alinhados. Verificação: verificador de fluxo principal despachado.
- **Verificador de fluxo principal (2026-12-01):** AC-21 ✔, AC-22 ✔, AC-23 ✔ (850 grupos, 849 elos), AC-24 ✔, AC-31 ✔ pelo roteador real; a IA recebe só a testemunha; 1303 lançamentos conferidos contra o texto (data, valor e sinal 100%). Na tela, com PDFs sintéticos do texto das fixtures, os 4 rótulos e contagens ✔. Sem PDF real e sem Tauri. Observação: `Report.tsx` só tem frase de prova própria para o PagBank.
- **Entrega parcial (2026-12-01):** branch `feat/leitura-t6-roteamento` (`cc4122f` a `3290494`); `npm test` 541 passam; `tsc` limpo. Falta: registrar iFood, Stone e Itaú em `PARSERS_PDF` (`hybrid.ts`) e provar AC-21 a AC-32 com as fixtures. Inclui ERR-15 no motivo (AC-30). 4 asserções antigas do PagBank mudaram de frase para código.

### Fim da funcionalidade
- Verificador de fluxo principal: AC-21 a AC-24. Depois, sem bug aberto, adversarial: AC-25 a AC-32 e a lista fixa de ataques.
- Pronto = AC do UC-04 passando nos dois.

## Próxima tarefa e a seguinte
- T1 e T2, em paralelo. Depois T3, T4, T5 e T6, em paralelo.

## Prioridades
1. T2 (todos dependem da regra de aceite).
2. T1 (sem fixture não há prova de 0 perdas).
3. T6 (protege o PagBank, que já está em produção).
4. T3, T4 e T5.

## Candidatos a registro
- Bug candidato: `shortInstitution` não reconhece "Itaú" com acento.
- Correção de doc: `docs/MANUTENCAO.md` §3.4 diz que a Stone não tem saldo; o exemplo tem saldo por linha.

### 🔗 Conexões
- Funcionalidade: [[leitura-deterministica-contexto]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
