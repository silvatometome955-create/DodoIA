# Dodoi AI — versão para desenvolver pelo tablet

Esta versão é uma aplicação web instalável (PWA). Abre no Chrome Android e pode ser adicionada ao ecrã inicial.
Não precisa de Android Studio nem de computador para testar a interface.

IMPORTANTE: a interface ainda não gera vídeos reais. O backend `/api/videos` é um ponto de integração.
Para gerar animação 3D real, é necessário ligar um motor de vídeo alojado num servidor com GPU ou API com quota.
Não existe geração ilimitada de vídeo 3D gratuita garantida.

## Testar localmente
Os PWAs precisam de HTTPS ou localhost. Publica estes ficheiros num alojamento estático HTTPS.
Depois abre o endereço no Chrome Android > menu ⋮ > Adicionar ao ecrã inicial / Instalar app.

## Publicação
Podes carregar os ficheiros para um repositório GitHub através do navegador do tablet e ativar GitHub Pages.
O `index.html`, `manifest.webmanifest`, `sw.js` e `icon.svg` ficam na raiz publicada.
