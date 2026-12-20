# Jugadores locales y música

## Inicio

Después de entrar al juego, elige **1 Jugador** o **2 Jugadores**. Cada participante escribe su nombre, elige un piloto original o crea un perfil personal usando una apariencia base original, y selecciona vehículo y color. Los botones Atrás permiten revisar los pasos.

En dos jugadores, las carreras muestran dos vistas locales. El jugador 1 usa las flechas, J para saltar, espacio para objetos y Shift para derrapar. El jugador 2 usa WASD, E para saltar, Q para objetos y R para derrapar. También se admiten dos mandos compatibles, en el orden en que los reconoce el navegador. En móviles, el segundo jugador necesita teclado o un segundo mando para usar esta configuración. La opción en línea existente se conserva por separado.

Cuando termina un jugador, el otro dispone de hasta 30 segundos para terminar. Las posiciones restantes se calculan por distancia recorrida.

## Tema instrumental

El tema de Alestra es un arreglo MIDI instrumental de cumbia, elaborado a partir de una estimación de las notas de la grabación proporcionada. Suena en el menú y en Lima. La melodía es una aproximación que conviene revisar de oído. No contiene voz.

El juego sintetiza el tema localmente con Web Audio. El archivo MIDI está en `assets/music/alestra-cumbia.mid`. La opción predeterminada **Música por país** reproduce arreglos instrumentales propios de cada circuito. El selector permite usar la cumbia de Alestra en todas las carreras. Los MIDI regionales están en `assets/music/midi/`. La locución original de la cuenta regresiva se mantiene como efecto independiente.

La cumbia de Alestra usa 122 BPM y toma como referencia el pasaje de mayor intensidad de la grabación. La música comienza con la cuenta regresiva y continúa durante la carrera. Los arreglos regionales tienen ritmos, timbres y tempos propios.

## Publicación

Sube el contenido del ZIP a la raíz del repositorio, incluidos `index.html`, `assets` y `.nojekyll`. GitHub Pages puede servirlo sin servicios externos.
