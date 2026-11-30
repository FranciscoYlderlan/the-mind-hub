# Atores e perfis (ATR)

Quem interage com o sistema e o que cada perfil pode fazer. A permissão é checada no servidor; a tela só esconde o que o perfil não pode.

| ID | Ator | Quem é | Pode | Não pode |
|---|---|---|---|---|
| ATR-01 | Visitante | Ainda não entrou | Ver as salas | Reservar |
| ATR-02 | Cliente | Entrou com conta própria | Criar e cancelar as próprias reservas | Ver reservas de outros |
| ATR-03 | Administrador | Gerencia o sistema | Tudo do cliente; cadastrar salas | — |

## Matriz de permissões

| Ação | ATR-01 | ATR-02 | ATR-03 |
|---|---|---|---|
| Ver salas | sim | sim | sim |
| Criar reserva | não | sim | sim |
| Cadastrar sala | não | não | sim |

| ID | Ator | Quem é | Pode | Não pode |
|---|---|---|---|---|
| ATR-04 | Usuário do app | Quem opera o conciliador na máquina (app desktop, um usuário só, sem login) | Importar extrato, substituir ou cancelar reimportação, ver o histórico | Editar ou apagar registro à mão pela tela [a confirmar] |

Matriz: ATR-04 = sim em "Importar extrato com histórico" e "Ver total do mês e histórico".

---

| ID | Ator | Quem é | Pode | Não pode |
|---|---|---|---|---|
| ATR-05 | Usuário do conciliador | Pessoa que usa o app desktop para conciliar extratos | Escolher o extrato e ler o relatório da leitura | Forçar a leitura por código quando a prova falha |

Matriz: linha nova "Ler extrato PDF" → ATR-05: sim.

---
