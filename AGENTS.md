# AGENTS.md

Regras para qualquer agente (Cursor ou outro) que trabalhe neste repositório.

Ordem de leitura: este arquivo, depois o `README.md` da raiz se ainda não tiver lido.

## Regras

- Uma publicação é um único arquivo `.md`, com cabeçalho YAML, dentro da pasta que corresponde ao tipo: `posts/`, `artigos/`, `editoriais/` ou `site-pessoal/`. Não deixe publicações na raiz e não crie uma pasta por publicação: os arquivos ficam soltos dentro da pasta do tipo.
- O nome do arquivo segue `YYYY-MM-DD-slug.md`. A data do nome é a mesma do campo `data`.
- O cabeçalho YAML é obrigatório e leva `titulo`, `tipo`, `projeto`, `data` e o mapa `links` (linkedin, medium, instagram, github, a-nevasca, site). `projeto` e os links podem ficar vazios. O `tipo` deve corresponder à pasta (`post`, `artigo`, `editorial`, `site-pessoal`).
- Não invente publicações reais. Arquivos de demonstração usam `exemplo: true`.
- Rode `npm run indices` depois de criar, editar, mover ou apagar uma publicação, e **antes** de commitar. Confira com `npm run indices:check`.
- Nunca edite à mão os `README.md` dentro de `posts/`, `artigos/`, `editoriais/` e `site-pessoal/`. Eles são gerados por `scripts/gerar-indices.mjs`.
- Use o modelo em `templates/publicacao.md`. Não coloque publicações em `templates/`.
- Commits, comentários de código e nomes de branch em inglês. Textos de publicação e documentação deste repo em pt-BR.
- Nunca grave senhas, tokens ou chaves em arquivo versionado. Segredos, se algum dia existirem, ficam no `.env`.
- Não abra pull request nem faça merge sem o Hil pedir. Este repo publica na `main` só quando ele pedir o push.

## Referências

| Arquivo | Para que serve | Quando ler |
| --- | --- | --- |
| `README.md` | visão geral, pastas, cabeçalho e como rodar o script | primeiro contato |
| `AGENTS.md` | regras para agentes e ordem de leitura | antes de qualquer tarefa |
