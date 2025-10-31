# blogformando

Site estático inspirado no LiveJournal do filme *A Rede Social*. Usa Eleventy + Netlify CMS para administração.

## Como usar localmente
1. `git clone <seu-repo-url>`
2. `npm install`
3. `npm run start` (abre em http://localhost:8080)

## Deploy na Netlify
1. Crie um repositório GitHub chamado `blogformando` e envie os arquivos.
2. No Netlify: New site → Import from Git → escolha GitHub → selecione `blogformando`.
3. Build command: `npm run build`
   Publish directory: `_site`
4. Após deploy, habilite Identity (Site settings → Identity → Enable Identity).
5. Em Identity, clique em Invite users e cadastre seu e-mail.
6. Em Identity, Settings → Services → habilite Git Gateway.
7. Vá para `https://yoursite.netlify.app/admin` → login → crie posts.
