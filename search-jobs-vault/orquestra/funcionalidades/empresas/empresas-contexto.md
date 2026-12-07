---
tipo: contexto
funcionalidade: empresas
status: em-construcao
etapa: 4
criado: 2026-12-07
aliases: [empresas alvo, grandes empresas, empresas dos sonhos, target companies]
---
# 🧭 Empresas-alvo — grandes empresas do Brasil

> [!tldr] Em uma linha
> Lista das grandes empresas que eu sonho em entrar e onde cada uma publica vagas, para o agente varrer a cada rodada.

## Fatos que eu informei
- Citadas por mim: Itaú, Nestlé, Boticário. "Chega na casa de centenas."

## Lista com critério (proposta do agente)
- Lógica: nota de 0 a 3 em 4 critérios, com evidência: **alcance** (fluxo de pessoas: usuários, clientes, audiência no Brasil), **tech** (tamanho da engenharia e volume de vagas de dev), **marca** (rankings LinkedIn Top Companies, GPTW, maiores empresas) e **acesso** (júnior/pleno, remoto). Soma ≥ 10 = Tier 1; 7–9 = Tier 2; ≤ 6 = Tier 3. 108 empresas avaliadas: 16 no Tier 1, 71 no Tier 2, 19 no Tier 3, 2 descartadas. Dados e evidências: `Anexos/buscas-2026-12-07/empresas-tiers.json`.
- **Tier 1:** Mercado Livre, Nubank, Itaú, Bradesco, Santander, Magalu, Serasa Experian, Grupo Boticário, iFood, PicPay, Globo, Banco Inter, Hotmart, Vivo, Casas Bahia, UOL.
- **Tier 2 (amostra):** Localiza, XP, Stone, Ambev Tech, QuintoAndar, Wellhub, TOTVS, CI&T, VTEX, Zup, Nuvemshop, RD Saúde, Amazon, Google, Uber, OLX, Sicredi, C6, Creditas, Stefanini, Natura, Carrefour, 99, Shopee, Porto, Thoughtworks, TIM, Claro, Americanas, PagBank, Rede D'Or, Dasa, Renner, Azul, Webmotors; lista completa no anexo.
- BTG Pactual não é alvo de busca; vaga dela que aparecer sozinha conta normalmente.
- Regra de modalidade: igual às demais vagas (remoto ou São Luís), confirmada pelo humano em 2026-12-07.

## Como varrer
- Buscas em lote validadas: [[busca-plano-buscas-validadas]] (Gupy com filtro de empresa, LinkedIn com filtro `f_C` do Tier 1, Lever da CI&T, Gupy em São Luís).
- Portais confirmados em 2026-12-07: Itaú `vemproitau.gupy.io`; Globo `globo.gupy.io`; Casas Bahia `grupocasasbahia.gupy.io`; UOL `compass.gupy.io` e `edgeuol.gupy.io`; OLX `vemsergrupoolx.gupy.io`; Vivo na Gupy; Mercado Livre Eightfold; Santander Workday; Nubank, iFood, Inter, Stone, XP, QuintoAndar, C6, VTEX no Greenhouse; Hotmart Greenhouse EU; CI&T Lever; PicPay Oracle HCM; Magalu 99jobs; Bradesco portal próprio [a confirmar].
- Retrato de 2026-12-07: o Tier 1 tinha ~5 vagas remotas júnior/pleno de TI em 4 dias; bancos, Mercado Livre, Globo, Casas Bahia, Hotmart, PicPay e Magalu, nenhuma.

## O que já foi feito
- 2026-12-07: lista com critério e tiers; portais do Tier 1 varridos ([[diario-2026-12-07]], [[busca-plano-buscas-validadas]]).

## Mapa
- Regras: [[busca-contexto]] · Perfil: [[perfil-contexto]]

### 🔗 Conexões
- Mapa: [[moc-orquestra]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
