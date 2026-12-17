---
tipo: decisao
funcionalidade: adaptacao
status: aprovada
criado: 2026-12-15
substitui:
---
# ✅ Perfil cita os requisitos da vaga que estão no meu perfil

- **Proposta (plano):** o Perfil mesclado recebia poucas inserções de palavras-chave. Na vaga Verity .NET Backend Júnior, SQL (PostgreSQL e Oracle) e SOLID ficaram só nas Tecnologias, embora a vaga peça os dois.
- **Decisão:** o agente acrescenta no texto do Perfil os requisitos da vaga que estão no meu perfil, sempre que fizer sentido para a vaga.
  - O meu texto segue como base; os requisitos entram em trechos curtos, encaixados nas frases que já existem.
  - **Omitir trechos fracos:** o objetivo do Perfil é dar match com a vaga sem perder a minha identidade. O agente pode tirar trechos sobre mim que não são ponto forte para o que a vaga pede (ex.: "pipelines de dados" numa vaga de backend .NET). As frases que mostram quem eu sou ficam, e a última frase fica inteira.
  - Só entra o que está no meu perfil. Requisito que não tenho fica de fora (ex.: Dynatrace na Verity).
  - Nome de tecnologia só entra se a vaga citar; requisito genérico fica genérico ([[adaptacao-decisao-2026-12-17-perfil-so-com-tecnologias-citadas]]).
  - O limite de 1000 caracteres continua ([[adaptacao-decisao-2026-12-14-curriculo-sucinto-com-match-total]]).
  - Soft skills e cultura da vaga entram como ideia, com as minhas palavras, nunca coladas ([[adaptacao-decisao-2026-12-17-soft-skills-com-as-minhas-palavras]]).
- **Alteração:** saiu o critério "poucas inserções". O humano pediu em 2026-12-15: "pode adicionar na descrição sempre que fizer sentido para a vaga". Depois: "o objetivo da descrição do perfil é dar match com a vaga ... mas sem perder minha identidade você pode omitir trechos sobre mim que não contar como ponto tão forte para oq recrutadores pedem".
- **Motivo:** o Perfil é lido primeiro na triagem. Requisito que eu tenho e que só aparece nas Tecnologias perde match.
- **Consequências:** toda adaptação confere os requisitos da vaga contra o Perfil e encaixa os que faltam e que eu tenho. Primeira aplicação: Verity, com "bancos relacionais (PostgreSQL e Oracle)" e "SOLID" (956 caracteres).

### 🔗 Conexões
- Funcionalidade: [[adaptacao-contexto]]
- Perfil: [[perfil-contexto]]
- Diário: [[diario-2026-12-15]]
- Alteração de um ponto: [[adaptacao-decisao-2026-12-17-perfil-so-com-tecnologias-citadas]]
- Soft skills: [[adaptacao-decisao-2026-12-17-soft-skills-com-as-minhas-palavras]]
- Projeto: [[geral-contexto]]
- Regras: [[manual-da-orquestra]]
