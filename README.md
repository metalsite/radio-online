# 📻 Rádio Online

Site de página única (one-page) de rádio online: tema escuro, card central estilo player, tag **AO VIVO** pulsante e equalizador visual animado.

**Ao vivo:** https://metalsite.github.io/radio-online/

## Como funciona

- O áudio vem de uma playlist do YouTube via **YouTube IFrame Player API**.
- O player de vídeo fica completamente invisível (1x1px, opacidade zero) — só o áudio toca.
- Controles próprios na interface: Play/Pause, faixa anterior/próxima, volume com mudo, título e contador da faixa, progresso clicável, embaralhar e repetir.
- Atalhos de teclado e controles na tela de bloqueio do celular (Media Session).

## Trocar nome ou playlist

Edite o bloco `CONFIG` no topo do JavaScript em `index.html`:

- `nome` / `slogan` — nome da rádio exibido no card.
- `PLAYLIST_ID` — ID da playlist ou a URL completa dela (aceita os dois).
- `VIDEO_IDS` — lista opcional de IDs de vídeos; se preenchida, tem prioridade sobre a playlist.

Playlist padrão: *Old-School Thrash Metal* (pública).

## Hospedagem

Arquivo único (`index.html`), sem build nem dependências — pronto para GitHub Pages (branch `main`, pasta raiz).
