# Nyxel · FF Outfit Assets

Texturas de ropa (diffuse / albedo) extraídas de los AssetBundles del juego, para usar como catálogo de la **API de ropa** en la app Nyxel.

## Contenido

- **`outfits/`** — 8,501 archivos **WebP** (quality 85, mayoría 256x256 y 512x512), ~161 MB.
- **`catalog.json`** — índice de todos los items con metadata parseada (gender, body part, theme, variant).
- **`themes.json`** — índice invertido: cada tema/colección → lista de piezas.

## Estructura de `catalog.json`

```json
[
  {
    "id": "281_Male_Top_Cos_Yokai_Purple",
    "bundle": "281",
    "name": "Male_Top_Cos_Yokai_Purple_D",
    "gender": "male",
    "part": "top",
    "theme": "Yokai_Purple",
    "variant": "D",
    "file": "outfits/281_Male_Top_Cos_Yokai_Purple_D.webp",
    "w": 512, "h": 512, "bytes": 19030
  }
]
```

Campos clave:

| Campo | Descripción |
|---|---|
| `id` | ID único dentro de este catálogo (`bundle_name`) |
| `gender` | `male` / `female` / `""` (si no se pudo parsear) |
| `part` | `top`, `bottom`, `shoe`, `hair`, `accessory`, `hat`, `body`, `headadditive`, `upperbody`, etc. |
| `theme` | Nombre de la colección (`Yokai_Purple`, `Alicehatter`, `Dragonhunter`, …) |
| `variant` | `D` (diffuse), `D2`, `MM`, `MC`, `BJ` (variantes del asset) |
| `file` | Ruta relativa al WebP dentro de este repo |
| `w`, `h` | Dimensiones |
| `bytes` | Tamaño del WebP |

## Uso desde la app

Cada archivo es accesible directamente por URL vía `raw.githubusercontent.com`:

```
https://raw.githubusercontent.com/davidporfirio17-svg/nyxel-ff-assets/main/outfits/281_Male_Top_Cos_Yokai_Purple_D.webp
```

La app descarga el `catalog.json` una vez (2.4 MB), lo cachea local, y luego pide cada WebP on-demand cuando necesita mostrar la prenda de un jugador. Se recomienda caché local persistente (archivos ~5-50 KB cada uno).

## Top colecciones

| Set | Piezas |
|---|---:|
| Alicehatter | 35 |
| Sugarskull22 | 24 |
| Fashiontrends | 23 |
| Crystalslipper | 23 |
| Scorpion | 22 |
| Vampirebat | 20 |
| Onikoi | 20 |
| Blackgoldage | 20 |
| Surf | 19 |
| Cybermech | 19 |

**Total:** 1,784 colecciones únicas.

## Cobertura

- Male: 4,041 items
- Female: 2,262 items
- Sin género (VFX, extras): 2,198 items

### Lo que NO viene en v1

- **Banners** — no se detectaron en los bundles procesados (están en otros bundles del juego).
- **168 bundles cifrados** se contaron pero no se desencriptaron (requiere key AES del juego).
- Mapping `itemID numérico → asset_name` del juego → pendiente de añadir (necesario para que la API del jugador sepa qué prenda mostrar al recibir `clothesIDs[203012044, ...]`).

## Licencia

Assets propiedad de Garena. Este repositorio los organiza para uso interno de la app Nyxel. No redistribuir.
