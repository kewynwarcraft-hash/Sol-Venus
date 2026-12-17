# Sol & Vênus — O Fragmento de Luz

**Versão 1.5.1 — carregamento com CDN alternativo e diagnóstico de inicialização**

Uma aventura narrativa em pixel art sobre presença, confiança, cuidado e autoconhecimento.

## Publicar no GitHub Pages

1. Extraia o ZIP.
2. Envie TODO o conteúdo extraído diretamente para a raiz do repositório; `index.html`, `style.css`, `manifest.webmanifest`, `js/` e `assets/` devem ficar no primeiro nível.
3. Faça o commit na branch `main`.
4. Em **Settings → Pages**, use **Deploy from a branch**, branch `main`, pasta `/(root)`.
5. Aguarde o deploy e abra o endereço publicado.

## Testar localmente

Na pasta em que está `index.html`, execute `python -m http.server 8000` e abra `http://localhost:8000`.

## Se aparecer erro de inicialização

O jogo carrega Phaser 3.90.0 pela internet, tentando primeiro jsDelivr e depois unpkg. Se os dois CDNs falharem, a página mostra uma mensagem explicativa em vez de permanecer preta. Confirme que o dispositivo tem internet e que `js/game.js` e a pasta `assets/` foram enviados à raiz do repositório.

## Controles

- WASD / setas: movimentar.
- J / Espaço: atacar ou executar ação indicada.
- E: interagir.
- ESC: pausa no jogo; volta ao menu na seleção de capítulos.
- No celular: jogue na horizontal e use os controles na tela.

## Observações

- Projeto estático, sem servidor próprio.
- O Phaser é carregado por CDN e precisa de conexão com a internet ao iniciar.
- O manifesto e os ícones PWA estão incluídos.
- Não abra `index.html` diretamente pelo gerenciador de arquivos; use HTTP local ou GitHub Pages.
