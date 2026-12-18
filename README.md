# PádelComunidad 2.0 · Residencial Los Almendros

Proyecto integrador de **Diseño de Interfaces Web (0615) · 2.º DAW**.

Portal web para consultar los turnos y simular la reserva de las pistas de pádel de una comunidad de propietarios. El proyecto corresponde al **Caso 07**, Residencial Los Almendros.

**Alumno:** José Manuel Sendra

**Estado:** fases 1, 2 y 3 completadas. Fase 4 en desarrollo (S09).

El proyecto se desarrolla con HTML semántico, CSS y Sass, siguiendo la estrategia Mobile-First y las reglas de accesibilidad y mantenimiento de la asignatura. Las reservas, pagos y datos de la comunidad son ficticios. No existe un servidor de reservas ni se realizan pagos reales.

## Índice

- [Puesta en marcha](#puesta-en-marcha)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Páginas y navegación](#páginas-y-navegación)
- [Fase 1 · Sistema de diseño](#fase-1--sistema-de-diseño)
- [Fase 2 · Estructura HTML y navegación](#fase-2--estructura-html-y-navegación)
- [Fase 3 · Diseño responsive](#fase-3--diseño-responsive)
- [Fase 4 · Interfaz y hojas alternativas](#fase-4--interfaz-y-hojas-alternativas)
- [Validación y mantenimiento](#validación-y-mantenimiento)
- [Documentación del proyecto](#documentación-del-proyecto)

## Puesta en marcha

Requisitos: Node.js (la plantilla declara la versión 12.22 o superior), npm, VS Code y un navegador compatible con las funcionalidades CSS utilizadas.

Si la carpeta `node_modules` ya está disponible, no es necesario volver a instalar las dependencias. Si se clona el repositorio y no se dispone de ellas, se pueden instalar con:

```bash
npm ci
```

Para compilar y comprobar el proyecto:

```bash
npm run check
```

En Windows, si PowerShell bloquea los scripts de npm, se puede utilizar el ejecutable CMD sin modificar la política de ejecución:

```powershell
npm.cmd run check
```

| Script | Función |
| --- | --- |
| `npm run dev` | Compila Sass en modo vigilancia |
| `npm run build` | Genera `css/estilos.css` |
| `npm run lint` | Comprueba los archivos SCSS con Stylelint |
| `npm run check` | Ejecuta compilación y lint |

Después de compilar, se puede abrir [index.html](index.html) o [guia.html](guia.html) con Live Preview en VS Code o con el navegador.

## Estructura del proyecto

```text
scss/
├── main.scss          Hoja maestra que integra los módulos
├── _capas.scss        Orden de las capas de cascada
├── abstracts/         Tokens, funciones, mixins, breakpoints y contraste
├── tokens/            Custom Properties y gestión del tema
├── base/              Reset, elementos HTML y estados comunes
├── layout/            Contenedores, rejillas y distribución responsive
├── components/        Componentes reutilizables con metodología BEM
├── themes/            Hoja alternativa de impresión
└── utilities/         Clases de utilidad
css/
└── estilos.css        Hoja de estilos generada mediante Sass
docs/
├── ficha-caso.md      Datos del caso asignado
├── decisiones.md      Justificación de las decisiones de diseño
├── check.md           Actividades de comprobación
├── mapa-navegacion.drawio
├── mapa-navegacion.svg
├── alternativas/      Comparación de alternativas responsive
├── cascada/           Evidencias de la cascada de la Fase 3
├── medidas/           Mediciones del contenido principal
├── tipografia/        Comprobaciones de tipografía fluida
├── validacion/        Evidencias de validación HTML
└── fase4/
    ├── estados/       Estados de los controles
    ├── invitados/     Módulo condicional
    ├── cascada/       Conflictos de especificidad y orden
    ├── temas/         Selector de tema y mediciones
    └── impresion/     Hoja de impresión y justificante
img/                   Recursos visuales
```

La fuente de verdad del sistema de diseño es [`_tokens.scss`](scss/abstracts/_tokens.scss). Los HTML enlazan `css/estilos.css`, que se genera automáticamente y no se debe editar a mano.

## Páginas y navegación

| Página | Archivo | Función |
| --- | --- | --- |
| Turnos | [index.html](index.html) | Consulta de horarios y elección del turno |
| Confirmar reserva | [reservas.html](reservas.html) | Resumen, invitados y aceptación de las normas |
| Justificante | [justificante.html](justificante.html) | Datos de la reserva |
| Mis turnos | [mis-turnos.html](mis-turnos.html) | Consulta de reservas y acciones |
| Normas | [normas.html](normas.html) | Normas de utilización de las pistas |
| Aviso legal | [aviso-legal.html](aviso-legal.html) | Información legal del portal |
| Privacidad | [privacidad.html](privacidad.html) | Información sobre protección de datos |
| Incidencias | [incidencias.html](incidencias.html) | Formulario de comunicación de incidencias |

La [guía de estilo](guia.html) permite consultar los componentes de la interfaz. Se mantienen también las plantillas de [tarea](plantilla-tarea.html) y [lectura](plantilla-lectura.html).

El menú principal contiene Turnos, Mis turnos y Normas. Los enlaces legales y de incidencias se encuentran en el pie de página.

## Fase 1 · Sistema de diseño

**Estado: completada.**

He elegido la ruta B del proyecto: diseño directamente en código con Visual Studio Code y una guía de estilo viva, sin trasladar interfaces desde Figma.

### Identidad visual y tokens

| Elemento | Decisión |
| --- | --- |
| Caso | Residencial Los Almendros, caso 07 |
| Tono de acento | Azul, OKLCH 262° |
| Paleta | Escala de acento de 50 a 950; temas claro y oscuro |
| Tipografía | `system-ui`, base de 16 px en móvil y 18 px en escritorio |
| Escala tipográfica | Razón 1,2 en móvil y 1,25 en escritorio; valores fluidos con `clamp()` |
| Espaciado | Escala basada en múltiplos de 4 px, de 4 a 64 px |
| Radios | 8 px en controles y 12 px en tarjetas |
| Objetivos táctiles | Mínimo de 44 px en los controles previstos |

Los colores semánticos, los tamaños y los espaciados se centralizan en mapas Sass y se publican mediante Custom Properties. El verificador de contraste analiza los pares definidos en el sistema de diseño.

### Componentes de la guía

- Botones y sus principales estados.
- Tarjetas de turno: disponible, seleccionado y ocupado.
- Selector de invitados de 0 a 3 mediante controles radio.
- Aviso de pago mediante Bizum.
- Tabla de colores y escala tipográfica.

Las alternativas de color, tipografía, herramientas y tecnología están justificadas en [decisiones.md](docs/decisiones.md). Los datos asignados al proyecto se recogen en la [ficha del caso](docs/ficha-caso.md).

## Fase 2 · Estructura HTML y navegación

**Estado: completada.**

En esta fase se ha trasladado el sistema de diseño a las páginas del portal, separando las páginas de tarea de las de lectura.

- Elaboración del [mapa de navegación](docs/mapa-navegacion.svg), con su [archivo editable](docs/mapa-navegacion.drawio).
- Creación de las plantillas reutilizables de tarea y lectura.
- Organización del HTML mediante `header`, `nav`, `main` y `footer`.
- Formularios con etiquetas y agrupaciones semánticas; tablas con encabezados y descripción.
- Navegación común y enlaces legales del pie de página.
- Enlace para saltar al contenido principal y uso de `aria-current` en la navegación.
- Validación de los documentos HTML y corrección de los errores detectados durante el desarrollo.

Las evidencias disponibles se encuentran en [docs/validacion/](docs/validacion/). La página de incidencias, trabajada durante las comprobaciones anteriores, se consolida e integra en la Fase 4.

## Fase 3 · Diseño responsive

**Estado: completada (S06 y S07).**

He aplicado una estrategia Mobile-First utilizando los breakpoints `md` (768 px), `lg` (1024 px) y `xl` (1440 px), mediante el mixin `desde()`.

### Decisiones de distribución

| Elemento | Móvil | Tableta y escritorio |
| --- | --- | --- |
| Navegación | Barra inferior fija | Cabecera desde `md` |
| Turnos | Rejilla adaptable | Más columnas según el espacio disponible |
| Confirmar reserva | Resumen encima del formulario | Dos columnas desde `lg`, resumen lateral sticky |
| Páginas de lectura | Índice y contenido en vertical | Índice lateral desde `lg` |

La rejilla de turnos utiliza `repeat(auto-fill, minmax(min(100%, 14rem), 1fr))`, sin fijar el número de columnas por dispositivo.

He utilizado una misma estructura HTML para móvil y escritorio, sin duplicar la navegación. Se comprobó el orden del foco mediante teclado y el comportamiento a 360, 768 y 1440 px.

### Mediciones de `<main>` (S07)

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

#### Corrección aplicada

Las primeras mediciones daban un 85,1 % a 390 px y un 88,6 % a 768 px, superando el límite máximo permitido.

Para solucionarlo, he modificado la clase `.contenedor` en `scss/layout/_contenedor.scss`, aumentando el margen lateral en móvil mediante `--espacio-m` y adelantando el margen ancho al breakpoint `md` en lugar de `lg`.

| Viewport | Antes | Después | Reducción |
| --- | --- | --- | --- |
| 390 × 844 | 85,1 % | 81,3 % | 3,8 puntos porcentuales |
| 768 × 1024 | 88,6 % | 80,9 % | 7,7 puntos porcentuales |

Con estos cambios he conseguido que el contenido principal disponga de más espacio lateral sin modificar el procedimiento de medición ni perjudicar los resultados en escritorio.

#### Nota sobre la barra inferior fija

A 390 × 844 px, la barra de navegación inferior tiene una altura de 61 px.

El script original calcula la superficie de `<main>` dentro del viewport, pero no tiene en cuenta si otro elemento fijo se superpone sobre ella.

Para obtener una medición más precisa, he calculado la intersección entre `<main>` y la barra de navegación, descontando únicamente la superficie que queda cubierta.

| Página | Medición original | Medición descontando la barra |
| --- | --- | --- |
| Turnos | 81,3 % | 81,3 % |
| Confirmar reserva | 81,3 % | 74,9 % |

En Turnos, el cálculo complementario no ha detectado superficie superpuesta. En Confirmar reserva, el porcentaje se reduce en 6,4 puntos porcentuales.

Ambos resultados siguen estando dentro del rango establecido. Esta comprobación permite distinguir entre la superficie geométrica de `<main>` y la superficie que realmente queda visible para el usuario.


### Comparación de alternativas y cascada

Se comparó una barra inferior fija frente a un menú superior no fijo en la página Normas, a 390 × 844 px. Se eligió la barra inferior por facilitar la navegación con el pulgar y mantener los enlaces accesibles durante el desplazamiento.

| Alternativa | Inicio | Después de hacer scroll |
| --- | --- | --- |
| Barra inferior fija | [Captura](docs/alternativas/menu-inferior.png) | [Captura](docs/alternativas/menu-inferior-scroll.png) |
| Menú superior no fijo | [Captura](docs/alternativas/menu-superior.png) | [Captura](docs/alternativas/menu-superior-scroll.png) |

También se analizó el conflicto de cascada de `.menu__lista`. Las declaraciones pertenecen a la capa `layout` y tienen la misma especificidad (0,1,0); desde 768 px prevalece la declaración posterior aplicable.

| Viewport | Display aplicado | Evidencia |
| --- | --- | --- |
| 390 × 844 | grid | [Captura](docs/cascada/conflicto-menu-390.png) |
| 768 × 1024 | flex | [Captura](docs/cascada/conflicto-menu-768.png) |

### Tipografía fluida

La función Sass `fluido()` genera valores CSS con `clamp()`. Se midió el tamaño del horario de las tarjetas de turno (`.turno__hora`) mediante `getComputedStyle()`.

| Viewport | Tamaño | Evidencia |
| --- | --- | --- |
| 390 × 844 | 19,2926 px | [Captura](docs/tipografia/tipografia-390.png) |
| 768 × 1024 | 20,4493 px | [Captura](docs/tipografia/tipografia-768.png) |
| 1440 × 900 | 22,5008 px | [Captura](docs/tipografia/tipografia-1440.png) |

En la revisión final de la fase se completaron 21 comprobaciones: siete páginas a 360, 768 y 1440 px, sin desbordamientos generales, contenido tapado ni problemas de foco detectados en esas pruebas.

Las decisiones y sus alternativas están desarrolladas en [decisiones.md](docs/decisiones.md).

## Fase 4 · Interfaz y hojas alternativas

**Estado: en desarrollo (S08 completada; S09 en curso).**

La finalidad de esta fase es mejorar los estados interactivos, la accesibilidad, la gestión de temas y la adaptación al medio impreso sin incorporar JavaScript.

### S08 · Incidencias y token de error

Se ha integrado la página `incidencias.html` en la navegación del pie y se ha añadido el token semántico de error al sistema de color. La Custom Property `--color-error` permite mantener la coherencia de los estados de validación en los distintos temas.

### S08 · Estados de los controles

Se han creado los módulos [`_estados.scss`](scss/base/_estados.scss) y [`_campo.scss`](scss/components/_campo.scss) para unificar los estados interactivos y la presentación de los campos.

Se han revisado el foco visible, los controles desactivados y la validación de la fecha en Turnos, la aceptación de normas en Confirmar reserva y los campos de Incidencias, incluido el correo opcional. Se conservan los controles nativos y se evita comunicar los errores únicamente mediante el color.

| Evidencia | Captura |
| --- | --- |
| Fecha inicial | [01-fecha-inicial.png](docs/fase4/estados/01-fecha-inicial.png) |
| Fecha incorrecta | [02-fecha-error.png](docs/fase4/estados/02-fecha-error.png) |
| Fecha corregida | [03-fecha-corregida.png](docs/fase4/estados/03-fecha-corregida.png) |
| Normas sin aceptar | [04-normas-error.png](docs/fase4/estados/04-normas-error.png) |
| Normas aceptadas | [05-normas-corregido.png](docs/fase4/estados/05-normas-corregido.png) |
| Incidencias: estado inicial | [06-incidencias-inicial.png](docs/fase4/estados/06-incidencias-inicial.png) |
| Incidencias: errores | [07-incidencias-errores.png](docs/fase4/estados/07-incidencias-errores.png) |
| Correo incorrecto | [08-correo-invalido.png](docs/fase4/estados/08-correo-invalido.png) |
| Correo opcional | [09-correo-opcional.png](docs/fase4/estados/09-correo-opcional.png) |
| Invitados: foco mediante teclado | [10-invitados-foco.png](docs/fase4/estados/10-invitados-foco.png) |
| Botón desactivado | [11-boton-disabled.png](docs/fase4/estados/11-boton-disabled.png) |
| Botón tras interacción con ratón | [12-boton-sin-foco-raton.png](docs/fase4/estados/12-boton-sin-foco-raton.png) |

### S08 · Módulo condicional de invitados

El formulario de reserva utiliza `:has()`, `:where()`, `:checked` y un bucle Sass `@for` para mostrar el aviso de Bizum únicamente si se seleccionan invitados. La lógica está limitada a `.reserva__formulario` para no alterar el aviso de la guía.

| Invitados | Aviso | Importe |
| --- | --- | --- |
| 0 | Oculto | — |
| 1 | Visible | 1,50 € |
| 2 | Visible | 3,00 € |
| 3 | Visible | 4,50 € |

Se han realizado 23 comprobaciones de funcionamiento, responsive, accesibilidad y regresión.

| Evidencia | Captura |
| --- | --- |
| Sin invitados | [01-sin-invitados.png](docs/fase4/invitados/01-sin-invitados.png) |
| Un invitado | [02-un-invitado.png](docs/fase4/invitados/02-un-invitado.png) |
| Dos invitados | [03-dos-invitados.png](docs/fase4/invitados/03-dos-invitados.png) |
| Tres invitados | [04-tres-invitados.png](docs/fase4/invitados/04-tres-invitados.png) |
| Tres invitados en escritorio | [05-tres-invitados-escritorio.png](docs/fase4/invitados/05-tres-invitados-escritorio.png) |
| Aviso de la guía | [06-aviso-guia.png](docs/fase4/invitados/06-aviso-guia.png) |
| Bucle Sass y CSS generado | [07-bucle-for-css.png](docs/fase4/invitados/07-bucle-for-css.png) |

### S08 · Conflictos de cascada y especificidad

Se han reproducido y resuelto dos conflictos controlados del módulo de invitados:

- **Capas:** una regla en `layout` pierde frente a una regla normal en `components` aun teniendo mayor especificidad. Se devuelve la regla a la capa correspondiente.
- **Orden de declaración:** ante reglas de la misma capa y especificidad (0,2,0), gana la última declaración aplicable. Se coloca la ocultación general antes del bucle de importes.

Se utiliza `:has(:where(...))` para mantener la especificidad de los selectores condicionales en (0,2,0), evitando `!important`.

| Evidencia | Captura |
| --- | --- |
| Conflicto entre capas | [01-conflicto-capas.png](docs/fase4/cascada/01-conflicto-capas.png) |
| Conflicto entre capas resuelto | [02-conflicto-capas-resuelto.png](docs/fase4/cascada/02-conflicto-capas-resuelto.png) |
| Conflicto por orden | [03-conflicto-orden.png](docs/fase4/cascada/03-conflicto-orden.png) |
| Conflicto por orden resuelto | [04-conflicto-orden-resuelto.png](docs/fase4/cascada/04-conflicto-orden-resuelto.png) |

### S09 · Selector de tema

Se ha incorporado el componente [`_tema.scss`](scss/components/_tema.scss) en las ocho páginas principales, en la guía y en las dos plantillas. El selector ofrece Sistema, Claro y Oscuro.

- `color-scheme` establece el esquema de color y las reglas con `:has()` permiten seleccionar el tema manualmente.
- Los controles radio están agrupados con `fieldset` y `legend`.
- Se han comprobado el nombre accesible, el foco mediante teclado y objetivos táctiles de al menos 44 × 44 px.
- La selección inicial es Sistema. La elección manual no se guarda al navegar a otra página, puesto que no se utiliza JavaScript ni almacenamiento.
- Se han completado 66 comprobaciones de la matriz de páginas, temas y criterios, además de diez comprobaciones adicionales.

#### Nuevas mediciones de `<main>`

Tras añadir el selector de tema se repitió la medición sin scroll a 390 × 844 px, con el tema Sistema. Se utilizó el mismo cálculo geométrico de la Fase 3, sin descontar posibles superposiciones de elementos fijos.

| Página | Fase 3 (geométrica) | Fase 4 | Diferencia | Mínimo | Cumple |
| --- | --- | --- | --- | --- | --- |
| Turnos | 81,3 % | 75,0 % | −6,3 pp | 50 % | Sí |
| Confirmar reserva | 81,3 % | 75,0 % | −6,3 pp | 50 % | Sí |

La cabecera ocupa más espacio, pero ambos porcentajes conservan un margen de 25 puntos porcentuales respecto al mínimo exigido. No se han reducido los objetivos táctiles. La medición complementaria de la Fase 3 que descuenta la barra inferior se mantiene por separado.

| Evidencia | Captura |
| --- | --- |
| Tema claro | [01-tema-claro.png](docs/fase4/temas/01-tema-claro.png) |
| Tema oscuro | [02-tema-oscuro.png](docs/fase4/temas/02-tema-oscuro.png) |
| Sistema con preferencia clara | [03-sistema-claro.png](docs/fase4/temas/03-sistema-claro.png) |
| Sistema con preferencia oscura | [04-sistema-oscuro.png](docs/fase4/temas/04-sistema-oscuro.png) |
| Preferencia manual | [05-preferencia-manual.png](docs/fase4/temas/05-preferencia-manual.png) |
| Foco mediante teclado | [06-foco-teclado.png](docs/fase4/temas/06-foco-teclado.png) |
| Nombre accesible | [07-nombre-accesible.png](docs/fase4/temas/07-nombre-accesible.png) |
| Objetivos táctiles | [08-objetivos-tactiles.png](docs/fase4/temas/08-objetivos-tactiles.png) |
| Bizum en oscuro | [09-reserva-bizum-oscuro.png](docs/fase4/temas/09-reserva-bizum-oscuro.png) |
| Error de incidencias en oscuro | [10-incidencias-error-oscuro.png](docs/fase4/temas/10-incidencias-error-oscuro.png) |
| Medición de Turnos | [11-main-index-390.png](docs/fase4/temas/11-main-index-390.png) |
| Medición de Confirmar reserva | [12-main-reservas-390.png](docs/fase4/temas/12-main-reservas-390.png) |

### S09 · Hoja alternativa de impresión

Se ha integrado el módulo [`themes/impresion`](scss/themes/_impresion.scss) mediante Sass. El mapa `$impresion` contiene 16 tokens semánticos de color y un bucle `@each` los genera en el medio impreso.

El orden de la cascada es:

```css
@layer reset, tokens, base, layout, components, impresion, utilities;
```

La capa `impresion` permite que estas reglas prevalezcan sobre los temas y los estilos de pantalla dentro de `@media print`.

- Formato A4 y márgenes de 15 mm mediante `@page`.
- Negro sobre blanco e independencia del tema seleccionado.
- Ocultación del menú, selector de tema, enlace de salto, botones y enlaces legales del pie.
- Distribución de bloques y eliminación de fondos decorativos de cabecera y pie.
- Dirección de los enlaces pertinentes mediante `::after`; se excluyen anclas internas, correo y marca.
- Prevención de cortes de listas de definición, tablas y avisos mediante `break-inside: avoid`.

Se han completado 41 comprobaciones de impresión, prioridad de capas, independencia de temas, comportamiento a 390 y 1440 px y regresiones.

### S09 · Justificante en PDF

Se ha generado el justificante mediante la función Guardar como PDF de Chrome, partiendo del tema oscuro.

| Característica | Resultado |
| --- | --- |
| Formato | A4 vertical |
| Páginas | 1 |
| Márgenes definidos por CSS | 15 mm |
| Colores | Negro sobre blanco |
| Datos | Completos y legibles |
| Texto | Seleccionable |
| Controles interactivos | Ocultos |

Documento: [justificante.pdf](docs/justificante.pdf). El nombre debe mantenerse en minúsculas para que coincida con la ruta del enunciado y de la documentación.

| Evidencia | Captura |
| --- | --- |
| Justificante en oscuro | [01-justificante-oscuro.png](docs/fase4/impresion/01-justificante-oscuro.png) |
| Impresión a 1440 px | [02-impresion-1440.png](docs/fase4/impresion/02-impresion-1440.png) |
| Impresión a 390 px | [03-impresion-390.png](docs/fase4/impresion/03-impresion-390.png) |
| Conflicto entre capas | [04-conflicto-capas-impresion.png](docs/fase4/impresion/04-conflicto-capas-impresion.png) |
| Tokens de impresión | [05-tokens-impresion.png](docs/fase4/impresion/05-tokens-impresion.png) |
| Elementos ocultos | [06-elementos-ocultos.png](docs/fase4/impresion/06-elementos-ocultos.png) |
| Enlaces impresos | [07-enlaces-impresion.png](docs/fase4/impresion/07-enlaces-impresion.png) |
| Prevención de cortes | [08-break-inside.png](docs/fase4/impresion/08-break-inside.png) |
| CSS generado | [09-css-impresion-generado.png](docs/fase4/impresion/09-css-impresion-generado.png) |
| Restauración de pantalla | [10-restauracion-pantalla.png](docs/fase4/impresion/10-restauracion-pantalla.png) |
| Vista previa del PDF | [11-vista-previa-pdf.png](docs/fase4/impresion/11-vista-previa-pdf.png) |
| Justificante final | [12-justificante-pdf-final.png](docs/fase4/impresion/12-justificante-pdf-final.png) |

### S09 · Barra de ocupación en Mis turnos (en curso)

La implementación local añade una columna de ocupación a la tabla de Mis turnos, con ejemplos del 75 % (3 de 4 plazas) y del 50 % (2 de 4 plazas). El dato porcentual se transmite mediante `--ocupacion`; el componente utiliza una rejilla, un pseudoelemento y un degradado lineal con valor de reserva del 0 %. El texto de ocupación permite interpretar el dato sin depender solo del color.

También se ha incorporado la cancelación deshabilitada en el caso en que falten menos de dos horas, con un motivo visible y una descripción asociada al control.

La integración local y las primeras comprobaciones se han realizado. Falta completar la revisión responsive a 360 px, el contraste del indicador, el valor de reserva, las evidencias finales y el commit. El desplazamiento horizontal debe limitarse al contenedor de la tabla y no afectar a toda la página.

### Estado de la Fase 4

| Tarea | Estado |
| --- | --- |
| Incidencias y token de error | Completada |
| Estados de los controles | Completada |
| Módulo condicional de invitados | Completada |
| Conflictos de especificidad y cascada | Completada |
| Selector de tema y nuevas mediciones | Completada |
| Hoja alternativa de impresión | Completada |
| Generación del justificante PDF | Completada |
| Barra de ocupación y cancelación deshabilitada | En curso: validación final y evidencias pendientes |
| Revisión y entrega final de la Fase 4 | Pendiente |

Los commits de S08 y los de selector de tema, impresión y PDF de S09 ya se encuentran en el historial del repositorio.

## Validación y mantenimiento

Las reglas de Stylelint incluyen:

- Nomenclatura BEM en minúsculas.
- Especificidad máxima (0,2,0) y ausencia de selectores ID.
- Colores hexadecimales únicamente en el archivo de tokens y sin nombres de color directos.
- Anidado máximo de tres niveles.
- Uso de `@use` y `@forward` en lugar de `@import`.
- Mobile-First mediante el mixin `desde()`, sin media queries de tipo `max-width`.
- Sin `!important` en las reglas habituales; se respetan las excepciones previstas en el reset y las utilidades.

Durante el desarrollo he comprobado la compilación Sass, el resultado de Stylelint, el comportamiento de los controles mediante teclado, los estados de error, los diseños responsive y la adaptación al medio impreso. Las pruebas manuales y las capturas se documentan en los apartados correspondientes.

Antes de cada commit:

```powershell
npm.cmd run check
git diff --check
git status --short
```

En sistemas donde npm puede ejecutarse directamente se puede sustituir `npm.cmd` por `npm`.

Se mantiene un historial de commits por sesión (S01 a S09), con mensajes que identifican los cambios realizados. Los cambios de la barra de ocupación y la revisión final se publicarán cuando estén validados.

## Documentación del proyecto

- [Ficha del caso asignado](docs/ficha-caso.md).
- [Decisiones de diseño y evidencias](docs/decisiones.md).
- [Mapa de navegación](docs/mapa-navegacion.svg) y [archivo editable](docs/mapa-navegacion.drawio).
- [Actividades de comprobación](docs/check.md).
- [Registro de recursos y licencias](docs/licencias.md).
- [Evidencias de validación HTML](docs/validacion/).
- [Evidencias de la Fase 4](docs/fase4/).

Proyecto académico ficticio. No se realizan reservas ni pagos reales.

### S09 · Barra de ocupación en Mis turnos

Se ha incorporado una columna de ocupación a la tabla de Mis turnos,
manteniendo su estructura semántica y sus encabezados.

El componente `.ocupacion` se ha implementado en
`scss/components/_ocupacion.scss`, utilizando CSS Grid, un
pseudoelemento `::before` y un degradado `linear-gradient()`.

La Custom Property `--ocupacion` permite transmitir el porcentaje
desde el HTML sin necesidad de JavaScript.

| Pista | Plazas ocupadas | Ocupación |
| --- | --- | --- |
| Central | 3 de 4 | 75 % |
| Norte | 2 de 4 | 50 % |

El texto visible permite interpretar la ocupación sin depender
exclusivamente del color. Si la propiedad `--ocupacion` no está
definida, se utiliza un valor de reserva del 0 %.

#### Contraste

| Tema | Contraste del borde | Mínimo | Resultado |
| --- | --- | --- | --- |
| Claro | 6,74:1 | 3:1 | Cumple |
| Oscuro | 5,87:1 | 3:1 | Cumple |

#### Corrección responsive

Durante las comprobaciones a 360 px se detectó un desbordamiento
horizontal de 68 px.

Se han aplicado dos correcciones:

- `grid-template-columns: minmax(0, 1fr)` en `.pagina`.
- `position: relative` en `.desplazable`.

La primera evita que el contenido ensanche la rejilla principal.
La segunda establece una referencia de posicionamiento para los
elementos absolutos situados dentro del contenedor desplazable.

| Medición | Antes | Después |
| --- | --- | --- |
| Ancho del documento | 360 px | 360 px |
| Ancho del contenido | 428 px | 360 px |
| Desbordamiento | 68 px | 0 px |

El desplazamiento horizontal queda limitado al contenedor de la
tabla, conservando la legibilidad y el tamaño de los controles.

#### Cancelación deshabilitada

Se ha incorporado un ejemplo de cancelación deshabilitada cuando
faltan menos de dos horas para el turno.

El botón utiliza el atributo `disabled` y una descripción asociada
mediante `aria-describedby`. El motivo permanece visible junto al
control.

#### Comprobaciones de regresión

Se han realizado 40 comprobaciones:

- 24 comprobaciones responsive de las ocho páginas principales
  a 360, 768 y 1440 px.
- 14 comprobaciones adicionales de funcionamiento y validación.
- 2 nuevas mediciones de la superficie de main.

| Página | Viewport | Antes | Después |
| --- | --- | --- | --- |
| Turnos | 390 × 844 | 75,0 % | 75,0 % |
| Confirmar reserva | 390 × 844 | 75,0 % | 75,0 % |

Las 40 comprobaciones han sido correctas y npm run check
termina sin errores.

#### Evidencias

Las doce capturas se encuentran en
[docs/fase4/ocupacion/](docs/fase4/ocupacion/).

El análisis técnico y la justificación de las decisiones están
recogidos en [decisiones.md](docs/decisiones.md).