RevealJS es un **framework HTML Open Source** de desarrollo de contenido Multimedia para Internet usando la metáfora de presentaciones (slides) 
https://revealjs.com/


Características: 

* Narrativa Multidimensional: POsee Navegación horizontal y vertical. Se puede usar las Slides horizontales (← → ) para capítulos principales y las Slides verticales (↑ ↓) para profundizar en “subtemas del capítulo”. Esto se puede usar para 

* Interactividad Real: Puedes insertar mapas de Leaflet, gráficos de D3.js o formularios de participación ciudadana directamente en las diapositivas.

* Control Total: Personalización mediante CSS y manipulación de eventos con JavaScript.



## Estructura del HTML 

La jerarquía se organiza en torno a ``<sections>`` 

```HTML
<html>
<head>
  <link rel="stylesheet" href="dist/reveal.css">
  <link rel="stylesheet" href="dist/theme/black.css">
</head>
<body>

<div class="reveal">
  <div class="slides">
    <section>Slide 1</section>
    <section>Slide 2</section>
    <section> 
        <section>Slide 3.1</section>
        <section>Slide 3.2</section>

    </section>


  </div>
</div>

<script src="dist/reveal.js"></script>
<script>
  Reveal.initialize();
</script>

</body>
</html>
```

* [[Slides]]
* [[Control]]



Características: 

* Cada ``<section>`` equivale a una _diapositiva_
* Puedes anidar secciones para slides verticales


## Uso para i-doc 


Nivel 1 (Horizontal): Grandes temas o arcos cronológicos.

Nivel 2 (Vertical): Contenido extra, entrevistas extendidas o documentos de archivo.




