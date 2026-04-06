

## Video de Youtube 

Los videos de Youtube se pueden insertar de varios modos: 

Ejemplo: Mœbius: El Genio del Arte Secuencial | Explorando el Legado Artístico de Jean Giraud https://www.youtube.com/watch?v=UHRJ9hTdNHA


* Background en Slides con `iframe`


```
<section data-background-iframe= "https://www.youtube.com/embed/oMJ9WRj0XiQ?start=90&end=130&autoplay=1&mute=0" 
         data-background-interactive>
  <h2>Tu Título sobre el Video</h2>
</section>
```

EN la URL del video (embed) se incluyen con parámetros (separados por ?) los siguientes elementos:
* ``&start=10`` opcional, segundo de inicio del video 
* ``&end=20`` opcional, segundo de inicio del video 
* ``&autoplay=1`` 1 = autoplay, 0 = desactivado
* ``&mute=1`` 1 = sin sonido, 0 = con sonido 

 




* Incrustar como iframe 


```

<iframe width="560" height="315" src="https://www.youtube.com/embed/jNas99oEXBU?si=6XdLtkfDS2VeKTbp" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```



## Video CDN

Los vídeos CDN son aquellos que están alojados en algún servidor web y se pueden utilizar, como por ejemplo en Pixabay (https://pixabay.com/es/videos/) 

* video de fondo de Slide 


```html
<section data-background-video="https://cdn.pixabay.com/video/2024/06/07/215697_large.mp4" 
            data-background-video-loop data-background-video-muted>
```
Usar elemento: `data-background-video` 
Atributos: 
* `data-background-video-loop`
* `data-background-video-muted`







