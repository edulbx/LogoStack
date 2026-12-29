# LogoStack Estúdio (ramo `estudio`)

Site estático da LogoStack como estúdio de jogos e apps, usado como site da empresa na conta de organização da Google Play.

- Página inicial: `index.html` (Luccar, apps, como fazemos, sobre, contato)
- Política de privacidade do Luccar (PT + EN): `luccar/privacidade/index.html`, servida em `/luccar/privacidade`
- Braço Modal: página `braco-modal/index.html` e política (PT + EN) `braco-modal/privacidade/index.html`
- Bíblia AI: página `biblia-ai/index.html` e política (PT + EN) `biblia-ai/privacidade/index.html`
- Atalhos: `/privacidade` e `/privacy` redirecionam para a política
- Imagens em `img/`, estilo em `css/site.css`, rotas em `vercel.json`

Publicado no projeto Vercel **logostack-estudio** (separado do `logo-stack`, que é o site da consultoria no ramo `main`).
Cada política acompanha o app dela; se um mudar, mude o outro:
- Luccar: `public/privacy.html` do ramo `play-store` em `edulbx/jogo-do-carro`
- Braço Modal: `www/privacy.html` em `edulbx/braco-guitarra-app`
- Bíblia AI: o que o app envia está em `docs/google-play/conteudo-do-app.md` do ramo `play-store` em `edulbx/bible-ai`

Base: prévia "LogoStack Estúdio" do Claude, de 15/11/2026.
