# Assets — PutiBet

Este folder es la sala de imágenes de la landing.

El README de la raíz ya apunta acá. GitHub usa `<picture>`: si existe el `.webp` / `.gif`, lo muestra. Si no, queda el `.svg` de póster.

## Qué tirar (mismos nombres, no otros)

```
docs/assets/
  logo.webp              isotipo, 512×512, fondo oscuro
  hero.webp              banner, ~1920×630
  og.webp                share / Telegram, 1200×630
  coin.webp              PutiCoin / coin.puti.bet
  games/
    exotic-cabaret.webp  poster 16:10
    exotic-cabaret.gif   spin o intro, loop, < 8 MB
    dragon-fury.webp
    dragon-fury.gif
  ui/
    lobby.webp           lobby de putibet.com
    spin.gif             movimiento de sala
```

Los `.svg` de acá no se tocan: son fallback. Se pisan los webp/gif **al lado**, no en otro path.

## Cómo se ve bien

- Fondo `#0a0a0c` o transparente sobre oscuro.
- Una foto nítida > collage.
- GIF: loop corto, sin watermark, sin texto de “demo”.
- Nada de keys, pantallas de `.env`, phpMyAdmin, ni payouts reales.

PutiBet. Punto.
