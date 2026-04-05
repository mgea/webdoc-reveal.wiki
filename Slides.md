
Las Slides (diapositivas) organizan el contenido de modo similar a una presentación, aunque añade dos dimensiones.

* Slides en horizontal -> Representa el nivel principal. Se utiliza para construir la trama principal  
* Slides en vertical -> Se pueden *anidar* para crear una ramificación en vertical. Permite profundizar en un tema ( 

![Slides](https://static.slid.es/support/reveal.js-vertical-slides.gif)

Cada Slide es una [[section]] en HTML 




## Navegación 


Se puede cambiar el modo de navegación estándar con la opción `navigationMode`, eligiendo entre las siguientes opciones 
* `default` 
* `lineal` sólo slides en horizontal (sin flechas para arriba/abajo)
* `grid`   Navegación con movimiento libre entre filas y columnas con flechas. 



 

```
Reveal.initialize({
  // Changes the behavior of our navigation directions.
  // Options: 
  //     "default" 
  //     "linear"
  //     "grid"

  navigationMode: 'default',

});
```





Ref: https://revealjs.com/vertical-slides/