# Competição musical

Mata-mata de músicas em uma única página HTML. Importa playlists do Spotify e do YouTube, mostra a chave completa e permite ouvir prévias.

## 1. Subir no GitHub Pages

1. Crie um repositório público no GitHub, por exemplo `competicao-musical`.
2. Envie o arquivo `index.html` para a raiz do repositório.
3. Em **Settings → Pages**, em "Build and deployment", escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
4. O site ficará em `https://SEU-USUARIO.github.io/competicao-musical/`.

## 2. Configurar o Spotify

1. Acesse https://developer.spotify.com/dashboard e crie um app.
2. Em "Redirect URIs", adicione exatamente: `https://SEU-USUARIO.github.io/competicao-musical/` (com a barra final).
3. Marque a opção Web API.
4. Copie o **Client ID** e cole em `CONFIG.spotifyClientId` no `index.html`.

Requisitos e limites do Spotify:
- A conta que faz o login precisa ter Spotify Premium.
- Um app no modo pessoal aceita até 5 usuários autorizados. Cada pessoa que for importar precisa ser adicionada ao app pelo dashboard.

## 3. Configurar o YouTube

1. No Google Cloud Console, crie um projeto e ative a **YouTube Data API v3**.
2. Crie uma chave de API em "Credenciais".
3. Restrinja a chave a **Referenciadores HTTP** com `https://SEU-USUARIO.github.io/*`.
4. Cole a chave em `CONFIG.youtubeApiKey` no `index.html`.

A chave fica visível no código da página. Por isso a restrição por referenciador é obrigatória.

## 4. Editar a configuração

Abra `index.html` no GitHub, clique no lápis e troque os dois valores em `CONFIG` no início do script. Salve com "Commit changes". O site atualiza em um minuto.

## Limites conhecidos

- As prévias do Spotify só tocam quando a API envia `preview_url` para a faixa. Algumas faixas não têm.
- O YouTube toca o trecho pelo player oficial. Os vídeos que bloqueiam incorporação não tocam.
- A lista é guardada só na sessão da aba. Ao recarregar a página, ela some.
- Nenhum dos dois serviços foi testado com credenciais reais por mim. Teste com uma playlist sua antes do campeonato.
