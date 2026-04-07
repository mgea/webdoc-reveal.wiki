## TAG <audio>

Para añadir audio se puede usar la etiqueta <audio> 

```html
<section> Slides 0 
        <audio id="audio" src="https://cdn.pixabay.com/download/audio/2025/11/04/audio_f12d1bd523.mp3"></audio>
</section>


<button id="btn" onclick="toggleAudio()">▶ PLAY</button>
```


Se puede controlar desde JS con siguiente código:

```js
// Control del audio 
const audio = document.getElementById("audio");
const btn = document.getElementById("btn");

function toggleAudio() {
   if (audio.paused) {
	audio.play();
	btn.textContent = "⏸";
   }  else {
	audio.pause();
	btn.textContent = "▶";
	}
}
```


También se puede añadir etiqueta `autoplay` para que comience automáticamente. En los navegadores hay una política que antes hay que realizar una acción de usuario (pulsar) antes de reproducir automáticamente la primera vez. 


```html
<section> Slides 0 
        <audio id="audio" 
             src="https://cdn.pixabay.com/download/audio/2025/11/04/audio_f12d1bd523.mp3" 
             autoplay>
        </audio>
</section>

```

## Otras alternativas: plugin

Audio con control por Slides del sonido asociado (plugin)

https://github.com/rajgoel/reveal.js-plugins/tree/master/audio-slideshow


