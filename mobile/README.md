# Nexus Player no iPhone (teste)

O app do iPhone é o próprio site da raiz do repositório dentro de um WebView nativo (Capacitor).
Nada aqui muda o site publicado no GitHub Pages.

- `package.json` / `capacitor.config.json`: Capacitor, ID `com.nexusworksdigital.nexusplayer`.
- `icon-1024.png`: ícone provisório, ampliado de `icons/nexus-player-apple-v5.png` (180 px). Troque por uma arte de 1024 px antes de publicar na loja.
- O fluxo `.github/workflows/ios-testflight.yml` copia o site para `mobile/www`, troca os caminhos `/NEXUS-PLAYER/` por `/`, gera o projeto iOS e envia ao TestFlight.

Limitações: sem service worker no app (o próprio app já carrega tudo localmente); músicas são escolhidas pelo seletor de arquivos do iPhone.
