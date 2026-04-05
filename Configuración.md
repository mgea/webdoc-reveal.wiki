La configuración se hace desde javaScript, y esta sería una opción clásica:

```js
Reveal.initialize({
  controls: true,
  progress: true,
  center: true,
  hash: true
});
```


* `controls`: muestra flechas de navegación
* `progress`: barra de progreso
* `center`: centra el contenido
* `hash`: cambia la URL según la slide (ideal para poder tener link correcto a esa Slide en la URL) 


Otras opciones que se pueden configurar: 

### Navegación


```js
Reveal.initialize({
  navigationMode: 'default'
});

```

Opciones:

* default: navegación normal
* linear: solo avanza (tipo presentación clásica)
* grid: permite moverte libremente

### Apariencia y diseño

```js
Reveal.initialize({
  width: 1280,
  height: 720,
  margin: 0.1,
  minScale: 0.2,
  maxScale: 2.0
});
```

Define tamaño base de la presentación
Escala automática según pantalla


Todas las opciones están en: https://revealjs.com/config/




