## A1
--paso-0: clamp(1rem, 0.9583rem + 0.185vw, 1.125rem); ->
Clamp limitará el valor minimo y máximo comprendido entre el pimer (minimo) y el tercer (maximo) valor, el valor del medio será el ese valor, siempre que el resultado esta comprendido entre los límites, si se sobre pasa por encima, cogerá el valor máximo y por abajo el mínimo
```
Aclaración docente: 1rem=16px 
```


color: var(--color-acento); -> La varible "color", dependerá del color que este configurado dentro
de /scss/abstracts/_tokens.scss como "acento"
```
Aclaraciones docente:
Podrías haberme indicado que la función var permite acceder al valor de una variable css, en este caso --color-acento. y que --color-acento es una varibale que sirve entre otras cosas para que si mañana cambia el color corporativo, solo se toca esta variable y esta línea sigue igual
```

## A2
Se podría implememtar como lenguajes php, para podernos conectar con una base de datos y asi poder llevar un mejor registro de las reservas que se hagan en la aplicacion,
también otro ejemplo seria implementar funciones con js, para hacer funciones para que la aplicacion de padel sea mas funcional, como desventaja de implementar estos dos lenguajes, es que dificultaria aun mas la implementación de este proyecto ya que la conexión con la Base de datos podría resultar compleja debido a que habría que gestionar permisos, usuarios, tablas...

## A3
1- --color-acento: el token pasa por la capa de base, donde será utilizado en los links de nuestra app, el token también pasará por components donde dará color a los botones, a los turnos, a nuestros avisos, en la ventana de invitados, en los enlaces que lleven al menú y en los turnos de la pista de padel
```
Aclaraciones docente:
Está bien explicado pero no has nombrado los archivos por los que pasa.
```

2- Porque no esta importando los tokens, si no usándolos y enviándolos dentro del proyecto
```
Aclaraciones docente:
Porque @import está obsoleto y no es aconsejado su uso.
```
3- Falso, necesita compilarlo para interpretar los colores, estilos...

## A4
1- Yo la pondrí en el pie de página, al lado de avisos para que el cliente lo tenga accesible, pero de esta forma no moleste en nuestra barra de navegación, de esta manera al situarlo en el pie de página, deberíamos acceder desde todas las páginas

2- Se puede retroceder utilizando la barra de navegación de las pantallas haciendo click en menú (o a la página que el usuario quiera ir)

3- Dibujo en el examen

4- Como he comentado antes, creo que si debería ir en el menú principal (entendiendolo como index.html), pero no solo ahí si no en todas las páginas que lleven el pie de página predefinido, ya que yo ubicaria el acceso a incidencias ahí para que sea comodo, agradable para el usuario pero no moleste a la estetica de la barra de navegación

## B1

