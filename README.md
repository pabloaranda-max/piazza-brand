# Piazza Pasticcio — Brand Assets

## Colores

| Token | Hex | Uso |
|---|---|---|
| `--brand-green` | `#2f3e1e` | Primario — headers, CTAs, texto principal |
| `--brand-wine` | `#9b1e21` | Acento — categorías, badges críticos |
| `--brand-bone` | `#eee3ca` | Fondo cálido — cards, drawers |
| `--brand-yellow` | `#efa91e` | Acción — botones destacados, focus |
| `--brand-ink` | `#1f2916` | Texto sobre claro |
| `--brand-paper` | `#fffdf8` | Background base |

## Logos disponibles

| Archivo | Uso |
|---|---|
| `logo/icon-wine.png` | Medallón vino — fondos claros |
| `logo/icon-white.png` | Medallón blanco transparente — fondos oscuros |
| `logo/wordmark-wine.png` | Wordmark vino — fondos claros |
| `logo/wordmark-white.png` | Wordmark blanco transparente — fondos oscuros |
| `logo/wordmark-bone.png` | Wordmark hueso — fondos oscuros (alternativa cálida) |

## Uso en proyectos

### CSS variables
```css
@import url('https://raw.githubusercontent.com/pabloaranda-max/piazza-brand/main/colors.css');
```

### Logo en HTML sin servidor (base64)
Los archivos `base64/*.txt` contienen el `data:image/png;base64,...` listo para copiar en `src=""`.

```html
<!-- fondo claro -->
<img src="[contenido de base64/icon-wine.txt]" alt="Piazza Pasticcio">

<!-- fondo oscuro -->
<img src="[contenido de base64/icon-white.txt]" alt="Piazza Pasticcio">
```

### CSS Filter (alternativa sin base64)
Si ya tienes el logo wine y necesitas blanco en CSS:
```css
img.logo-white {
  filter: brightness(0) invert(1);
}
```

## Proyectos que usan estos assets

- `mantenimiento-restaurante` — Next.js, `public/branding/`
- `pricing-menu.html` — standalone HTML, logo embebido como base64
- `brainalimentarib2b` — frontend B2B
