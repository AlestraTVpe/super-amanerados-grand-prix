# Verificación

## Revisión visual de vehículos y gradas

Se revisaron capturas del juego en Edge con bicicleta, moto, mototaxi, combi, taxi y otros vehículos. Se inspeccionaron vistas rectas y giros de bicicleta, moto y mototaxi. También se revisaron las gradas en Lima, Roma y París y la curva de Guiza. Las capturas de detalle se realizaron con la escena detenida para comparar las capas.

La prueba final sirvió el juego bajo una ruta de proyecto de GitHub Pages. Se dibujaron los 25 circuitos y se cargaron los 24 panoramas, los objetos comprobados y las composiciones musicales sin errores de carga ni excepciones JavaScript detectadas. No se probó esta corrección en dispositivos físicos.

Pruebas automatizadas en Edge con el juego servido bajo la ruta /super-amanerados-grand-prix/.

- Se cargaron los 24 panoramas nuevos, los recursos de objetos y las 24 composiciones adicionales.
- Se construyeron y dibujaron las 25 carreras sin excepciones JavaScript detectadas.
- Se comprobaron selección de vehículo, apodo, salto, aceleración, obstáculo de llama y resultados en las pruebas de la versión piloto.
- No se detectaron solicitudes fallidas en la prueba bajo una ruta de proyecto de GitHub Pages.
- Las capturas de muestra proceden del juego ejecutándose en Edge con conducción automática.

La emulación móvil comprobó el selector. Faltan pruebas en iPhone, Android, Safari, mandos y giroscopios físicos. La calidad de la locución y el rendimiento prolongado en móviles requieren revisión adicional.
