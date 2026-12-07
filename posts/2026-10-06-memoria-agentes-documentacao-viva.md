---
titulo: No dia a dia de quem constrói com agentes, “memória” costuma virar atalho: snippet, embedding, trecho de chat antigo. O problema não é lembrar demais — é lembrar errado.
tipo: post
projeto: 
data: 2026-10-06
links:
  linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7513302493666189312/
  medium:
  instagram:
  github:
  a-nevasca:
  site:
---

# No dia a dia de quem constrói com agentes, “memória” costuma virar atalho: snippet, embedding, trecho de chat antigo. O problema não é lembrar demais — é lembrar errado.

2026-10-06 · [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7513302493666189312/)

No dia a dia de quem constrói com agentes, “memória” costuma virar atalho: snippet, embedding, trecho de chat antigo. O problema não é lembrar demais — é lembrar errado.
Ressalva importante: o ponto de partida é o ensaio Agents Don’t Need Memory, no blog do Kevin Liao (https://lnkd.in/dNEfZep9) — e o autor também apresenta o próprio plugin OSS Operator Memory. É opinião de builder + pitch de ferramenta; sem evals formais. Não é paper neutro. Ainda assim, a tese é útil para quem vive Applied Prompt Engineering nos bastidores.
A tese: agentes não precisam de memória vetorial de conversas. Precisam de documentação viva — Markdown versionado, auditável, reescrito quando a verdade muda. Sem append.
No feed do HN, o consenso ecoa o que muitos builders sentem na prática: contexto inchado piora; modelos tendem a anexar em vez de substituir; e — como escreveu mgfist — “most constraints live outside the code.” O que precisa ser obedecido muitas vezes não cabe em prosa: cabe em hook, linter, teste.
O que muda no dia a dia?
Você para de tratar AGENTS.md como depósito. Fica mínimo: overview, setup/test/lint, convenções que o código não mostra, pointers. Só adiciona regra quando o agente repete o mesmo erro. O frequente vai no AGENTS.md; o ocasional, em skill/rule com glob; o raro, no prompt da sessão. E update = replace — nunca a pilha de [DEPRECATED] que confunde a próxima sessão.
AGENTS.md sozinho não basta. Um cérebro em Markdown (specs, decisões enxutas, índices) só funciona com o loop: consultar → construir → atualizar — com review humano no que for para o repositório.
Como Liao resume: “Facts should be rewritten when truth changes. No appending.”
Qual tem sido o maior atrito no teu fluxo: docstring stale, contexto inchado, ou regra que o agente ignora até virar hook?
