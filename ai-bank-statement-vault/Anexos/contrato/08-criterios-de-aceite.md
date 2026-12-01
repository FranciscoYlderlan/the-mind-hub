# Critérios de aceite (AC)

Um critério por fluxo (principal, alternativo e exceção), no formato dado / quando / então. Ao final de cada funcionalidade, o verificador de fluxo principal executa os AC dos fluxos principais e, depois, o adversarial executa os dos FA e FE: no backend pela API e, se a funcionalidade tem interface, também no frontend.

| ID | UC | Fluxo | Dado | Quando | Então |
|---|---|---|---|---|---|
| AC-01 | UC-01 | principal | um cliente que entrou e uma sala ativa livre amanhã às 10h | ele reserva essa sala para amanhã das 10h às 11h, com 4 pessoas | a reserva aparece em `pendente` na lista dele |
| AC-02 | UC-01 | FA-01 | o mesmo cliente e a mesma sala livre nas próximas 4 semanas | ele reserva com "repetir toda semana" por 4 semanas | 4 reservas em `pendente`, uma por semana |
| AC-03 | UC-01 | FE-01 | a sala já reservada amanhã às 10h | outro cliente tenta reservá-la às 10h30 | aparece a mensagem de ERR-01 e nada é gravado |
| AC-04 | UC-01 | FE-02 | o formulário de reserva aberto | o cliente digita "dez" em pessoas | o campo não aceita letras; pela API, a resposta é ERR-03 |

| ID | UC | Fluxo | Dado | Quando | Então |
|---|---|---|---|---|---|
| AC-05 | UC-02 | principal | histórico vazio e um extrato PagBank da conta 123 com lançamentos só de 2026-07 | o usuário concilia o extrato | existe um registro `pagbank` + `123` + `2026-07` com período, entradas, saídas e quantidade iguais aos do extrato e o hash do arquivo; a tabela não tem coluna de lançamento; o relatório mostra "Registrado no histórico" |
| AC-06 | UC-02 | FA-02 | o registro de AC-05 | o usuário concilia outro arquivo da mesma conta e mês, com total diferente, e escolhe "Substituir" | o diálogo mostrou o total registrado e o novo; continua um registro só da chave, com os valores novos e `substituidoEm` preenchido |
| AC-07 | UC-02 | FA-03 | o registro de AC-05 | o usuário concilia o arquivo de AC-06 e escolhe "Cancelar" | o registro mantém os valores de AC-05; nenhuma planilha nova é gerada; a tela principal mantém os arquivos |
| AC-08 | UC-02 | FA-04 | o registro de AC-05 | o usuário concilia de novo o mesmo arquivo de AC-05 | não abre o diálogo; aparece "Este arquivo já foi importado em DD/MM/AAAA"; o registro não muda (`substituidoEm` continua nulo) |
| AC-09 | UC-02 | FE-03 | um histórico cuja gravação falha (fake da porta que lança; na tela, arquivo `.db` só leitura) | o usuário concilia um extrato novo | aparece a mensagem de ERR-07 com "Tentar de novo"; nenhum registro novo; a planilha está disponível para baixar |
| AC-10 | UC-02 | FA-11 | um extrato CSV sem número de conta | o usuário concilia e digita banco e conta quando o sistema pede | aparece a mensagem de ERR-08 antes de gravar; o registro é gravado com a conta digitada |
| AC-11 | UC-02 | FE-05 | o arquivo do histórico não abre | o usuário escolhe "Conciliar" | aparece a mensagem de ERR-09; nada gravado; os arquivos continuam na tela principal |
| AC-12 | UC-02 | FE-06 | pela API, um registro com competência `2026-13` | o caso de uso tenta gravá-lo | a resposta é ERR-10 e nada é gravado |
| AC-13 | UC-02 | FE-07 | pela API, um registro de `2026-07` com período de 2026-07-20 a 2026-07-05 | o caso de uso tenta gravá-lo | a resposta é ERR-11 e nada é gravado |
| AC-14 | UC-02 | FE-08 | pela API, um registro com total de entradas −1 | o caso de uso tenta gravá-lo | a resposta é ERR-12 e nada é gravado |
| AC-15 | UC-02 | FE-09 | pela API, um registro com hash de 10 caracteres | o caso de uso tenta gravá-lo | a resposta é ERR-13 e nada é gravado |
| AC-16 | UC-02 | FE-10 | pela API, a chave de AC-05 já gravada e um registro novo da mesma chave, sem confirmação de substituição | o adapter tenta inserir | a resposta é ERR-14; o registro de AC-05 não muda |
| AC-17 | UC-03 | principal | registros de 2026-07 de duas contas (PagBank 123: entradas R$ 1.000,00; Stone 456: entradas R$ 500,00) e a conta PagBank já substituída uma vez | o usuário abre "Histórico" | abre 2026-07; o total de entradas do mês é R$ 1.500,00 (um registro por conta, a importação substituída não soma); a tabela tem duas linhas |
| AC-18 | UC-03 | FA-05 | histórico vazio | o usuário abre "Histórico" | aparece "Nenhum extrato registrado ainda." e só "Voltar" |
| AC-19 | UC-03 | FE-11 | o arquivo do histórico não abre | o usuário abre "Histórico" | aparece a mensagem de ERR-09 com "Tentar de novo" |
| AC-20 | UC-02, UC-03 | principal | o registro de AC-05 gravado no app instalado | o usuário fecha e abre o app, sem rede, e abre "Histórico" | o registro de AC-05 continua lá |

Fixtures: `tests/fixtures/<banco>_pages.json`, texto por página do pdf.js, anonimizado (ver plano, T1). Os números vêm do protótipo [a confirmar pelo implementador].

| ID | UC | Fluxo | Dado | Quando | Então |
|---|---|---|---|---|---|
| AC-21 | UC-04 | principal (PagBank) | a fixture `pagbank7_pages.json` (7 páginas, ordem crescente) | o roteador lê o PDF | leitura `pagbank-pdf` provada: 130 lançamentos, 74 dias conferidos, 0 divergências, 0 linhas não lidas; o relatório mostra "Leitura direta (PagBank · PDF)" |
| AC-22 | UC-04 | principal (iFood) | a fixture `ifood_pages.json` (4 páginas, ordem decrescente, valor às vezes na linha seguinte) | o roteador lê o PDF | leitura `ifood-pdf` provada: 57 lançamentos, 26 saldos do dia (25 elos), 0 divergências, 0 linhas não lidas; saldo final calculado R$ 253,54 = declarado; soma = 253,54 − 0,00 (saldo inicial calculado; o iFood não declara saldo inicial) |
| AC-23 | UC-04 | principal (Stone) | a fixture `stone_pages.json` (65 páginas, ordem decrescente, ano com 2 dígitos) | o roteador lê o PDF | leitura `stone-pdf` provada: 898 lançamentos em 850 grupos de saldo (48 com tarifa, 849 elos conferidos), 0 rupturas, 0 linhas não lidas; soma = saldo final − saldo inicial calculado (−R$ 119,99); cada lançamento tem descrição e, quando o extrato traz, contraparte das linhas vizinhas |
| AC-24 | UC-04 | principal (Itaú) | a fixture `itau_pages.json` (8 páginas, ordem decrescente, valor sem "R$") | o roteador lê o PDF | leitura `itau-pdf` provada: 218 lançamentos, 53 saldos (52 elos), 0 divergências, 0 linhas não lidas; saldo anterior R$ 0,00 e saldo final R$ 377,03 = declarados |
| AC-25 | UC-04 | FA-06 | um PDF com texto de um layout sem parser | o roteador lê o PDF | a IA lê o arquivo inteiro; `StrategyInfo.kind = ai`; sem motivo de recusa |
| AC-26 | UC-04 | FA-07 | a fixture do Itaú sem uma linha de lançamento | o roteador lê o PDF | prova `aberta` com ERR-16; nenhuma transação do parser entra no resultado; a IA lê o arquivo inteiro; o relatório mostra `LEITURA_CADEIA_DIVERGENTE` e o dia |
| AC-27 | UC-04 | FA-07 | a fixture da Stone com uma linha desconhecida dentro da tabela | o roteador lê o PDF | ERR-17; a IA lê o arquivo; o relatório mostra a linha |
| AC-28 | UC-04 | FA-07 | a fixture do iFood com o saldo final do cabeçalho trocado | o roteador lê o PDF | ERR-19; a IA lê o arquivo; o relatório mostra o calculado e o declarado |
| AC-29 | UC-04 | FA-08 | (a) a fixture da Stone, que traz "PAGSEGURO INTERNET" na contraparte; (b) a fixture do iFood com "PagSeguro" numa descrição | o roteador lê o PDF | (a) reconhecida como Stone e provada; (b) reconhecida como iFood e provada; nenhuma cai no parser do PagBank; texto com duas assinaturas de cabeçalho → ERR-23 |
| AC-30 | UC-04 | FA-10 | um PDF sem camada de texto | o roteador lê o PDF | ERR-15; a IA lê o PDF como documento nativo; o relatório mostra o motivo |
| AC-31 | UC-04 | principal (RNF-04, RNF-05) | cada uma das 4 fixtures e um motor de IA que falha em toda chamada | o roteador lê cada fixture duas vezes | as duas leituras são iguais (transações e prova); a leitura provada vence mesmo sem IA |
| AC-32 | UC-04 | FA-07 | a fixture do PagBank sem nenhuma linha "Saldo do dia" | o roteador lê o PDF | ERR-20; a IA lê o arquivo |
