# Palco — notas para agentes

App pessoal (PWA, um único `index.html`, sem build) que gere ideias e posts para o LinkedIn. Interface em português de Portugal; os posts são em inglês.

## Arquitetura
- Este repositório (público, GitHub Pages): `index.html`, `sw.js`, `manifest.webmanifest`, ícones, `instrucoes-claude.md` (a app lê este ficheiro para o botão "Copiar instruções").
- Repositório privado `palco-dados`: `dados.json` (escrito **só** pela app, via GitHub Contents API com token fine-grained guardado em localStorage), `estado.json` (escrito **só** pelo GitHub Actions), `scripts/publicar.mjs` e `.github/workflows/publicar.yml`.
- Nunca pôr a app e o Actions a escrever no mesmo ficheiro: é isso que evita conflitos e publicações duplicadas.

## Modelo de dados (`dados.json`)
`{ versao, temas[], horario:{dias[0-6], hora:"HH:MM"}, tokenLinkedInEm, ideias:[{id,texto,tema,criadaEm,usada?}], posts:[{id,ideiaId,tema,texto,estado:"rascunho"|"agendado",agendadoPara,criadoEm,tentativa?}] }`

`estado.json`: `{ posts:{ [id]: {estado:"publicado"|"erro", em, urn?, link?, erro?, tentativa} }, alerta }`. Um post com erro volta a ser tentado quando `post.tentativa` > `estado.tentativa`.

## Regras
- Gravações na app passam sempre por `alterar(msg, fn)`: em conflito (409/422) recarrega e reaplica `fn`, por isso `fn` tem de ser idempotente.
- O texto vai para a API em formato "little text": escapar `\ | { } @ [ ] ( ) < > # * _ ~`; hashtags viram `{hashtag|\#|Tag}`.
- Privacidade primeiro: nada de analytics nem serviços de terceiros; a API do GitHub nunca vai para a cache do service worker.
- Ao mudar ficheiros da app, subir a versão de `CACHE` em `sw.js`.
