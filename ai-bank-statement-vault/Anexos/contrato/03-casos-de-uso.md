# Casos de uso (UC)

Um caso de uso por objetivo do ator. O fluxo principal vem em passos numerados (ator → sistema). Fluxo alternativo (FA) é outro caminho válido; fluxo de exceção (FE) termina num erro do catálogo (`05-erros.md`).

## UC-01 Criar reserva

- **Ator:** ATR-02
- **Objetivo:** reservar uma sala para um horário.
- **Requisitos:** RF-01, RN-01
- **Pré-condições:** o cliente entrou; existe ao menos uma sala ativa.
- **Pós-condições:** reserva em `pendente`, visível na lista do cliente.

### Fluxo principal

1. Ator escolhe "Nova reserva".
2. Sistema mostra o formulário com as salas ativas.
3. Ator escolhe sala, início, fim e número de pessoas e confirma.
4. Sistema valida os campos (ENT-01) e a sobreposição (RN-01).
5. Sistema grava a reserva em `pendente` e mostra a confirmação.

### Fluxos alternativos (FA)

| ID | Passo de origem | Variação | Volta ou termina |
|---|---|---|---|
| FA-01 | 3 | Ator marca "repetir toda semana" por 4 semanas | Volta ao passo 4, uma vez por data |

### Fluxos de exceção (FE)

| ID | Passo de origem | Erro | Estado final |
|---|---|---|---|
| FE-01 | 4 | ERR-01 | Nada gravado; o formulário mantém os dados |
| FE-02 | 4 | ERR-03 | Nada gravado; o campo `pessoas` fica destacado |

## UC-02 Importar extrato com histórico

- **Ator:** ATR-04
- **Objetivo:** conciliar um extrato e registrar os totais dele sem duplicar banco, conta e mês.
- **Requisitos:** RF-02, RNF-02, RNF-03, RN-02, RN-03, RN-04
- **Pré-condições:** o app está configurado (chave de IA, quando a leitura precisa); o banco SQLite abre no app config dir.
- **Pós-condições:** um registro (ENT-02) por banco + conta + competência do extrato, visível em UC-03; planilha gravada como hoje.

### Fluxo principal

1. Ator solta o extrato (e a planilha, opcional) e escolhe "Conciliar".
2. Sistema lê o extrato pelo fluxo atual (parser ou IA) e calcula o SHA-256 dos bytes do arquivo.
3. Sistema monta um registro por banco + conta + competência, com período, totais e quantidade, e valida cada um (ENT-02).
4. Sistema consulta o histórico pelas chaves e pelo hash. Nenhuma chave existe.
5. Sistema grava a planilha (fluxo atual) e depois grava os registros no SQLite, numa só instrução.
6. Sistema mostra o relatório com o selo "Registrado no histórico" e o total do mês de cada competência (CMP-04).

### Fluxos alternativos (FA)

| ID | Passo de origem | Variação | Volta ou termina |
|---|---|---|---|
| FA-02 | 4 | Uma ou mais chaves já existem com outro hash. Sistema mostra, por chave, o total registrado e o novo (CMP-02). Ator escolhe "Substituir". | Volta ao passo 5; o registro existente recebe os valores novos e `substituidoEm` |
| FA-03 | FA-02 | Ator escolhe "Cancelar". | Termina: nada gravado no histórico nem na planilha; volta à tela principal com os arquivos mantidos |
| FA-04 | 4 | O hash do arquivo já existe no histórico. Sistema mostra o aviso "Este arquivo já foi importado em DD/MM/AAAA" (data da importação ou da substituição que gravou esse arquivo) e não altera o histórico. | Termina: nada gravado, nem histórico nem planilha; a tela principal mostra o aviso (CMP-04 `desabilitado`) com "Ver histórico" |
| FA-11 | 3 | O extrato não traz banco ou conta identificável (ERR-08). Sistema pede ao ator que escolha ou digite banco e conta. | Volta ao passo 3 com a conta informada; nenhuma conta do arquivo é gravada antes disso. Se o ator cancela o pedido, termina como FA-03: nada gravado; volta à tela principal com os arquivos |

### Fluxos de exceção (FE)

| ID | Passo de origem | Erro | Estado final |
|---|---|---|---|
| FE-03 | 5 | ERR-07 | Planilha gravada; histórico sem mudança (instrução única, nada parcial); relatório mostra o erro e "Tentar de novo" |
| FE-05 | 4 | ERR-09 | Nada gravado; volta à tela principal com os arquivos mantidos |
| FE-06 | 3 | ERR-10 | Nada gravado no histórico; relatório mostra o erro |
| FE-07 | 3 | ERR-11 | Nada gravado no histórico; relatório mostra o erro |
| FE-08 | 3 | ERR-12 | Nada gravado no histórico; relatório mostra o erro |
| FE-09 | 2 | ERR-13 | Nada gravado no histórico; relatório mostra o erro |
| FE-10 | 5 | ERR-14 | A chave apareceu entre a consulta e a gravação; nada gravado no histórico; relatório mostra o erro |

## UC-03 Ver total do mês e histórico

- **Ator:** ATR-04
- **Objetivo:** saber o total de um mês e de quais extratos ele vem.
- **Requisitos:** RF-03, RN-05
- **Pré-condições:** o banco SQLite abre no app config dir.
- **Pós-condições:** nada muda (só leitura).

### Fluxo principal

1. Ator escolhe "Histórico" na tela principal ou no relatório.
2. Sistema lista as competências registradas, da mais recente para a mais antiga, e abre a mais recente.
3. Sistema mostra o total do mês (entradas, saídas, líquido: soma de um registro por banco e conta, RN-05) e a lista dos registros: banco, conta, período, entradas, saídas, líquido, quantidade, arquivo, importado em, substituído em.
4. Ator escolhe outra competência; sistema volta ao passo 3 para ela.
5. Ator escolhe "Voltar"; sistema volta à tela de origem.

### Fluxos alternativos (FA)

| ID | Passo de origem | Variação | Volta ou termina |
|---|---|---|---|
| FA-05 | 2 | O histórico não tem registro. Sistema mostra "Nenhum extrato registrado ainda." | Termina; só "Voltar" disponível |

### Fluxos de exceção (FE)

| ID | Passo de origem | Erro | Estado final |
|---|---|---|---|
| FE-11 | 2 | ERR-09 | Nada muda; a tela mostra o erro e "Tentar de novo" |

---

## UC-04 Ler extrato PDF por código

- **Ator:** ATR-05
- **Objetivo:** ler o extrato PDF sem IA, com prova de que nada se perdeu.
- **Requisitos:** RF-04, RF-05, RF-06, RNF-04, RNF-05, RN-06 a RN-10
- **Pré-condições:** o usuário escolheu um arquivo de extrato na conciliação.
- **Pós-condições:** a conciliação recebe as transações de uma leitura só (código ou IA). O relatório diz qual leitura venceu e por quê.

### Fluxo principal

1. Ator escolhe o arquivo PDF do extrato e inicia a conciliação.
2. Sistema detecta o PDF pelos bytes e extrai o texto por página com o pdf.js (`pdfText.ts`).
3. Sistema reconhece o banco pela assinatura do cabeçalho (RN-07). Só um banco pode casar.
4. Sistema lê o texto com o parser do banco (tabela "Passo 4 por banco").
5. Sistema detecta a ordem pelo saldo (RN-09).
6. Sistema monta a prova (ENT-04): cadeia de saldo, saldo declarado (RN-08), linhas não lidas e período.
7. Prova fechada: Sistema aceita a leitura (ENT-03 `provada`) e pede à IA só a amostra de testemunha (`docs/MANUTENCAO.md` §3.8).
8. Sistema mostra no relatório "Leitura direta (<banco> · PDF)" e a evidência da prova.

### Passo 4 por banco

| Banco | Assinatura (passo 3) | Linha de lançamento | Saldo que prova | Ordem do exemplo |
|---|---|---|---|---|
| PagBank | 1ª página, antes da tabela: linha "<código> - PagSeguro Internet" ou "PagBank" e linha "Extrato da conta" sozinha | `dd/mm/aaaa descrição ±R$ valor`, uma linha | "Saldo do dia" de cada data | crescente |
| iFood | 1ª linha "Extrato da Conta Digital iFood" e cabeçalho "Data Movimentação Descrição da movimentação Valor" | `dd/mm/aaaa movimentação descrição` com o valor na mesma linha ou na seguinte | "Saldo do dia dd/mm/aaaa" (valor na mesma linha ou na seguinte); saldo final do cabeçalho | decrescente |
| Stone | "Extrato de conta corrente" + "Stone Instituição de Pagamento" no bloco "Dados da conta" + cabeçalho "DATA TIPO DESCRIÇÃO VALOR SALDO CONTRAPARTE" | `dd/mm/aa Entrada|Saída … ±R$ valor R$ saldo …`; descrição e contraparte nas linhas vizinhas | saldo por linha; linhas de mesma data e mesmo saldo formam um grupo (tarifa com a venda) | decrescente |
| Itaú | "Lançamentos do período:" + cabeçalho "Data Lançamentos Razão Social CNPJ/CPF Valor (R$) Saldo (R$)" | `dd/mm/aaaa … valor` sem "R$"; descrição em 1 linha (a da data) ou 3 (uma acima, a da data, uma abaixo); na 1ª linha de lançamento da página, pode faltar uma das duas | "SALDO ANTERIOR", "SALDO TOTAL DISPONÍVEL DIA", "SALDO EM CONTA CORRENTE"; "Saldo total" do cabeçalho | decrescente |

### Fluxos alternativos (FA)

| ID | Passo de origem | Variação | Volta ou termina |
|---|---|---|---|
| FA-06 | 3 | Nenhuma assinatura casa (layout não reconhecido) | A IA lê o arquivo inteiro, como hoje; o relatório mostra "Leitura por IA" |
| FA-07 | 6 | A prova não fecha (ERR-16 a ERR-22) | A leitura por código é descartada inteira; a IA lê o arquivo inteiro; o relatório mostra o código e o motivo da recusa |
| FA-08 | 3 | O texto casa com mais de uma assinatura (ERR-23) | Igual a FA-07: a IA lê; o relatório mostra o motivo |
| FA-09 | 6 | O extrato não declara saldo inicial (iFood, que declara só o final; Stone; PagBank quando o PDF não traz "Saldo anterior/inicial") nem final (Stone; PagBank quando o PDF não traz "Saldo final") | A prova usa só a cadeia; `declaradoConfere = verdadeiro`; volta ao passo 7 |
| FA-10 | 2 | O PDF não tem camada de texto (ERR-15) | Nenhuma leitura por código; a IA lê o PDF como documento nativo (`aiStatementParser.ts:526`); o relatório mostra o motivo |

### Fluxos de exceção (FE)

Nenhum. Toda recusa da leitura por código leva à IA e é FA, com o tratamento "informar" (`05-erros.md`).

---
