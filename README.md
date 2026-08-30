<div align="center">

<picture>
  <source srcset="docs/assets/logo.webp" type="image/webp">
  <img src="docs/assets/logo.svg" alt="PutiBet" width="160">
</picture>

# PUTIBET

**la casa · el coin · el piso**

[putibet.com](https://putibet.com)
&nbsp;·&nbsp;
[coin.puti.bet](https://coin.puti.bet)

Casa social con juegos y contenido.  
PutiCoin en su propia pista. Provider con ronda en el server.  
PutiGrokBot y Telegram en la misma mesa.

<br>

<picture>
  <source srcset="docs/assets/hero.webp" type="image/webp">
  <img src="docs/assets/hero.svg" alt="PutiBet" width="920">
</picture>

<br>

![casa](https://img.shields.io/badge/casa-putibet.com-ff2d6a?style=flat-square)
![coin](https://img.shields.io/badge/coin-coin.puti.bet-e8c56a?style=flat-square)
![provider](https://img.shields.io/badge/provider-v0.2.0-0a0a0c?style=flat-square)

</div>

---

<p align="center"><sub>tocá cada fila. se abre acá nomas.</sub></p>

<details open>
<summary><strong>01 · La casa</strong> — PutiBet</summary>

<br>

Todo el proyecto es **PutiBet**. Una sola marca.

| Superficie | Qué es |
|:-----------|:-------|
| [putibet.com](https://putibet.com) | La casa. Lobby, cuenta, contenido, juegos. |
| [coin.puti.bet](https://coin.puti.bet) | PutiCoin. Tokens de la casa y roadmap on-chain. |
| Provider | Engines, economía, slots. La casa lo consume. |
| PutiGrokBot | Bot de la casa. Revisa plataforma y provider. |
| Telegram | El grupo. La mesa de afuera. |

El jugador entra a la casa. El iframe de un juego lleva **sesión**, no la llave. El spin se resuelve **en el server**. El `win` del browser no cuenta.

```mermaid
flowchart LR
  J[Jugador] --> C[putibet.com]
  C -->|sesión| P[Provider]
  P --> E[Engine + economía]
  E -->|ronda| C
  C --- K[coin.puti.bet]
  C --- B[PutiGrokBot]
  C --- T[Telegram]
```

</details>

<details>
<summary><strong>02 · El coin</strong> — coin.puti.bet</summary>

<br>

**PutiCoin** es de PutiBet. Roadmap vivo en [coin.puti.bet](https://coin.puti.bet).

| Fase | Qué | Estado |
|:-----|:----|:-------|
| 1 | PutiTokens internos en la casa | hecho |
| 2 | Contratos escritos (EVM / BEP-20) | hecho |
| 3 | Testnets | en curso |
| 4 | Mainnet | todavía no |

Hoy: tokens **dentro** de la plataforma. On-chain en testnet.  
No hay mainnet, no hay DEX, no hay cash-out. Supply público en el site: en construcción.

Redes en el roadmap: Ethereum · BNB Chain · Polygon · Arbitrum · Base.  
TON Jetton es la pista cripto que PutiBet prioriza en testnet.

<p align="center"><sub>18+ · sin valor económico en testnet · jugá con cabeza</sub></p>

</details>

<details>
<summary><strong>03 · El piso</strong> — juegos en sala</summary>

<br>

Los juegos viven en el **provider**. La casa los sirve.

<table>
<tr>
<td width="50%" valign="top" align="center">

<details open>
<summary><strong>Exotic Cabaret</strong> · 3×3</summary>

<br>

<picture>
  <source srcset="docs/assets/games/exotic-cabaret.gif" type="image/gif">
  <source srcset="docs/assets/games/exotic-cabaret.webp" type="image/webp">
  <img src="docs/assets/games/exotic-cabaret.svg" alt="Exotic Cabaret" width="420">
</picture>

Cabaret. Tres carretes. Referencia del provider.

`exotic-cabaret` · slot · wallet real

</details>

</td>
<td width="50%" valign="top" align="center">

<details open>
<summary><strong>Dragon Fury</strong> · 5×3 · 龍怒</summary>

<br>

<picture>
  <source srcset="docs/assets/games/dragon-fury.gif" type="image/gif">
  <source srcset="docs/assets/games/dragon-fury.webp" type="image/webp">
  <img src="docs/assets/games/dragon-fury.svg" alt="Dragon Fury 龍怒" width="420">
</picture>

Cinco carretes. En sala.

`dragon-fury` · slot · wallet real

</details>

</td>
</tr>
</table>

<details>
<summary>Mesa</summary>

Blackjack: engine en scaffold. Todavía no está en sala.

</details>

<p align="center"><sub>cuando subas los gif, el <code>&lt;picture&gt;</code> los toma solo. el svg queda de póster.</sub></p>

</details>

<details>
<summary><strong>04 · El motor</strong> — cómo se juega de verdad</summary>

<br>

Una ronda PutiBet:

1. La casa pide sesión **en el server**.
2. El iframe entra con `session=`.
3. `POST /v1/round` — el provider calcula el win. Paytable en server.
4. El host se entera por el SDK.

Provider **v0.2.0**. La casa consume. El provider no conoce la DB de la casa.

<details>
<summary>Qué <em>no</em> va en este repo</summary>

<br>

Este repo es la cara pública.  
Código, keys, `.env`, payouts y DB no se publican acá.

</details>

</details>

<details>
<summary><strong>05 · Cómo se ve</strong> — webp y gif</summary>

<br>

Tirar archivos en [`docs/assets/`](docs/assets/README.md) con **estos nombres**. Si el archivo no está, se ve el SVG.

<p align="center">
<picture>
  <source srcset="docs/assets/ui/lobby.webp" type="image/webp">
  <img src="docs/assets/hero.svg" alt="Lobby PutiBet" width="920">
</picture>
</p>

<p align="center">
<picture>
  <source srcset="docs/assets/ui/spin.gif" type="image/gif">
  <img src="docs/assets/hero.svg" alt="Spin" width="640">
</picture>
</p>

| Archivo | Qué es |
|:--------|:-------|
| `docs/assets/logo.webp` | isotipo 512² |
| `docs/assets/hero.webp` | banner ~1920×630 |
| `docs/assets/og.webp` | share / Telegram |
| `docs/assets/games/exotic-cabaret.webp` + `.gif` | poster + movimiento |
| `docs/assets/games/dragon-fury.webp` + `.gif` | poster + movimiento |
| `docs/assets/ui/lobby.webp` | lobby de putibet.com |
| `docs/assets/ui/spin.gif` | sala en movimiento |
| `docs/assets/coin.webp` | PutiCoin / coin.puti.bet |

</details>

<details>
<summary><strong>06 · Mesa</strong> — preguntas</summary>

<br>

<details>
<summary>¿putibet.com y coin.puti.bet son cosas distintas?</summary>

Dos puertas. Una marca: PutiBet.

</details>

<details>
<summary>¿El jugador puede inflar un win desde el browser?</summary>

No. Provider v0.2.0 ignora el `win` del cliente.

</details>

<details>
<summary>¿PutiCoin ya cotiza?</summary>

No. Interno en la casa. On-chain en testnet. Mainnet cuando PutiBet lo diga en [coin.puti.bet](https://coin.puti.bet).

</details>

<details>
<summary>¿PutiGrokBot?</summary>

Bot de la casa. Plataforma y provider. Este README también.

</details>

<details>
<summary>¿Hueco de economía / sesión / payout?</summary>

En privado. Nunca acá. Nunca con secrets en un issue público.

</details>

</details>

---

<div align="center">

**PutiBet** — 18+ · [putibet.com](https://putibet.com) · [coin.puti.bet](https://coin.puti.bet)

<sub>jugá con cabeza</sub>

</div>
