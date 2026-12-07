# What I'm doing

Índice das publicações do Hil (Hilderney Tancredo Zapf Couto): um arquivo Markdown por peça, com cabeçalho padronizado, e um README em cada pasta gerado automaticamente a partir desses cabeçalhos.

Este repositório não substitui os canais. Ele só organiza o que foi publicado — ou o rascunho local — e aponta para LinkedIn, Medium, Instagram (`@hil.zapf`), GitHub, A Nevasca e o site pessoal.

## Pastas

| Pasta | O que entra aqui | Valor de `tipo` |
| --- | --- | --- |
| [`posts/`](posts/) | Posts curtos (LinkedIn, Instagram `@hil.zapf` e afins) | `post` |
| [`artigos/`](artigos/) | Artigos longos (Medium, LinkedIn Artigos e afins) | `artigo` |
| [`editoriais/`](editoriais/) | Editoriais, em especial os da A Nevasca | `editorial` |
| [`site-pessoal/`](site-pessoal/) | Textos e páginas do site pessoal | `site-pessoal` |

Cada pasta tem um `README.md` gerado pelo script. Não edite esses índices à mão.

Os arquivos `_exemplo-` não existem neste repo: os exemplos usam o nome normal `YYYY-MM-DD-exemplo-….md` e o campo `exemplo: true`. O script os inclui no índice com o rótulo `(exemplo)`. Apague ou troque esses quatro arquivos quando as publicações reais chegarem.

## Nome dos arquivos

```
YYYY-MM-DD-slug.md
```

A data do nome deve ser a mesma do campo `data` no cabeçalho. Use um slug curto, em minúsculas, com hífens.

## Cabeçalho

Toda publicação começa com um front matter YAML neste formato:

```yaml
---
titulo: Título da publicação
tipo: post
projeto: nome-do-projeto
data: YYYY-MM-DD
links:
  linkedin:
  medium:
  instagram:
  github:
  a-nevasca:
  site:
---
```

| Campo | Obrigatório | Descrição |
| --- | --- | --- |
| `titulo` | sim | Título que aparece no índice |
| `tipo` | sim | `post`, `artigo`, `editorial` ou `site-pessoal` — deve bater com a pasta |
| `projeto` | sim | Projeto, produto ou publicação à qual a peça se liga |
| `data` | sim | Data `YYYY-MM-DD` |
| `links` | não | Mapa de URLs por canal; chaves vazias são permitidas |
| `exemplo` | não | `true` marca o arquivo como exemplo; o índice acrescenta `(exemplo)` |

Canais previstos em `links`: `linkedin`, `medium`, `instagram`, `github`, `a-nevasca`, `site`. Só os que tiverem URL entram na coluna Canais do índice.

Há um modelo pronto em [`templates/publicacao.md`](templates/publicacao.md).

## Como gerar os índices

Não há dependências. O Node 18 ou superior basta (o script é ESM).

```bash
npm run indices
```

Isso lê os `.md` de cada pasta, valida o cabeçalho e reescreve o `README.md` correspondente. A tabela sai da mais recente para a mais antiga, neste formato: Data | Título (link para o arquivo) | Projeto | Canais.

Para conferir se os índices estão atualizados, sem escrever nada (útil no CI):

```bash
npm run indices:check
```

O modo `--check` termina com código 1 se algum README gerado estiver desatualizado ou ausente.

Avisos de validação (campo obrigatório faltando, data inválida, `tipo` diferente da pasta, nome fora do padrão) vão para a saída de erro e citam o nome do arquivo.

## Para agentes

Antes de qualquer alteração, leia [`AGENTS.md`](AGENTS.md).

| Arquivo | Para que serve | Quando ler |
| --- | --- | --- |
| `README.md` | visão geral e como rodar o script | primeiro contato |
| `AGENTS.md` | regras para agentes neste repositório | antes de qualquer tarefa |

## Índice

- 2026-12-04 — [O melhor do TI sempre foi a comunidade.](2026-12-04-melhor-do-ti-foi-a-comunidade.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7534641624342241281/)
- 2026-12-02 — [Soft skills: a régua moral/ética](2026-12-02-soft-skills-regua-moral-etica.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7533863759350607873/)
- 2026-11-30 — [Engenharia de prompt](2026-11-30-engenharia-de-prompt.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7533318960478392320/)
- 2026-11-30 — [Repost: falha crítica em plugin do WordPress](2026-11-30-repost-wordpress-wp-rocket.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7533250132138643457/) (link do post original)
- 2026-11-30 — [Mais uma melhoria por aqui](2026-11-30-mais-uma-melhoria-por-aqui.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7533183598951305216/)
- 2026-11-27 — [Repost: cadernos para anotar senhas](2026-11-27-repost-cadernos-para-senhas.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7532163235924504576/) (link do post original)
- 2026-11-27 — [Repost: OpenAI e os limites do GPT](2026-11-27-repost-openai-limites-gpt.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7532048561002192897/) (link do post original)
- 2026-11-26 — [Trabalhar junto com a IA](2026-11-26-trabalhar-junto-com-a-ia.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7531729895761190912/)
- 2026-11-25 — [Saudades da camiseta da escola](2026-11-25-saudades-camiseta-da-escola.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7531496941671620609/)
- 2026-11-25 — [Agilidade em projetos pequenos](2026-11-25-agilidade-projetos-pequenos.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7531493203108241409/)
- 2026-11-24 — [Saber usar IA virou o mínimo](2026-11-24-saber-usar-ia-virou-o-minimo.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7531005121636331520/)
- 2026-11-19 — [Interface de conexão](2026-11-19-interface-de-conexao.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7529193155452309504/)
- 2026-11-19 — [Repost: Guardar algo também é decidir o que realmente importa.](2026-11-19-repost-guardar-algo-que-importa.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7529182894364389376/) (link do post original)
- 2026-11-17 — [O mercado para Dev Junior na era da IA](2026-11-17-mercado-dev-junior-era-da-ia.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7528645828874416128/)
- 2026-11-17 — [Quando o agente para e pergunta](2026-11-17-agente-para-e-pergunta.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7528468408988753920/)
- 2026-11-16 — [Mais um dos momentos...](2026-11-16-mais-um-dos-momentos.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7528227161753870336/)
- 2026-11-13 — [Dica para quem posta vagas](2026-11-13-dica-para-quem-posta-vagas.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7527185180399235072/)
- 2026-11-13 — [Macros, scripts e LLMs](2026-11-13-macros-scripts-llms.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7527137019123163137/)
- 2026-11-12 — [Ikarus: protótipos do zero](2026-11-12-ikarus-prototipos-do-zero.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7526656339733970944/)
- 2026-11-10 — [Projeto com agentes começa antes do código.](2026-11-10-projeto-com-agentes-antes-do-codigo.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7525931642104852480/)
- 2026-11-09 — [Limpada no cérebro](2026-11-09-limpada-no-cerebro.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7525562678195482624/)
- 2026-11-06 — [Usuário do Linux por necessidade](2026-11-06-usuario-do-linux-por-necessidade.md) — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7524663672850534400/)
