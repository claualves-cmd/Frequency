# FREQUENCY — in’trujah

Player de música pessoal, feito para ouvir as músicas de **in’trujah** diretamente no telemóvel ou no computador.

**My world. My music.**

## O que faz

- Biblioteca central partilhada com a família: as músicas carregadas na pasta `music/` aparecem ao tocar em **Atualizar**
- Guarda cópias no dispositivo para ouvir offline
- Importa ficheiros de áudio locais, se quiseres
- Mantém as músicas disponíveis depois de fechar e reabrir a app
- Pesquisa, favoritos e filtro só de favoritos
- Apagar músicas da biblioteca
- Reprodução aleatória e repetição
- Temporizador para parar a reprodução
- Visualizador de áudio com três modos: Laser, Orbit e Thunder
- Cinco temas visuais
- Retoma a última música e a posição onde ficou
- Controlos do sistema através de Media Session
- Atalhos de teclado no computador
- Instalável como PWA e utilizável offline depois da primeira visita

## Biblioteca central e privacidade

O link da app deve ser partilhado só com a família próxima. Quem receber o link consegue abrir a app e ouvir as músicas da pasta `music/`.

As cópias guardadas para offline e as músicas importadas manualmente ficam localmente no navegador, através de IndexedDB.

## Utilização

Abre a app pelo link partilhado, entra em **Biblioteca** e toca em **Atualizar**. Para ouvires sem internet, usa o botão de download ao lado da música.

Para adicionar músicas à biblioteca central, carrega os ficheiros de áudio para a pasta `music/` deste repositório e faz commit. O nome do ficheiro passa a ser o título mostrado na app.

Atalhos:

- `Espaço` — reproduzir / pausar
- `←` / `→` — recuar / avançar 10 segundos
- `↑` / `↓` — volume

## Estrutura

- `index.html` — interface, player e biblioteca local
- `manifest.webmanifest` — dados para instalação como app
- `sw.js` — cache para funcionamento offline
- `icon.svg` — ícone da app
- `music/` — músicas da biblioteca central partilhada com a família
