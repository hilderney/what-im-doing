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
| `projeto` | não | Projeto, produto ou publicação à qual a peça se liga; pode ficar vazio |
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

## Índices por pasta

Os índices ficam no `README.md` de cada pasta, gerados pelo script: [posts](posts/README.md), [artigos](artigos/README.md), [editoriais](editoriais/README.md) e [site pessoal](site-pessoal/README.md).
