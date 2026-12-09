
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

## Ruta A · Vengo de Figma

1. En Figma, abre el panel de **Variables** (*Local variables*).
2. Copia cada color a `$primitivos` y cada alias a `$tema` en `scss/abstracts/_tokens.scss`.
3. Copia tamaños de texto, espaciados y radios **en px**: la plantilla los convierte a rem.
4. No copies código de plugins de Figma: genera posiciones absolutas y medidas fijas.

## Commits

Un commit al final de cada sesión: `S01: tokens de color del caso 07`.

## Mediciones de `<main>`

He realizado las mediciones de las páginas Turnos y Confirmar reserva utilizando las herramientas de desarrollo del navegador, con tres tamaños de viewport diferentes y sin realizar scroll.

El objetivo es que `<main>` ocupe entre el 50 % y el 85 % de la superficie visible.

| Página | Viewport | Porcentaje | Captura |
| --- | --- | --- | --- |
| Turnos | 390 × 844 | 81,3 % | [index-390.png](docs/medidas/index-390.png) |
| Turnos | 768 × 1024 | 80,9 % | [index-768.png](docs/medidas/index-768.png) |
| Turnos | 1440 × 900 | 76,2 % | [index-1440.png](docs/medidas/index-1440.png) |
| Confirmar reserva | 390 × 844 | 81,3 % | [reservas-390.png](docs/medidas/reservas-390.png) |
| Confirmar reserva | 768 × 1024 | 80,9 % | [reservas-768.png](docs/medidas/reservas-768.png) |
| Confirmar reserva | 1440 × 900 | 72,3 % | [reservas-1440.png](docs/medidas/reservas-1440.png) |

**Resultado:** las seis mediciones cumplen el rango establecido.

### Corrección aplicada

Las primeras mediciones daban un 85,1 % a 390 px y un 88,6 % a 768 px, superando el límite máximo permitido.

Para solucionarlo, he modificado la clase `.contenedor` en `scss/layout/_contenedor.scss`, aumentando el margen lateral en móvil mediante `--espacio-m` y adelantando el margen ancho al breakpoint `md` en lugar de `lg`.

| Viewport | Antes | Después | Reducción |
| --- | --- | --- | --- |
| 390 × 844 | 85,1 % | 81,3 % | 3,8 puntos porcentuales |
| 768 × 1024 | 88,6 % | 80,9 % | 7,7 puntos porcentuales |

Con estos cambios he conseguido que el contenido principal disponga de más espacio lateral sin modificar el procedimiento de medición ni perjudicar los resultados en escritorio.

### Nota sobre la barra inferior fija

A 390 × 844 px, la barra de navegación inferior tiene una altura de 61 px.

El script original calcula la superficie de `<main>` dentro del viewport, pero no tiene en cuenta si otro elemento fijo se superpone sobre ella.

Para obtener una medición más precisa, he calculado la intersección entre `<main>` y la barra de navegación, descontando únicamente la superficie que queda cubierta.

| Página | Medición original | Medición descontando la barra |
| --- | --- | --- |
| Turnos | 81,3 % | 81,3 % |
| Confirmar reserva | 81,3 % | 74,9 % |

En Turnos, el cálculo complementario no ha detectado superficie superpuesta. En Confirmar reserva, el porcentaje se reduce en 6,4 puntos porcentuales.

Ambos resultados siguen estando dentro del rango establecido. Esta comprobación permite distinguir entre la superficie geométrica de `<main>` y la superficie que realmente queda visible para el usuario.
