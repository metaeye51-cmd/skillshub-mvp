# SkillsHub

**Instala skills de agentes firmadas, sin confiar a ciegas.**

Demo: ver enlace en la parte superior del README. La demo es estática y honesta: el control plane MVP corre local en memoria; no hay backend alojado ni checkout activo todavía.

## Capturas de la demo

[Ver la demo estática](https://zarzmra.github.io/skillshub-mvp/demo/)

### Escritorio (1440 × 900)

![Portada de SkillsHub en escritorio con los pasos de instalación local y la lista de skills de ejemplo](./images/landing-1440x900.png)

<details>
<summary>Ver la captura móvil (390 × 844)</summary>

![Portada de SkillsHub en una ventana de 390 píxeles de ancho con el enlace al código y los comandos de instalación](./images/landing-390x844.png)

</details>

## Gratis vs Pro/Cloud

|  | Gratis | Pro/Cloud |
|---|---|---|
| Precio sugerido | $0 | Founding Maintainer $99/mes · Founding Business $499/mes |
| Incluye | CLI local, registry público, install/publish/fork, firma Ed25519 e integridad | Sync en nube, colaboración de equipos, analíticas, marketplace premium, rollback alojado, auditoría y soporte |

## Apoyo / compra

- Hoy: GitHub Sponsors https://github.com/sponsors/zarzmra
- Checkout Stripe/Lemon Squeezy: preparado en especificación (`STRIPE_PRICE_FOUNDING`, `STRIPE_PRICE_BUSINESS` en `.env.example`), **no activo**. Activarlo requiere cuenta, productos/precios reales y webhook verificado; no tocar código de la landing para pegar el enlace final aquí y en README.
