# Palco

Sistema pessoal de publicações no LinkedIn: ideias → rascunhos com o Claude → revisão → agendamento → publicação automática.

```
 Telemóvel (app Palco)           Claude (projeto "Palco")         GitHub (palco-dados, privado)        LinkedIn
 ─────────────────────           ────────────────────────         ─────────────────────────────        ────────
 1. Regista/dita ideias  ──►  2. Gera rascunhos em inglês
 3. Importa, revê, agenda ◄──      (bloco JSON)
                          ──────────────────────────────────►  dados.json
                                                               Actions (relógio Cloudflare) ─────►  post publicado
                          ◄──────────────────────────────────  estado.json (publicado / erro)
```

- **palco** (este repositório, público, GitHub Pages): a app.
- **palco-dados** (privado): os teus dados e o GitHub Actions que publica.

## Configuração (uma vez, ~30 min)

### 1. Repositórios
1. Cria `jokasman/palco` **público** com o conteúdo desta pasta. Settings → Pages → Deploy from branch → `main` / root.
2. Cria `jokasman/palco-dados` **privado** com o conteúdo da pasta `palco-dados`. O branch tem de se chamar `main`.

### 2. App no LinkedIn
1. Em linkedin.com/developers → **Create app**. O LinkedIn pede uma Página associada: se não fores administrador da página da empresa, cria uma Página simples tua só para isto.
2. Separador **Products**: adiciona **Share on LinkedIn** e **Sign In with LinkedIn using OpenID Connect** (ambos self-serve).
3. **Docs and tools → OAuth Token Tools → Token generator**: escolhe a app, fluxo "Member authorization code", scopes `openid`, `profile`, `w_member_social`. Autoriza e copia o token. Se o gerador se queixar do redirect URL, adiciona em **Auth → Authorized redirect URLs** o endereço que ele indicar e repete.
4. Em `palco-dados` → Settings → Secrets and variables → Actions → **New repository secret**: `LINKEDIN_TOKEN` = o token.

> O token dura **60 dias**. A app avisa-te 10 dias antes. Para renovar: repete o passo 3–4 e carrega em "Renovei hoje" na Config. da app.

### 3. Token do GitHub para a app
GitHub → Settings → Developer settings → **Fine-grained tokens** → Generate:
- Repository access: **só** `palco-dados`
- Permissions: **Contents: Read and write**, **Actions: Read and write**
- Expiração: 1 ano

Este token fica guardado apenas no telemóvel (localStorage).

### 4. App
1. Abre `https://jokasman.github.io/palco/` no telemóvel e instala ("Adicionar ao ecrã principal").
2. Config.: repositório `jokasman/palco-dados` + token do GitHub → **Ligar**.
3. Define dias e hora de publicação (por omissão terça e quinta às 08:00) e a data do token do LinkedIn.

### 5. Projeto no Claude
Cria um projeto "Palco" no Claude e cola nas instruções o texto de `instrucoes-claude.md` (na app: Config. → "Copiar instruções do projeto").

## Uso semanal

1. **Durante a semana:** depois de uma implementação, formação ou especificação, regista a ideia (dá para ditar 🎤).
2. **Uma vez por semana (~30 min):** seleciona 2–3 ideias → "Gerar rascunhos" (copia o pedido) → cola no projeto Palco do Claude → responde às perguntas dele → quando devolver o JSON, copia-o → "Importar".
3. Em Rascunhos: revê, completa os `[CONFIRMAR: …]` (a app não deixa agendar enquanto houver algum) e agenda. A data proposta é a próxima vaga do horário depois do agendamento mais distante (os novos posts vão sempre para a frente).
4. Publica sozinho, até ~6 min depois da hora marcada: um Worker do Cloudflare (`palco-relogio`, ver o README do `palco-dados`) verifica de 5 em 5 minutos se há um post na hora e arranca o GitHub Actions. O agendador do próprio GitHub não serve para isto (atrasa-se horas). Rede de segurança: se abrires a app e houver um post na hora e por publicar, a app lança a publicação (e avisa se o relógio parecer parado). "Publicar já" envia na hora.

## Carrosséis

Ao registar uma ideia, escolhe o formato **Carrossel**. O Claude escreve os slides (6–10), e no editor vês a pré-visualização, podes editar, reordenar, acrescentar ou remover slides. Ao carregar em **Agendar**, a app gera o PDF e envia-o para `palco-dados/media/`. O visual (nome, linha por baixo e cor) muda-se em Config.

## Notas

- Publica no máximo **um post por execução**, para nunca saírem vários seguidos.
- Se a publicação falhar, o post aparece em Agendados com o erro e o botão "Tentar de novo". Falhas do token aparecem como aviso vermelho no topo, e o GitHub manda-te um email.
- Versão da API: variável `LINKEDIN_VERSION` em `palco-dados` (por omissão `202608`). Quando o LinkedIn retirar essa versão (~1 ano), muda para uma mais recente no formato `AAAAMM`.
- Custos: zero. O Actions gasta ~1 min por post (mais 1–2 execuções de reserva por dia), dos 2000 grátis por mês para repositórios privados; o Worker cabe no plano grátis do Cloudflare.
