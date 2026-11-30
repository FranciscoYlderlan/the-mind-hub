# Estados e navegação (NAV)

Só para funcionalidade com interface. Cada transição diz de onde, com que evento, sob que condição e para onde. Os estados são lógicos; o mapa para telas vem depois, na última coluna.

| ID | Origem | Evento | Condição | Destino | Tela (preencher depois) |
|---|---|---|---|---|---|
| NAV-01 | lista-de-reservas | escolheu "Nova reserva" | perfil ATR-02 ou ATR-03 | formulario-de-reserva | |
| NAV-02 | formulario-de-reserva | servidor confirmou (UC-01, passo 5) | — | reserva-criada | |
| NAV-03 | qualquer estado protegido | abriu pela URL sem ter entrado | — | entrar; depois, volta à URL pedida | |

## Estado inicial

Aberto direto pela URL, cada estado já mostra o que precisa, sem clique prévio.

| Estado | Mostra ao abrir |
|---|---|
| lista-de-reservas | menu principal, "Nova reserva" (se o perfil pode) e as reservas do cliente |
| formulario-de-reserva | menu principal e o formulário no estado `vazio` de CMP-01 |

| ID | Origem | Evento | Condição | Destino | Tela (preencher depois) |
|---|---|---|---|---|---|
| NAV-04 | tela-principal | escolheu "Histórico" | — | historico | |
| NAV-05 | relatorio | escolheu "Ver histórico" (CMP-04) | — | historico | |
| NAV-06 | historico | escolheu "Voltar" | — | a tela de origem (tela-principal ou relatorio) | |
| NAV-07 | conciliando | histórico achou chave existente (UC-02, FA-02) | hash diferente | confirmacao-reimportacao | |
| NAV-08 | confirmacao-reimportacao | escolheu "Substituir" | — | conciliando; depois relatorio | |
| NAV-09 | confirmacao-reimportacao | escolheu "Cancelar" | — | tela-principal, com os arquivos mantidos | |
| NAV-10 | historico | clicou na engrenagem | — | configuracoes; o "Voltar" delas leva de volta a historico | |

Interpretação do agente: `navigation.ts` ganha a tela `history`; o teste de navegação cobre NAV-10 (o bug do `returnTo` já documentado no arquivo).

### Estado inicial

| Estado | Mostra ao abrir |
|---|---|
| historico | a competência mais recente, com o total do mês e os registros; sem registro, o estado `vazio` de CMP-03 |
| confirmacao-reimportacao | o estado `preenchido` de CMP-02 |

---
