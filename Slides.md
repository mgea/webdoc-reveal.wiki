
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


## Background 

Se pueden añadir video o imágenes de fondo en Slide al iniciar `section`

Estos elementos multimedia se ajustan al tamaño de ventana y se posicionan en una capa por debajo del contenido 

### imágenes: data-background

Usa etiqueta `data-background`

```html
<section data-background= 
     "https://images.squarespace-cdn.com/content/v1/54fc8146e4b02a22841f4df7/1651521936220-LP91Z1ZDPIOL17EY9MKA/Art_of_Moebius_.jpeg"

<section> 
```

### videos: data-background-video

```html
<section data-background-video="https://cdn.pixabay.com/video/2024/06/07/215697_large.mp4" 
            data-background-video-loop 
            data-background-video-muted>
<section> 
```
Usa etiqueta opcionales `data-background-video-loop` y `data-background-video-muted`


### iframe Backgrounds

Se inserta un contenido como iframe que se ajusta al fondo. Un ejemplo podría ser un video de Youtube. 


```html
<section data-background-iframe="https://www.youtube.com/embed/zk3uwH-b0oQ?start=5&end=100&autoplay=1&mute=0" 
         data-background-interactive>
  <p class="glass">EL diseño del personaje: Arzach </p>
</section>
```

EN la URL se incluyen los parámetros de las opciones más habituales separados por `&`
* `start=6` inicio en el segundo 6
* `end=60` fin en el segundo 60
* `autoplay=1` 1=si 0=no
* `mute=0` 1=muted, 0=no








Ref: https://revealjs.com/backgrounds/

