# 📻 Rádio Online Interativa

Site de página única (one-page) de rádio online: tema escuro, player no topo com tag **NO AR**, gênero/subgênero sintonizado e equalizador visual animado.

**Ao vivo:** https://metalsite.github.io/radio-online/

## Árvore de estações

Abaixo do player, um menu em árvore com linhas conectoras — um ramo aberto por vez:

- **Eletrônica** › House · Techno · Synthwave
- **Rock** › Indie · Clássico · Alternativo
- **Lo-Fi/Chill** › Lo-Fi Beats · Chillhop · Ambient
- **Jazz/Blues** › Jazz · Blues · Bossa Nova
- **Metal** › Thrash · Death/Thrash

Clicar num subgênero sintoniza a estação imediatamente, mantendo play/pause e volume.

## Como funciona

- O áudio vem de playlists do YouTube via **YouTube IFrame Player API**.
- O player de vídeo fica completamente invisível (1x1px, opacidade zero) — só o áudio toca.
- Controles próprios: Play/Pause, faixa anterior/próxima, volume com mudo, título e contador da faixa, progresso clicável, embaralhar e repetir.
- Atalhos de teclado e controles na tela de bloqueio do celular (Media Session).

## Trocar estações

Edite a estrutura `ESTACOES` no topo do JavaScript em `index.html`: cada gênero tem subgêneros com `playlistId` (ou `videoId` para mix único). Trocar uma estação = trocar 1 ID.

## Hospedagem

Arquivo único (`index.html`), sem build nem dependências — GitHub Pages (branch `main`, pasta raiz).
