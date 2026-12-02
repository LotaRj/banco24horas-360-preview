# Banco24Horas 360 preview

Prévia interna das máquinas Banco24Horas (ATM Max, ATM Padrão, Mini) em 360°.

- `index.html`: giro pelo scroll (seção fixa na tela, cada máquina dá uma volta completa enquanto a página rola). JS puro, sem dependências: os frames são pré-carregados como ImageBitmap e desenhados num canvas, para não piscar.
- `arrastar.html`: versão com a lib js-cloudimage-360-view 4.9.5 (arrastar, autoplay, zoom, tela cheia).
- `img/<produto>/1.webp` a `36.webp`: 36 frames por produto, um a cada 10°, WebP sem fundo.

Site estático, sem build.
