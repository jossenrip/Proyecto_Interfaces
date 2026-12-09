# PádelComunidad 2.0 · Plantilla de partida

Proyecto integrador de **Diseño de Interfaces Web (0615) · 2.º DAW**.
Todo el alumnado parte de esta plantilla, use o no Figma.

## Puesta en marcha (2 minutos)

Requisitos: **Node.js 12.22 o superior** y **VS Code**. Compruébalo con `node -v` y `npm -v`.

Las dependencias (Sass y Stylelint) ya vienen dentro de la carpeta `node_modules`: **no hace falta ejecutar `npm install`** ni tener conexión a internet.

```bash
npm run dev        # compila scss/ → css/estilos.css y vigila cambios
```

Abre `guia.html` con **Live Preview** (clic derecho → *Show Preview*) o con tu navegador.
Al abrir la carpeta, VS Code te propondrá las extensiones recomendadas: acéptalas.

| Script | Qué hace |
| --- | --- |
| `npm run dev` | Compila en modo vigilancia mientras trabajas |
| `npm run build` | Compila una vez |
| `npm run lint` | Revisa el SCSS con las reglas del proyecto |
| `npm run check` | `build` + `lint`. **Debe terminar sin errores antes de cada commit** |

## Estructura

```text
scss/
├── main.scss          Hoja maestra: solo @use, en orden
├── _capas.scss        Orden de la cascada con @layer
├── abstracts/         No genera CSS: tokens, funciones, mixins, verificador de contraste
│   └── _tokens.scss   ← ÚNICA fuente de verdad del diseño. Empiezas aquí.
├── tokens/            Convierte los tokens Sass en Custom Properties (:root) y gestiona el tema
├── base/              Reset y estilos de etiquetas HTML (sin clases)
├── layout/            Estructura de página (contenedor, rejillas)
├── components/        Bloques BEM: botón (resuelto), turno (por hacer), guía
└── utilities/         Clases de utilidad; única capa donde se permite !important
css/estilos.css        Hoja compilada: la única que enlazan los HTML. No la edites a mano.
guia.html              Guía de estilo viva
docs/                  Ficha de caso, decisiones de diseño, registro de licencias
```

## Reglas que comprueba la plantilla

- **Contraste**: Sass detiene la compilación si un par de `$pares-contraste` no llega al mínimo, en tema claro u oscuro.
- **Stylelint**: hexadecimales solo en `_tokens.scss`, especificidad máxima (0,2,0), nada de IDs ni `!important`, BEM, anidado ≤ 3, prohibido `@import`.
- **Mobile-First**: prohibido utilizar `max-width` en las media queries. Los breakpoints se aplican mediante el mixin `desde()`.

## Ruta A · Vengo de Figma

1. En Figma, abre el panel de **Variables** (*Local variables*).
2. Copia cada color a `$primitivos` y cada alias a `$tema` en `scss/abstracts/_tokens.scss`.
3. Copia tamaños de texto, espaciados y radios **en px**: la plantilla los convierte a rem.
4. No copies código de plugins de Figma: genera posiciones absolutas y medidas fijas.

## Commits

Un commit por cada paso indicado en el enunciado.
Antes de realizar cada commit se ejecuta `npm run check`.

## Mediciones de `<main>`

Mediciones iniciales de la Fase 3, anteriores a las correcciones del layout.

| Página | Viewport | Porcentaje | Captura |
| --- | --- | --- | --- |
| Turnos | 390 × 844 | 85,1 % | [index-390.png](docs/medidas/index-390.png) |
| Turnos | 768 × 1024 | 88,6 % | [index-768.png](docs/medidas/index-768.png) |
| Turnos | 1440 × 900 | 76,2 % | [index-1440.png](docs/medidas/index-1440.png) |
| Confirmar reserva | 390 × 844 | 85,1 % | [reservas-390.png](docs/medidas/reservas-390.png) |
| Confirmar reserva | 768 × 1024 | 88,6 % | [reservas-768.png](docs/medidas/reservas-768.png) |
| Confirmar reserva | 1440 × 900 | 72,2 % | [reservas-1440.png](docs/medidas/reservas-1440.png) |

### Corrección aplicada

Las primeras mediciones daban 85,1 % a 390 px y 88,6 % a 768 px, superando el límite del 85 % establecido en el enunciado.

Para corregirlo, se ha aumentado el margen lateral en móvil mediante el token `--espacio-m` y se ha adelantado el margen ancho al breakpoint `md` en lugar de `lg`.

Las seis mediciones y sus capturas se actualizarán después de finalizar las correcciones del layout.

### Nota sobre la barra fija

La barra de navegación inferior puede ocultar parte de `<main>` en dispositivos móviles. El script de medición oficial no descuenta esta superficie.

El porcentaje realmente visible se calculará nuevamente a 390 × 844 px después de realizar las mediciones definitivas.
