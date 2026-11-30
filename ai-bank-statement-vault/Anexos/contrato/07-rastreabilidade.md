# Mapa de rastreabilidade

Uma linha por requisito. Célula vazia é lacuna: requisito sem UC, fluxo sem componente ou UC sem cenário de teste. A coluna Tela só é preenchida quando a tela existe (só com interface). O cenário de teste é o critério de aceite (AC-xx) que prova a linha.

| Requisito | UC | Fluxos | CMP | ENT | ERR | Tela (preencher depois) | Cenário de teste (AC-xx) |
|---|---|---|---|---|---|---|---|
| RF-01 | UC-01 | principal, FA-01, FE-01, FE-02 | CMP-01 | ENT-01 | ERR-01, ERR-03 | | AC-01, AC-02, AC-03, AC-04 |
| RN-01 | UC-01 | FE-01 | CMP-01 | ENT-01 | ERR-01 | | AC-03 |

| Requisito | UC | Fluxos | CMP | ENT | ERR | Tela (preencher depois) | Cenário de teste (AC-xx) |
|---|---|---|---|---|---|---|---|
| RF-02 | UC-02 | principal, FA-11, FE-03, FE-05, FE-06, FE-07, FE-08, FE-09 | CMP-04 | ENT-02 | ERR-07, ERR-08, ERR-09, ERR-10, ERR-11, ERR-12, ERR-13, ERR-24, ERR-25 | | AC-05, AC-09, AC-10, AC-11, AC-12, AC-13, AC-14, AC-15 |
| RN-02 | UC-02 | FE-10 | CMP-04 | ENT-02 | ERR-14 | | AC-16 |
| RN-03 | UC-02 | FA-02, FA-03 | CMP-02 | ENT-02 | — | | AC-06, AC-07 |
| RN-04 | UC-02 | FA-04 | CMP-04 | ENT-02 | — | | AC-08 |
| RF-03 | UC-03 | principal, FA-05, FE-11 | CMP-03 | ENT-02 | ERR-09 | | AC-17, AC-18, AC-19 |
| RN-05 | UC-03 | principal | CMP-03 | ENT-02 | — | | AC-17 |
| RNF-02 | UC-02, UC-03 | principal | — | ENT-02 | — | | AC-20 |
| RNF-03 | UC-02 | principal | — | ENT-02 | — | | AC-05 |

---

| Requisito | UC | Fluxos | CMP | ENT | ERR | Tela (preencher depois) | Cenário de teste (AC-xx) |
|---|---|---|---|---|---|---|---|
| RF-04 | UC-04 | principal | — | ENT-03, ENT-04 | — | relatório (existente) | AC-21, AC-22, AC-23, AC-24 |
| RF-05 | UC-04 | FA-06, FA-07, FA-08, FA-10 | — | ENT-03 | ERR-15 a ERR-23 | relatório (existente) | AC-25, AC-26, AC-27, AC-28, AC-29, AC-30, AC-32 |
| RF-06 | UC-04 | principal, FA-07, FA-10 | — | ENT-03 | ERR-15 a ERR-23 | relatório (existente) | AC-21 a AC-24, AC-26, AC-30 |
| RNF-04 | UC-04 | principal | — | ENT-03 | — | — | AC-31 |
| RNF-05 | UC-04 | principal | — | ENT-03 | — | — | AC-31 |
| RN-06 | UC-04 | principal, FA-07 | — | ENT-03, ENT-04 | ERR-16, ERR-17, ERR-20, ERR-21, ERR-22 | — | AC-21 a AC-24, AC-26, AC-27, AC-32 |
| RN-07 | UC-04 | passo 3, FA-08 | — | ENT-03 | ERR-23 | — | AC-29 |
| RN-08 | UC-04 | passo 6, FA-09 | — | ENT-04 | ERR-19 | — | AC-22, AC-24, AC-28 |
| RN-09 | UC-04 | passo 5 | — | ENT-03, ENT-04 | ERR-22 | — | AC-22, AC-23, AC-24 |
| RN-10 | UC-04 | FA-07 | — | ENT-03 | — | — | AC-26 |

---
