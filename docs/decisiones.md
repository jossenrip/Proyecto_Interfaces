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

Se han considerado dos alternativas para la navegación en móvil:

| Criterio | Barra inferior fija | Menú superior |
| --- | --- | --- |
| Ergonomía | Accesible con el pulgar | Requiere alcanzar la parte superior |
| Acceso a los enlaces | Disponible durante el desplazamiento | Puede requerir volver al inicio |
| Accesibilidad | Enlaces visibles sin abrir un desplegable | Los enlaces también pueden mantenerse visibles |
| Mantenimiento | Un único nav adaptable | Un único nav si se conserva la misma estructura |
| Espacio disponible | Puede superponerse al contenido | Ocupa espacio en la cabecera |

También se ha considerado un menú desplegable, pero añadiría una interacción adicional para acceder a los enlaces y obligaría a gestionar su estado abierto y cerrado.

La solución elegida es la barra inferior fija en móvil y la navegación superior desde `md`, priorizando la ergonomía, el acceso directo a los enlaces y el mantenimiento de una única estructura HTML.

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
