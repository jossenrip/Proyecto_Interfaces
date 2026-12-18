# Decisiones de diseño

## 1. Color

### Elección

He creado una paleta azul basada en el tono OKLCH 262°, asignado al Caso 07, Residencial Los Almendros.

Para el tema claro se utiliza un azul oscuro como color de acento. Para el tema oscuro se utiliza un azul más claro. De esta forma se mantiene un contraste suficiente en ambos temas.

### Motivo

La escala incluye colores desde acento-50 hasta acento-950. Esto permite utilizar la misma familia de color en botones, enlaces, fondos suaves, estados seleccionados y anillos de foco.

### Alternativas descartadas

He descartado utilizar un único azul para todos los elementos porque no tendría contraste suficiente en los dos temas. También he descartado escribir colores directamente en los componentes, ya que dificultaría cambiar el aspecto del proyecto.

## 2. Tipografía

### Elección

He utilizado la pila de fuentes del sistema `system-ui`, con una base de 16 px en móvil y 18 px en escritorio.

La escala utiliza una razón de 1,2 en móvil y 1,25 en escritorio. Los tamaños se publican en `rem` mediante valores fluidos con `clamp()`.

### Motivo

Las fuentes del sistema no requieren descargas, mejoran el rendimiento y se adaptan al sistema operativo del usuario. La escala fluida permite que los textos crezcan según el ancho de la pantalla sin perder accesibilidad.

### Alternativas descartadas

He descartado utilizar una fuente externa porque aumentaría el tiempo de carga y sería necesario documentar su licencia. También he descartado tamaños fijos en píxeles porque dificultan el cambio de tamaño del texto.

## 3. Espaciado y formas

### Elección

He utilizado una escala de espaciado basada en múltiplos de 4 px, desde 4 px hasta 64 px. Los valores se transforman a `rem` durante la compilación.

Los controles utilizan un radio de 8 px y las tarjetas un radio de 12 px.

### Motivo

Una escala limitada mantiene la separación uniforme entre los elementos. Los radios diferencian visualmente los controles de las tarjetas sin utilizar valores sueltos.

### Alternativas descartadas

He descartado escribir márgenes y rellenos manualmente en cada componente porque produciría inconsistencias y dificultaría el mantenimiento.

## 4. Componentes

### Botón

El botón utiliza el color de acento, texto con contraste y un tamaño táctil mínimo de 44 px. Incluye estados normal, hover, foco y desactivado.

### Tarjeta de turno

La tarjeta de turno está construida con un `label` que contiene un campo de tipo `radio`. Incluye los estados disponible, seleccionado, ocupado y foco.

El estado seleccionado cambia el fondo y el borde. El estado ocupado utiliza también un borde discontinuo y el texto “Ocupado”, por lo que no depende solamente del color.

### Contador de invitados

El contador utiliza un `fieldset` con cuatro radios para seleccionar entre 0 y 3 invitados. La opción marcada utiliza un borde más grueso, un fondo tenue y texto en negrita.

### Aviso de pago

El aviso presenta el importe, el teléfono de Bizum y el concepto. Utiliza un borde de acento, un fondo tenue y una fuente monoespaciada para el concepto.

## 5. Herramienta de diseño

### Elección

He elegido la ruta B, diseño directamente en código con Visual Studio Code.

### Comparación

- **Figma:** facilita el diseño visual, los componentes y la colaboración, pero después hay que trasladar las decisiones al código.
- **Penpot:** es una alternativa de código abierto y permite colaboración, pero también requiere trasladar el diseño al proyecto.
- **Diseño en código:** permite comprobar directamente el contraste, el tema, el foco y el comportamiento real de los componentes.

### Decisión

He elegido diseñar en código porque `guia.html` permite probar los componentes en el navegador y comprobar los cambios inmediatamente. La fuente de verdad sigue siendo `_tokens.scss`.

## 6. Tecnología de estilos

### Elección

He utilizado Sass modular con `@use` y `@forward`, junto con Custom Properties de CSS.

### Comparación

- **Sass:** permite utilizar mapas, funciones, mixins, bucles y archivos parciales.
- **CSS nativo:** podría utilizar Custom Properties, pero la generación y comprobación de escalas sería más manual.
- **Framework CSS:** aceleraría algunos estilos, pero dificultaría aplicar el sistema de tokens y las reglas específicas del proyecto.

### Decisión

Sass se utiliza para operaciones realizadas durante la compilación, como mapas, funciones, contrastes y conversión a `rem`.

Las Custom Properties se utilizan para colores, tipografía, espacios y formas porque deben estar disponibles en el navegador y cambiar con el tema.

## 7. Cascada y nomenclatura

Los estilos están organizados mediante `@layer`, por lo que la capa de componentes se aplica después de la capa base.

Las clases siguen la metodología BEM, por ejemplo:

- `.turno`
- `.turno__hora`
- `.turno__estado`
- `.invitados__opcion`
- `.aviso__concepto`

La especificidad máxima se mantiene en `(0,2,0)` y no se utiliza `!important`.

## 8. Datos del proyecto

Todos los datos de Residencial Los Almendros son ficticios y se utilizan únicamente para este proyecto académico de Diseño de Interfaces Web.

## Decisiones por dispositivo

### Menú: barra inferior en móvil y cabecera en escritorio

Uso un único `<nav class="menu">`. El CSS decide dónde se ve: fijo abajo por defecto y, desde `md`, en la cabecera con `position: static`. En móvil el pulgar llega mejor a la parte baja de la pantalla. En escritorio hay ancho de sobra y la cabecera es lo que el usuario espera.

**Orden del foco.** El HTML no cambia: el menú está justo después de la marca, así que con Tab el foco pasa por él en ese orden aunque se vea abajo. No es un problema, porque el orden del foco coincide con el orden del código y con la lectura, y el anillo de foco sigue visible. El relleno inferior de `.pagina` evita que la barra tape el final del pie.

### Resumen de la reserva: encima en móvil y a la derecha en escritorio

En móvil hay una sola columna y el usuario ve primero qué está reservando antes de rellenar el formulario. Desde `lg` sobra ancho, así que el resumen pasa a una columna a la derecha con `position: sticky` y se queda visible mientras se rellena. El orden del HTML no cambia (resumen antes del formulario): solo se recoloca con la rejilla, de modo que el lector de pantalla y el teclado siguen el mismo orden en todos los tamaños.

### Rejilla de turnos sin breakpoints

La lista usa `repeat(auto-fill, minmax(min(100%, 14rem), 1fr))`. El número de columnas depende del ancho disponible y no del dispositivo: salen 4 columnas a 1440 px, 3 a 1024 px y 1 a 390 px sin escribir ninguna media query. `min(100%, 14rem)` evita el desborde si el usuario amplía el texto al 200 %. Además no hay reglas por tamaño que mantener.

### Alternativa descartada: menú arriba también en móvil

Descarté dejar el menú en la cabecera en móvil (visible o desplegable). Medí `<main>` a 390 × 844 con las dos versiones:

| Versión | `<main>` visible |
| --- | --- |
| Barra inferior (valor real, restando la barra de 61 px) | 74,9 % |
| Menú arriba, visible en la cabecera (122 px) | 75,0 % |

El espacio útil es prácticamente el mismo, así que arriba no se gana nada. En cambio:

- **Ergonomía:** los enlaces quedan lejos del pulgar.
- **Accesibilidad:** un menú desplegable oculta la navegación detrás de un botón.
- **Mantenimiento:** necesitaría JavaScript o un truco de CSS para el estado abierto y cerrado, y el proyecto no usa JavaScript.


## 9. Decisiones por dispositivo

### 9.1. Navegación adaptable

He utilizado un único `<nav class="menu">` para todos los dispositivos.

En móvil, la navegación se sitúa en una barra inferior fija mediante `position: fixed`. Desde el breakpoint `md` (768 px), el menú vuelve a la cabecera mediante `position: static`.

#### Ergonomía

En móvil, la barra inferior facilita el acceso a los enlaces con el pulgar y permite navegar sin tener que volver al inicio de la página.

En escritorio, la navegación superior aprovecha el espacio horizontal disponible y mantiene una distribución familiar para el usuario.

#### Accesibilidad y orden del foco

El orden del HTML no cambia según el dispositivo.

Al pulsar Tab, el foco pasa desde la marca al menú y posteriormente al contenido principal, aunque visualmente el menú esté situado en la parte inferior en móvil.

Este desplazamiento visual puede resultar menos intuitivo, pero se mantiene un orden de navegación coherente con la estructura semántica del documento.

No se utilizan valores positivos de `tabindex` para alterar artificialmente el orden del foco.

El indicador de foco debe permanecer visible y el relleno inferior de `.pagina` evita que la barra tape el final del pie.

#### Mantenimiento

Al utilizar un único menú, no es necesario duplicar enlaces ni mantener dos estructuras HTML diferentes.

La adaptación se realiza exclusivamente mediante CSS y el mixin `desde("md")`.

### 9.2. Distribución del formulario y resumen de reserva

En móvil, Confirmar reserva utiliza una única columna, mostrando primero el resumen y después el formulario.

De esta forma, el usuario puede comprobar la pista, el horario y los datos de la reserva antes de continuar.

Desde el breakpoint `lg` (1024 px), la distribución pasa a dos columnas:

- Formulario a la izquierda.
- Resumen de la reserva a la derecha.

El resumen utiliza `position: sticky` para permanecer visible durante el desplazamiento por el formulario, siempre dentro de los límites de su contenedor.

Esta distribución permite consultar los datos de la reserva sin tener que desplazarse continuamente hacia el principio de la página.

El orden del HTML permanece igual en todos los dispositivos. La reorganización visual se realiza mediante CSS Grid.

### 9.3. Rejilla adaptable de turnos

La lista de turnos utiliza CSS Grid con la siguiente declaración:

```scss
grid-template-columns: repeat(auto-fill, minmax(min(100%, 14rem), 1fr));
```

Cada función tiene una finalidad:

- `repeat()`: permite repetir automáticamente las columnas.
- `auto-fill`: genera tantas columnas como permita el espacio disponible.
- `minmax()`: establece el tamaño mínimo y máximo de cada columna.
- `min(100%, 14rem)`: evita que el tamaño mínimo supere el ancho disponible.
- `1fr`: distribuye proporcionalmente el espacio restante.

La cantidad de columnas depende del ancho real del contenedor, del tamaño de letra y de la separación entre tarjetas, no de un número fijo de columnas asociado a cada dispositivo.

El uso de `min()` evita que el mínimo de 14 rem provoque un desbordamiento de la rejilla cuando se reduce el ancho disponible o se amplía el tamaño del texto.

Esta solución reduce la cantidad de código y facilita el mantenimiento, ya que no necesita breakpoints específicos para la rejilla.

### 9.4. Páginas de lectura

Las páginas de lectura mantienen una distribución vertical en móvil para facilitar la lectura en pantallas estrechas.

Desde `lg`, el índice pasa a una columna lateral, aprovechando el espacio disponible en escritorio y facilitando el acceso a los distintos apartados.

La adaptación se realiza mediante CSS Grid, conservando el contenido y la estructura semántica del HTML.


### 9.5. Alternativas de navegación

Para decidir la distribución del menú en dispositivos móviles, he comparado dos alternativas sobre la página Normas, utilizando un viewport de 390 × 844 px.

Ambas alternativas utilizan la misma estructura HTML. Únicamente se modifica el posicionamiento mediante CSS.

#### Alternativa A: barra inferior fija

El menú permanece en la parte inferior de la pantalla, incluso cuando el usuario se desplaza por el contenido.

- [Captura al inicio de la página](alternativas/menu-inferior.png).
- [Captura después de hacer scroll](alternativas/menu-inferior-scroll.png).

#### Alternativa B: menú superior no fijo

El menú se sitúa en la cabecera y desaparece de la superficie visible cuando el usuario se desplaza suficientemente hacia abajo.

Esta alternativa se ha simulado temporalmente mediante las herramientas de desarrollo de Chrome, sin modificar los archivos originales del proyecto.

- [Captura al inicio de la página](alternativas/menu-superior.png).
- [Captura después de hacer scroll](alternativas/menu-superior-scroll.png).

#### Comparación de alternativas

| Criterio | Barra inferior fija | Menú superior no fijo |
| --- | --- | --- |
| Ergonomía | Facilita el acceso con el pulgar | Requiere alcanzar la parte superior |
| Navegación durante el scroll | Permanece visible | Desaparece de la pantalla |
| Accesibilidad | Enlaces disponibles durante el desplazamiento | Puede requerir volver al inicio |
| Orden del foco | Existe un salto visual entre cabecera y barra inferior | Coincide con la distribución visual |
| Espacio disponible | Puede superponerse al contenido | No se superpone durante el desplazamiento |
| Mantenimiento | Un único nav y adaptación mediante CSS | Un único nav y posicionamiento estático |

#### Decisión final

He elegido la barra inferior fija para dispositivos móviles porque permite acceder a la navegación sin interrumpir la lectura ni regresar al principio de la página.

Las capturas comparativas permiten comprobar la diferencia entre ambas alternativas durante el desplazamiento.

Aunque la barra inferior presenta el inconveniente de ocupar parte de la superficie visible y provocar un salto visual en el orden del foco, se mantiene la estructura semántica del HTML y se reserva espacio inferior para evitar que tape el final del pie.

Desde el breakpoint `md`, el menú vuelve a la cabecera, aprovechando el mayor espacio disponible.

Esta solución ofrece un equilibrio entre ergonomía, accesibilidad y mantenimiento, sin duplicar elementos HTML ni necesitar JavaScript para gestionar la navegación.


### 9.6. Mediciones del contenido principal

Las mediciones realizadas después de corregir los márgenes del contenedor son:

| Página | 390 × 844 | 768 × 1024 | 1440 × 900 |
| --- | --- | --- | --- |
| Turnos | 81,3 % | 80,9 % | 76,2 % |
| Confirmar reserva | 81,3 % | 80,9 % | 72,3 % |

Las seis mediciones cumplen el rango del 50 % al 85 %.

A 390 px, la barra inferior tiene una altura de 61 px. Al descontar la superficie superpuesta, se obtiene un 81,3 % en Turnos y un 74,9 % en Confirmar reserva.

Las capturas y el procedimiento de medición están documentados en el [README](../README.md).

### 9.7. Estrategia Mobile-First

El diseño parte de los dispositivos móviles y añade adaptaciones conforme aumenta el espacio disponible.

Se utilizan los breakpoints definidos en la plantilla:

- `md`: 768 px.
- `lg`: 1024 px.
- `xl`: 1440 px.

Los breakpoints se aplican mediante el mixin `desde()`, evitando escribir media queries manualmente y manteniendo centralizados los tamaños de referencia.

La organización mediante Sass, BEM, Custom Properties y capas de cascada permite adaptar el diseño sin duplicar innecesariamente las reglas.


## Conflicto de cascada y especificidad

Durante el desarrollo del diseño responsive he analizado la cascada CSS aplicada a la lista de navegación `.menu__lista`.

### Reglas implicadas

| Selector | Capa u origen | Especificidad | Propiedad |
| --- | --- | --- | --- |
| `ul` | User agent stylesheet | (0,0,1) | `display: block` |
| `.menu__lista` | layout | (0,1,0) | `display: grid` |
| `.menu__lista` desde md | layout | (0,1,0) | `display: flex` |

### Cálculo de la especificidad

- `ul`: una etiqueta HTML, especificidad (0,0,1).
- `.menu__lista`: una clase CSS, especificidad (0,1,0).
- `.menu__lista` desde md: una clase CSS, especificidad (0,1,0).

Las media queries no incrementan la especificidad de los selectores.

### Resolución del conflicto

A 390 px, la declaración de la capa `layout` prevalece sobre el estilo predeterminado del navegador por la prioridad del origen de autor frente al origen del navegador.

Desde el breakpoint `md`, las dos declaraciones de `.menu__lista` tienen la misma especificidad y pertenecen a la misma capa. La declaración posterior establece `display: flex`.

La capa `layout` contiene las reglas responsables de la distribución responsive del menú.

El conflicto se resuelve sin utilizar `!important`, selectores de ID ni aumentar innecesariamente la especificidad.

### Resultados comprobados

| Viewport | Display aplicado |
| --- | --- |
| 390 × 844 | grid |
| 768 × 1024 | flex |

### Evidencias

- [Cascada del menú a 390 px](cascada/conflicto-menu-390.png).
- [Cascada del menú a 768 px](cascada/conflicto-menu-768.png).

Esta solución mantiene la estrategia Mobile-First y facilita el mantenimiento del código SCSS.


### 9.8. Tipografía fluida en el componente de turnos

Para adaptar el tamaño del texto a diferentes dispositivos, he utilizado el sistema de tipografía fluida de la plantilla basado en la función CSS `clamp()`.

#### Implementación técnica

En `scss/abstracts/_funciones.scss` se encuentra la función Sass `fluido()`, que genera automáticamente una expresión `clamp()` a partir de un tamaño mínimo, un tamaño máximo y dos anchos de viewport de referencia.

Los anchos de referencia son 360 px para móvil y 1440 px para escritorio.

En `scss/abstracts/_tokens.scss` se definen los valores de la escala tipográfica modular.

El componente de turnos, situado en `scss/components/_turno.scss`, utiliza esta escala mediante una Custom Property:

```scss
.turno__hora {
    font-size: var(--paso-1);
    font-weight: 700;
}
```

De esta forma, el horario de las tarjetas adapta progresivamente su tamaño sin necesidad de añadir breakpoints específicos.

#### Mediciones realizadas

He comprobado el tamaño real de la propiedad `font-size` mediante `getComputedStyle()` en la consola de Chrome.

| Viewport | Tamaño del horario | Evidencia |
| --- | --- | --- |
| 390 × 844 | 19,2926 px | [Captura móvil](tipografia/tipografia-390.png) |
| 768 × 1024 | 20,4493 px | [Captura tableta](tipografia/tipografia-768.png) |
| 1440 × 900 | 22,5008 px | [Captura escritorio](tipografia/tipografia-1440.png) |

Entre móvil y escritorio, el tamaño del horario aumenta aproximadamente un 16,63 %.

#### Justificación de la decisión

He elegido la tipografía fluida frente a la utilización de tamaños de letra diferentes mediante breakpoints por los siguientes motivos:

- Adaptación progresiva: el tamaño cambia de forma continua según el ancho del viewport.
- Legibilidad: el horario mantiene su importancia visual en diferentes dispositivos.
- Accesibilidad: la combinación de unidades rem y vw permite tener en cuenta tanto el tamaño de letra de referencia como el ancho de la pantalla.
- Mantenimiento: los tamaños se gestionan mediante tokens centralizados, evitando repetir declaraciones.
- Coherencia: los componentes comparten una misma escala tipográfica.
- Diseño responsive: no es necesario añadir media queries específicas para modificar el tamaño del horario.

Las mediciones realizadas confirman que la tipografía fluida se aplica correctamente al componente de turnos.

# Fase 4
### Módulo condicional de invitados

Se ha implementado un aviso de pago dinámico en `reservas.html`
utilizando exclusivamente HTML, CSS y SCSS, sin JavaScript.

La lógica condicional utiliza los selectores `:has()`, `:where()`
y `:checked`, junto con la variable Sass `$invitados-max` y un
bucle `@for` que genera las reglas correspondientes a cada importe.

| Número de invitados | Aviso de pago | Importe |
|---|---|---|
| 0 | Oculto | — |
| 1 | Visible | 1,50 € |
| 2 | Visible | 3,00 € |
| 3 | Visible | 4,50 € |

Los selectores están limitados a `.reserva__formulario`, evitando
que la lógica condicional afecte al componente reutilizado en
`guia.html`.

Las reglas pertenecen a la capa `components` y mantienen una
especificidad de `(0,2,0)` gracias al uso de `:where()`.
El orden de declaración permite mostrar únicamente el importe
correspondiente a la opción seleccionada.

#### Comprobaciones

- Funcionamiento correcto a 390 × 844 px y 1440 × 900 px.
- Actualización del importe al cambiar el número de invitados.
- Ocultación del aviso cuando no hay invitados.
- Navegación mediante teclado y foco visible.
- Ausencia de desbordamientos y solapamientos.
- Reutilización del componente sin efectos secundarios en la guía.
- Compilación y validación correctas.

#### Evidencias

| Evidencia | Captura |
|---|---|
| Sin invitados | [Captura 01](fase4/invitados/01-sin-invitados.png) |
| Un invitado | [Captura 02](fase4/invitados/02-un-invitado.png) |
| Dos invitados | [Captura 03](fase4/invitados/03-dos-invitados.png) |
| Tres invitados | [Captura 04](fase4/invitados/04-tres-invitados.png) |
| Tres invitados en escritorio | [Captura 05](fase4/invitados/05-tres-invitados-escritorio.png) |
| Reutilización en la guía | [Captura 06](fase4/invitados/06-aviso-guia.png) |
| Bucle Sass y CSS generado | [Captura 07](fase4/invitados/07-bucle-for-css.png) |

### Conflicto de cascada y especificidad n.º 2

Durante el desarrollo del módulo condicional de invitados se han
realizado dos experimentos controlados para comprobar la influencia
de las capas CSS, la especificidad y el orden de declaración.

Ambos conflictos se han provocado temporalmente y se han resuelto
sin utilizar `!important` ni aumentar artificialmente la especificidad.

#### Análisis de la especificidad

La especificidad se expresa mediante la notación `(A,B,C)`:

- A: selectores de identificador.
- B: clases, atributos y pseudoclases.
- C: selectores de tipo y pseudoelementos.

| Selector | Especificidad |
|---|---|
| `.aviso` | `(0,1,0)` |
| `.reserva__formulario .aviso__total` | `(0,2,0)` |
| `.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso` | `(0,2,0)` |
| `.reserva__formulario:has(:where([name="invitados"][value="3"]:checked)) .aviso__total--3` | `(0,2,0)` |
| `.reserva__formulario:has([name="invitados"][value="3"]:checked) .aviso__total--3` | `(0,5,0)` |

Sin utilizar `:where()`, el selector condicional tendría una
especificidad de `(0,5,0)`:

- `.reserva__formulario`: `(0,1,0)`.
- `[name="invitados"]`: `(0,1,0)`.
- `[value="3"]`: `(0,1,0)`.
- `:checked`: `(0,1,0)`.
- `.aviso__total--3`: `(0,1,0)`.

La pseudoclase `:has()` adopta la especificidad del argumento
más específico, mientras que `:where()` aporta siempre `(0,0,0)`.

Por tanto, al utilizar `:has(:where(...))`, las únicas clases que
aportan especificidad son `.reserva__formulario` y el elemento
descendiente, obteniendo finalmente `(0,2,0)`.

Esta decisión facilita el mantenimiento y permite controlar
la cascada sin recurrir a selectores innecesariamente específicos.

#### Experimento 1: conflicto entre capas

**Problema**

Se ha trasladado temporalmente a la capa `layout` la regla
condicional que oculta el aviso cuando no hay invitados.

Aunque esta regla tiene una especificidad de `(0,2,0)`, pierde
frente a la declaración `display: grid` del selector `.aviso`,
cuya especificidad es `(0,1,0)`.

Esto ocurre porque la capa `components` tiene mayor prioridad
que `layout` para las declaraciones normales.

**Resultado incorrecto**

Al seleccionar 0 invitados, el aviso de pago permanece visible.

**Solución**

Se ha devuelto la regla condicional a la capa `components`.

Al pertenecer ambas declaraciones a la misma capa, prevalece
la que tiene mayor especificidad y se aplica `display: none`.

**Resultado correcto**

Al seleccionar 0 invitados, el aviso desaparece.

| Estado | Capa de la regla condicional | Resultado |
|---|---|---|
| Antes | `layout` | Aviso visible incorrectamente |
| Después | `components` | Aviso oculto correctamente |

**Evidencias**

- [Conflicto entre capas](fase4/cascada/01-conflicto-capas.png).
- [Conflicto entre capas resuelto](fase4/cascada/02-conflicto-capas-resuelto.png).

#### Experimento 2: conflicto por orden de declaración

**Problema**

Se ha colocado temporalmente la regla general que oculta todos
los importes después del bucle Sass `@for`.

Tanto la regla general como las reglas condicionales generadas
por el bucle pertenecen a la capa `components` y tienen una
especificidad de `(0,2,0)`.

Al coincidir la prioridad de las capas y la especificidad,
prevalece la declaración situada en último lugar.

**Resultado incorrecto**

Al seleccionar 3 invitados, el aviso de pago aparece, pero
el importe de 4,50 € permanece oculto.

**Solución**

Se ha restaurado el orden original, situando primero la regla
general `display: none` y después las reglas condicionales
generadas por el bucle `@for`, que aplican `display: inline`.

**Resultado correcto**

Solo se muestra el importe asociado al número de invitados
seleccionado.

| Estado | Última declaración aplicable | Resultado |
|---|---|---|
| Antes | `display: none` | Importe oculto incorrectamente |
| Después | `display: inline` | Importe visible correctamente |

**Evidencias**

- [Conflicto por orden](fase4/cascada/03-conflicto-orden.png).
- [Conflicto por orden resuelto](fase4/cascada/04-conflicto-orden-resuelto.png).

#### Conclusión

Los experimentos demuestran que, para las declaraciones normales
de autor analizadas, la prioridad de las capas se resuelve antes
que la especificidad y, cuando ambas coinciden, el orden de
declaración determina la regla ganadora.

El uso de `:where()`, las capas CSS y un orden de declaración
coherente permite resolver los conflictos de forma mantenible,
sin utilizar `!important`.

Tras restaurar el código original, se ha comprobado el
funcionamiento del módulo con 0, 1, 2 y 3 invitados, así como
la reutilización del componente en `guia.html`.


### Nuevas mediciones tras incorporar el selector de tema (Fase 4 · S09)

Tras incorporar el selector de tema a la cabecera de todas las páginas, he vuelto a medir la superficie de `<main>` en las páginas Turnos y Confirmar reserva.

He utilizado el mismo procedimiento de medición de la Fase 3, con un viewport de 390 × 844 px, sin realizar scroll y con la opción Sistema seleccionada.

| Página | Viewport | Fase 3 | Fase 4 | Diferencia | Mínimo | Cumple |
| --- | --- | --- | --- | --- | --- | --- |
| Turnos | 390 × 844 | 81,3 % | 75,0 % | −6,3 pp | 50 % | Sí |
| Confirmar reserva | 390 × 844 | 81,3 % | 75,0 % | −6,3 pp | 50 % | Sí |

La incorporación del selector de tema ha aumentado el espacio ocupado por la cabecera. Respecto a las mediciones originales de la Fase 3, la superficie de `<main>` se ha reducido en 6,3 puntos porcentuales en ambas páginas.

**Resultado:** las dos páginas cumplen el mínimo del 50 % exigido en la Fase 4 y disponen de un margen de 25 puntos porcentuales sobre dicho mínimo.

No ha sido necesario compactar el selector de tema ni reducir sus objetivos táctiles. Se mantienen las tres opciones visibles, la navegación mediante teclado y los indicadores de foco.

Los porcentajes se han calculado mediante el script original de la Fase 3, sin descontar posibles superposiciones de elementos fijos.


## Selector de tema en todas las páginas (Fase 4 · S09)

### Implementación

He incorporado un selector de tema común a las ocho páginas principales, a la guía de componentes y a las dos plantillas del proyecto.

El selector está situado dentro de `.cabecera__interior`, después del menú de navegación, y permite elegir entre tres opciones:

- **Sistema:** utiliza la preferencia de color del sistema operativo.
- **Claro:** fuerza el tema claro.
- **Oscuro:** fuerza el tema oscuro.

La opción Sistema está seleccionada inicialmente.

El funcionamiento se realiza exclusivamente mediante HTML y CSS, sin utilizar JavaScript.

### Funcionamiento de la capa tokens

La propiedad `color-scheme` permite establecer el esquema de color utilizado por la interfaz.

Las siguientes reglas permiten forzar un tema concreto:

```scss
:where(:root:has([name="tema"][value="claro"]:checked)) {
  color-scheme: light;
}

:where(:root:has([name="tema"][value="oscuro"]:checked)) {
  color-scheme: dark;
}
```

El uso de `:has()` permite comprobar qué opción está seleccionada y aplicar el tema correspondiente a la raíz del documento.

El selector incluye el atributo `name="tema"` para evitar que otros controles de la página puedan activar accidentalmente un tema.

Al envolver las reglas en `:where()`, su especificidad es (0,0,0).

### Componente reutilizable

Los estilos del selector se encuentran en `scss/components/_tema.scss`, dentro de la capa `components`.

Se utiliza la metodología BEM:

- `.tema`: contenedor del grupo de opciones.
- `.tema__titulo`: nombre accesible del grupo.
- `.tema__opcion`: etiqueta de cada opción.
- `.tema__opcion:has(:checked)`: estado seleccionado.
- `.tema__opcion:has(:focus-visible)`: estado de foco mediante teclado.

Los colores, espacios y dimensiones se obtienen mediante tokens y mixins del proyecto.

### Accesibilidad

El selector mantiene los controles radio nativos y utiliza un `fieldset` con su correspondiente `legend`.

El título del grupo está oculto visualmente, pero sigue disponible para las tecnologías de asistencia.

Se han comprobado los siguientes aspectos:

- Objetivos táctiles de al menos 44 × 44 px.
- Navegación mediante Tab y las flechas del teclado.
- Anillo de foco visible alrededor de la etiqueta.
- Nombre accesible "Tema" y rol de grupo.
- Radio seleccionado visible, evitando depender únicamente del color.
- Legibilidad de los componentes en ambos temas.

### Comportamiento responsive

Se han realizado comprobaciones a 390 × 844 y 1440 × 900 en los once archivos HTML adaptados.

Las nuevas mediciones de `<main>` a 390 × 844 son del 75,0 % tanto en Turnos como en Confirmar reserva.

Ambas páginas superan en 25 puntos porcentuales el mínimo del 50 % establecido en el enunciado.

No ha sido necesario compactar el selector ni reducir los objetivos táctiles.

### Limitación: ausencia de persistencia

La elección manual del tema no se conserva entre páginas mediante almacenamiento local, cookies ni JavaScript.

En una nueva navegación, la opción inicial vuelve a ser Sistema.

Esta limitación está relacionada con la heurística de Nielsen de control y libertad del usuario: el usuario puede cambiar libremente el tema, aunque su elección no se conserva automáticamente entre páginas.

Se mantiene esta limitación para respetar el requisito de implementar la funcionalidad exclusivamente mediante HTML y CSS.

### Comprobaciones realizadas

Se han completado 66 comprobaciones correspondientes a los once archivos HTML y seis criterios de validación, además de diez comprobaciones adicionales de funcionamiento y accesibilidad.

También se ha comprobado que los estados de validación de los formularios y el módulo condicional de invitados siguen funcionando correctamente.

### Evidencias

| Evidencia | Captura |
| --- | --- |
| Tema claro en móvil | [01-tema-claro.png](fase4/temas/01-tema-claro.png) |
| Tema oscuro en móvil | [02-tema-oscuro.png](fase4/temas/02-tema-oscuro.png) |
| Sistema con preferencia clara | [03-sistema-claro.png](fase4/temas/03-sistema-claro.png) |
| Sistema con preferencia oscura | [04-sistema-oscuro.png](fase4/temas/04-sistema-oscuro.png) |
| Preferencia manual sobre el sistema | [05-preferencia-manual.png](fase4/temas/05-preferencia-manual.png) |
| Foco visible mediante teclado | [06-foco-teclado.png](fase4/temas/06-foco-teclado.png) |
| Nombre accesible del grupo | [07-nombre-accesible.png](fase4/temas/07-nombre-accesible.png) |
| Objetivos táctiles | [08-objetivos-tactiles.png](fase4/temas/08-objetivos-tactiles.png) |
| Aviso de Bizum en tema oscuro | [09-reserva-bizum-oscuro.png](fase4/temas/09-reserva-bizum-oscuro.png) |
| Validación de incidencias en oscuro | [10-incidencias-error-oscuro.png](fase4/temas/10-incidencias-error-oscuro.png) |
| Medición de main en Turnos | [11-main-index-390.png](fase4/temas/11-main-index-390.png) |
| Medición de main en Confirmar reserva | [12-main-reservas-390.png](fase4/temas/12-main-reservas-390.png) |


### Hoja alternativa de impresión

Se ha implementado una hoja de estilos alternativa para adaptar
el justificante de reserva al medio impreso, reutilizando el mismo
HTML y sin necesidad de JavaScript.

#### Arquitectura Sass

La hoja de impresión se organiza mediante los siguientes archivos:

- `scss/_capas.scss`: incorpora la capa `impresion` después de
  `components` y antes de `utilities`.
- `scss/abstracts/_tokens.scss`: contiene el mapa `$impresion`
  con los 16 tokens semánticos de color.
- `scss/themes/_index.scss`: expone el módulo de impresión.
- `scss/themes/_impresion.scss`: contiene las reglas de impresión.
- `scss/main.scss`: integra el módulo mediante `@use "themes"`.

El orden de las capas es:

```css
@layer reset, tokens, base, layout, components, impresion, utilities;
```

#### Adaptación al medio impreso

La regla `@page` establece el formato A4 con márgenes de 15 mm.
Las reglas específicas se encuentran dentro de `@media print`
y de la capa `impresion`.

Mediante un bucle `@each` se generan las 16 propiedades
personalizadas CSS correspondientes al mapa `$impresion`.

Se fuerza `color-scheme: light` para garantizar que el tema
seleccionado en pantalla no determine el aspecto de la impresión.

| Elemento | Adaptación para impresión |
| --- | --- |
| Colores | Negro sobre blanco |
| Distribución | Flujo de bloques |
| Menú | Oculto |
| Selector de tema | Oculto |
| Botones | Ocultos |
| Enlaces legales del pie | Ocultos |
| Cabecera y pie | Fondos transparentes |
| Enlaces normales | Dirección añadida mediante `::after` |
| Listas, tablas y avisos | `break-inside: avoid` |

#### Especificidad de los enlaces

El selector utilizado para añadir la dirección de los enlaces es:

```scss
a:where([href]:not([href^="#"], [href^="mailto:"], .cabecera__marca))::after
```

Su especificidad es `(0,0,2)`:

- `a`: (0,0,1).
- `:where(...)`: (0,0,0).
- `::after`: (0,0,1).

El uso de `:where()` permite establecer las excepciones sin
aumentar la especificidad del selector.

No se añade la dirección a los enlaces internos, los enlaces
de correo electrónico ni al enlace de marca de la cabecera.

#### Validación técnica

Se han realizado 41 comprobaciones mediante Chrome DevTools.

| Grupo de comprobaciones | Resultado |
| --- | --- |
| Adaptación a 390 y 1440 px | 18/18 |
| Independencia del tema seleccionado | 3/3 |
| Pruebas de regresión | 8/8 |
| Comprobaciones técnicas finales | 12/12 |
| Total | 41/41 |

Se ha comprobado que la capa `impresion` prevalece sobre
`tokens` aunque el tema Oscuro permanezca seleccionado.

Al desactivar la emulación de impresión se recupera el aspecto
normal de la página y sus elementos interactivos.

La compilación y las comprobaciones automáticas mediante
`npm run check` se completan sin errores.

#### Evidencias

- [Justificante en tema oscuro](fase4/impresion/01-justificante-oscuro.png)
- [Impresión a 1440 px](fase4/impresion/02-impresion-1440.png)
- [Impresión a 390 px](fase4/impresion/03-impresion-390.png)
- [Prioridad de la capa impresion](fase4/impresion/04-conflicto-capas-impresion.png)
- [Tokens de impresión](fase4/impresion/05-tokens-impresion.png)
- [Elementos interactivos ocultos](fase4/impresion/06-elementos-ocultos.png)
- [Direcciones de los enlaces](fase4/impresion/07-enlaces-impresion.png)
- [Prevención de cortes](fase4/impresion/08-break-inside.png)
- [CSS de impresión generado](fase4/impresion/09-css-impresion-generado.png)
- [Recuperación del aspecto de pantalla](fase4/impresion/10-restauracion-pantalla.png)


#### Generación del justificante en PDF

Se ha generado el justificante de reserva mediante la función
de impresión de Chrome (`Ctrl + P`), utilizando la hoja
alternativa de impresión desarrollada en Sass.

El documento se ha obtenido partiendo del tema Oscuro para
comprobar que la capa `impresion` prevalece sobre el tema
seleccionado en pantalla.

| Característica | Resultado |
| --- | --- |
| Formato | PDF |
| Tamaño del papel | A4 (210 × 297 mm) |
| Orientación | Vertical |
| Número de páginas | 1 |
| Márgenes definidos mediante CSS | 15 mm |
| Escala | Predeterminada |
| Colores | Negro sobre blanco |
| Encabezados y pies del navegador | Desactivados |
| Gráficos de fondo | Desactivados |
| Elementos interactivos | Ocultos |
| Datos de la reserva | Completos y legibles |
| Texto seleccionable | Sí |

El documento se ha generado sin modificar manualmente la escala
ni los márgenes de impresión, respetando las reglas definidas
mediante `@page` y `@media print`.

Se ha comprobado que el justificante ocupa una única página,
sin desbordamientos, cortes ni pérdida de información.

**Documento final:**

- [Justificante de reserva en PDF](justificante.pdf)

**Evidencias adicionales:**

- [Vista previa de impresión](fase4/impresion/11-vista-previa-pdf.png)
- [Justificante PDF final](fase4/impresion/12-justificante-pdf-final.png)

## Barra de ocupación en Mis turnos (Fase 4 · S09)

### Implementación y justificación

Se ha añadido una columna de ocupación a la tabla de Mis turnos,
manteniendo los encabezados semánticos y la estructura original.

El componente `.ocupacion` utiliza CSS Grid para distribuir
verticalmente la barra gráfica y el texto de ocupación.

El porcentaje se proporciona desde el HTML mediante la propiedad
personalizada `--ocupacion`.

El pseudoelemento `::before` representa gráficamente el porcentaje
mediante un degradado lineal. Los colores, el tamaño y el radio
de la barra se obtienen del sistema de tokens.

Se ha elegido esta solución porque permite reutilizar el componente
con diferentes porcentajes sin duplicar reglas CSS ni utilizar
JavaScript.

### Accesibilidad

La ocupación no se comunica únicamente mediante el color,
sino también mediante los textos:

- 3 de 4 plazas.
- 2 de 4 plazas.

El contraste del borde respecto a la superficie se ha medido
mediante los colores calculados por el navegador.

| Tema | Contraste obtenido | Mínimo exigido | Cumple |
| --- | --- | --- | --- |
| Claro | 6,74:1 | 3:1 | Sí |
| Oscuro | 5,87:1 | 3:1 | Sí |

### Valor de reserva

La expresión `var(--ocupacion, 0%)` permite mantener un
comportamiento visual controlado cuando no se proporciona
el porcentaje.

Se ha eliminado temporalmente la propiedad mediante DevTools.
La barra ha quedado vacía, manteniendo su borde y su texto.

Al recargar la página se ha recuperado el porcentaje original
del 75 %.

### Resolución del desbordamiento horizontal

Durante las pruebas a 360 px se detectó que el contenido
alcanzaba un ancho de 428 px.

Se comprobó mediante DevTools que la rejilla principal
y el posicionamiento de elementos absolutos dentro de la
tabla contribuían al desbordamiento.

La incorporación de:

    grid-template-columns: minmax(0, 1fr);

en `.pagina` redujo el ancho del contenido de 428 a 381 px.

Posteriormente, se añadió:

    position: relative;

en `.desplazable`, estableciendo una referencia para los
elementos posicionados de forma absoluta dentro del
contenedor.

| Estado | Ancho del contenido | Desbordamiento |
| --- | --- | --- |
| Inicial | 428 px | 68 px |
| Primera corrección | 381 px | 21 px |
| Segunda corrección | 360 px | 0 px |

No se ha utilizado `overflow-x: hidden` para ocultar el
problema.

Se conserva el desplazamiento horizontal interno de la
tabla, evitando reducir excesivamente el texto, las barras
y los objetivos táctiles de los botones.

### Cancelación deshabilitada

Se ha representado el caso de una reserva cuya cancelación
no está disponible porque faltan menos de dos horas.

El botón deshabilitado utiliza el atributo `disabled` y
`aria-describedby` para asociar el motivo de la restricción.

La explicación se mantiene visible para que el usuario
pueda comprender por qué no puede realizar la acción.

### Comprobaciones de regresión

Se han superado 40 comprobaciones de regresión, incluyendo
las ocho páginas principales a 360, 768 y 1440 px.

Las mediciones de main en Turnos y Confirmar reserva
se mantienen en el 75,0 % a 390 × 844 px después de
las correcciones responsive.

La compilación Sass y la validación mediante Stylelint
terminan sin errores.

### Evidencias

| Evidencia | Captura |
| --- | --- |
| Ocupación en escritorio | [Captura 01](fase4/ocupacion/01-ocupacion-escritorio.png) |
| Ocupación en móvil | [Captura 02](fase4/ocupacion/02-ocupacion-movil.png) |
| Desplazamiento interno | [Captura 03](fase4/ocupacion/03-desplazamiento-tabla.png) |
| Ausencia de desbordamiento | [Captura 04](fase4/ocupacion/04-sin-desbordamiento.png) |
| Tema oscuro | [Captura 05](fase4/ocupacion/05-ocupacion-oscuro.png) |
| Contraste claro | [Captura 06](fase4/ocupacion/06-contraste-claro.png) |
| Contraste oscuro | [Captura 07](fase4/ocupacion/07-contraste-oscuro.png) |
| Cancelación deshabilitada | [Captura 08](fase4/ocupacion/08-cancelacion-deshabilitada.png) |
| Descripción accesible | [Captura 09](fase4/ocupacion/09-descripcion-accesible.png) |
| Valor de reserva | [Captura 10](fase4/ocupacion/10-fallback-ocupacion.png) |
| Foco mediante teclado | [Captura 11](fase4/ocupacion/11-foco-teclado.png) |
| CSS generado | [Captura 12](fase4/ocupacion/12-css-ocupacion.png) |