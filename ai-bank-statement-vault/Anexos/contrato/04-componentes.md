# Componentes lógicos (CMP)

Só para funcionalidade com interface. Descreve o papel do componente, não a aparência. A tela escolhe o visual; o comportamento vem daqui.

## CMP-01 Formulário de reserva

- **Papel:** coletar os dados de uma reserva nova e enviá-los ao servidor.
- **Entradas:** salas ativas; reserva em edição (opcional).
- **Saídas:** reserva criada (ENT-01) ou erro (ERR-xx).
- **Eventos:** `alterou-campo`, `confirmou`, `cancelou`.
- **Atende:** UC-01 (passos 1 a 5, FA-01, FE-01, FE-02).
- **Valida:** `sala`, `inicio`, `fim`, `pessoas` e `observacao` de ENT-01.

### Estados obrigatórios

| Estado | O que o usuário vê | Ações possíveis |
|---|---|---|
| vazio | formulário sem dados; confirmar desabilitado | preencher |
| carregando | indicação de envio; campos travados | nenhuma (duplo clique não reenvia) |
| preenchido | dados válidos; confirmar habilitado | confirmar, cancelar |
| erro | a mensagem do ERR junto ao campo ou no topo | corrigir, repetir |
| sucesso | confirmação com o resumo da reserva | ir para a lista |
| desabilitado | o motivo (perfil sem permissão, nenhuma sala ativa) | nenhuma |

## CMP-02 Confirmação de reimportação

- **Papel:** mostrar as chaves que já existem e pedir ao usuário "Substituir" ou "Cancelar" antes de gravar.
- **Entradas:** lista de conflitos: banco, conta (rótulo), competência, total registrado (entradas, saídas, líquido, arquivo, importado em) e total novo.
- **Saídas:** decisão `substituir` ou `cancelar`.
- **Eventos:** `substituiu`, `cancelou`.
- **Atende:** UC-02 (FA-02, FA-03).
- **Valida:** nada (só exibe ENT-02).

### Estados obrigatórios

| Estado | O que o usuário vê | Ações possíveis |
|---|---|---|
| vazio | (não aparece: sem conflito, o fluxo não abre o diálogo) | — |
| carregando | indicação de gravação após "Substituir"; botões travados | nenhuma (duplo clique não regrava) |
| preenchido | uma linha por chave, total registrado ao lado do novo, diferença destacada | substituir, cancelar |
| erro | (não se aplica: ERR-07 e ERR-14 aparecem no CMP-04, depois da planilha) | — |
| sucesso | o diálogo fecha e o relatório abre | — |
| desabilitado | (não se aplica) | — |

## CMP-03 Painel do histórico

- **Papel:** mostrar o total do mês e os registros de cada competência.
- **Entradas:** competências registradas; registros (ENT-02) da competência escolhida; total do mês já somado (RN-05).
- **Saídas:** competência escolhida.
- **Eventos:** `escolheu-competencia`, `voltou`, `tentou-de-novo`.
- **Atende:** UC-03 (passos 1 a 5, FA-05, FE-11).
- **Valida:** nada (só leitura).

### Estados obrigatórios

| Estado | O que o usuário vê | Ações possíveis |
|---|---|---|
| vazio | "Nenhum extrato registrado ainda." | voltar |
| carregando | indicação de leitura | voltar |
| preenchido | seletor de competência, total do mês e tabela dos registros | escolher competência, voltar |
| erro | a mensagem de ERR-09 | tentar de novo, voltar |
| sucesso | (igual a preenchido) | — |
| desabilitado | (não se aplica) | — |

## CMP-04 Selo do histórico no relatório

- **Papel:** dizer no relatório o que aconteceu com o histórico desta importação.
- **Entradas:** resultado do histórico: `registrado`, `substituido`, `mesmo-arquivo` (aviso de FA-04) ou erro (ERR-07 a ERR-14); total do mês de cada competência tocada.
- **Saídas:** pedido de nova tentativa (ERR-07); pedido de abrir o histórico.
- **Eventos:** `tentou-de-novo`, `abriu-historico`.
- **Atende:** UC-02 (passo 6, FA-04, FA-11, FE-03, FE-06 a FE-10).
- **Valida:** nada.

### Estados obrigatórios

| Estado | O que o usuário vê | Ações possíveis |
|---|---|---|
| vazio | (sem histórico na execução: não aparece) | — |
| carregando | "Gravando histórico…" | nenhuma |
| preenchido | "Registrado no histórico" ou "Substituído no histórico", com o total do mês | ver histórico |
| erro | a mensagem do ERR | tentar de novo (só ERR-07), ver histórico |
| sucesso | (igual a preenchido) | — |
| desabilitado | aviso de FA-04 na tela principal (não há relatório): "Este arquivo já foi importado em DD/MM/AAAA" | ver histórico |

---
