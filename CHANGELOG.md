# Changelog

## 1.5.1
- Inicialização do Phaser passou a tentar jsDelivr e, em caso de falha, unpkg.
- `js/game.js` só é carregado depois que `window.Phaser` estiver disponível.
- Adicionada mensagem visível de diagnóstico para falhas de CDN ou do arquivo principal, em vez de tela preta sem explicação.
- Incluído botão para recarregar a página após corrigir conexão/arquivos.
- Atualizados parâmetros de cache para a versão 1.5.1.

## 1.5.0
- A expressão “Tente novamente” foi removida da mensagem de recuperação.
- Ao chegar a zero de vida, Sol recupera automaticamente 3 pontos no mesmo lugar, sem reiniciar fase ou progresso.
- A mensagem é apenas visual e desaparece por temporizador nativo do navegador.
