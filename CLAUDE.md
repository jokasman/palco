# Palco — notas para agentes

App pessoal (PWA, um único `index.html`, sem build) que gere ideias e posts para o LinkedIn. Interface em português de Portugal; os posts são em inglês.

## Arquitetura
- Este repositório (público, GitHub Pages): `index.html`, `sw.js`, `manifest.webmanifest`, ícones, `instrucoes-claude.md` (a app lê este ficheiro para o botão "Copiar instruções").
- Repositório privado `palco-dados`: `dados.json` (escrito **só** pela app, via GitHub Contents API com token fine-grained guardado em localStorage), `estado.json` (escrito **só** pelo GitHub Actions), `scripts/publicar.mjs`, `.github/workflows/publicar.yml` e `worker/` (relógio no Cloudflare, só lê).
- Nunca pôr a app e o Actions a escrever no mesmo ficheiro: é isso que evita conflitos e publicações duplicadas.

## Modelo de dados (`dados.json`)
`{ versao, temas[], horario:{dias[0-6], hora:"HH:MM"}, tokenLinkedInEm, carrossel:{nome,cargo,cor}, ideias:[{id,texto,tema,formato:"texto"|"carrossel",criadaEm,usada?}], posts:[{id,ideiaId,tema,tipo:"texto"|"carrossel",texto,titulo?,slides?:[{titulo,texto,grafico?:{tipo:"barras"|"colunas"|"linha"|"numero"|"antes-depois",dados:[{rotulo,valor,destaque?}],unidade,fonte}}],documento?,estado:"rascunho"|"agendado",agendadoPara,criadoEm,tentativa?}] }`

`estado.json`: `{ posts:{ [id]: {estado:"publicado"|"erro", em, urn?, link?, erro?, tentativa} }, alerta }`. Um post com erro volta a ser tentado quando `post.tentativa` > `estado.tentativa`.

## Carrosséis
- Os slides são desenhados em `<canvas>` (1080×1350, `desenharSlide`) e juntos num PDF sem bibliotecas (`montarPdf`: uma imagem JPEG por página).
- O PDF é gerado e enviado para `palco-dados/media/{id}.pdf` só ao **agendar**. Guardar como rascunho um carrossel agendado devolve-o a rascunho, para o PDF nunca ficar desatualizado.
- Gráficos: `desenharGrafico` (só slides do meio). No editor os dados escrevem-se como `Rótulo: valor` por linha, `*` no fim para destacar (`textoParaDados`).
- No Actions: Documents API (`initializeUpload` → PUT → esperar `AVAILABLE`) e depois post com `content.media`.

## Regras
- O agendador do GitHub Actions atrasa-se horas (ou não corre): quem arranca o `publicar.yml` à hora é o Worker do Cloudflare `palco-relogio` (`palco-dados/worker/`, cron de 5 em 5 min; só faz dispatch se houver um post devido e nenhuma execução a correr). A regra de "post devido" está em `postsDevidos` (Worker) e `pendente` (`publicar.mjs`): mudar as duas juntas.
- Rede de segurança: ao carregar, `publicarAtrasados()` lança o workflow se houver um post na hora e por publicar (no máximo de 10 em 10 min, `palco.lancado` em localStorage) e avisa se o atraso passar 15 min (relógio parado). O `concurrency` do workflow e o checkout de `github.ref` (ponta do ramo) impedem publicações duplicadas: não os tirar.
- Gravações na app passam sempre por `alterar(msg, fn)`: em conflito (409/422) recarrega e reaplica `fn`, por isso `fn` tem de ser idempotente.
- O texto vai para a API em formato "little text": escapar `\ | { } @ [ ] ( ) < > # * _ ~`; hashtags viram `{hashtag|\#|Tag}`.
- Privacidade primeiro: nada de analytics nem serviços de terceiros; a API do GitHub nunca vai para a cache do service worker.
- Ao mudar ficheiros da app, subir a versão de `CACHE` em `sw.js` (é o número que aparece no fundo de Config., "Palco vN").
