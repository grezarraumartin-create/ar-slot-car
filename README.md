# Slot Car AR

Slot Car AR · Realidades Extendidas y Experiencias Inmersivas · UGM · 2026

## 1 · Qué es

- Experiencia de realidad aumentada de carreras slot car para fanáticos de estos juegos que no tienen espacio suficiente para armar sus pistas en casa y sientan una experiencia de aceleración y velocidad.

## 2 · Cómo se usa

- Enlace a la escena: https://grezarraumartin-create.github.io/ar-slot-car/
- Dispositivo pensado: Dispositivos Android/PC
- Al entrar: Debes seleccionar una pista para poner tu auto, y luego presionar el botón del acelerador para iniciar la carrera, una vez hecho eso, tu auto y el del rival empezaran a moverse por la pista

## 3 · Cómo está hecha

- Herramienta: A-Frame, publicado en GitHub Pages.
- Archivos que usé:

  - **activos/auto.glb**: modelo 3D. Origen: lo hice yo
  - **activos/pista.glb**: modelo 3D. Origen: lo hice yo

## 4 · Decisiones

- Qué decidí y por qué
  - Decidi poner dos spotlights en el punto de partida para llamar la atencion del jugador y que ellos decidan cual pista poner su auto
  - El fondo gris fue elegido para que sea mas relajante en los ojos de jugadores que no esten usando RA
  - El estilo de los botones fue elegido para dar esa sensacion de carreras con autos de juguete, gracias al uso de colores grises y lineas gruesas. Se uso amarillo y azul para reflejar la sensacion de velocidad que busca otorgar el juego
  - Los materiales de los objetos usados son simples ya que este prototipo no se enfoca en el aspecto visual, sino que en la jugabilidad
  - El audio del motor de los autos es un sintetizador usando GameAudio en donde la frecuencia y el pitch cambian segun la velocidad del auto y se apaga cuando sale de la pista
  - El jugador interactua con un boton para controlar la velocidad del vehiculo, esto se hiso para replicar la experiencia de los controles de los Slot Cars, que normalmente tenian solo un boton
  - El jugador tambien interactua con un boton de turbo para aumentar la velocidad y darle una decision de riesgo/recompensa. Vaz mas rapido por un intervalo corto de tiempo, pero es mas probable que salgas de la pista
- Guion Espacial
  - El jugador entra a la escena y ve la pista, los botones y las luces en los carriles.
  - Las luces llaman la atencion de jugador para que experimente y vea que pasa al interactuar con ellas.
  - Cuando interactuas con las luces, los autos aparecen, el del jugador apareciendo en el carril seleccionado.
  - El jugador interactua con los botones para comenzar la carrera.
  - Presionar el boton del turbo aumenta mucho mas la velocidad
  - Si el jugador va muy rapido por las curvas, el auto se descarrila, indicandole que tiene que tener cuidado con su velocidad en las curvas
  - Comforme avanza la carrera, el jugador aprende cuando decacelerar y cuando usar el turbo
  - Una vez completada 15 vueltas, la carrera termina y el juego te invita a jugar de nuevo

## 5 · Testing

Video del recorrido: https://youtu.be/K3HPeC6-P_Y

### Abrir el enlace en ventana privada
- Resultado: Funciona correctamente

### Dispositivo elegido
- Resultado: En vertical, la pista se ve bien. En horizontal, la pista desaparece
- Ajuste que hice: En vertical, inclinar la camara para que la pista no este cubierta por los botones. En horizontal se esta revisando

### Interacciones, una por una
- Resultado:
  - El usuario interactua con las luces, eligiendo el carril
  - El usuario presiona el boton "acelerar" y la carrera comienza
  - El usuario presiona el boton "turbo" y gana mas velocidad
  - El usuario llega a la curva muy rapido y se sale de la pista
  - Con cada vuelta, el usuario aprende el momento exacto para frenar o usar el turbo
  - Cuando llegan a la vuelta 15, la carrera se termina y el jugador puede reiniciar

### Sonido con audífonos
- Resultado: Funciona correctamente

### Fluidez del recorrido
- Resultado: El usuario empieza la carrera y conforme avanza en ella, se va adaptando a la pista, cuando acelerar, cuando frenar y cuando usar el turbo

### Entrar como si fuera la primera vez
- Resultado: El usuario revisa el lugar antes de interactuar con las luces, los autos aparecen y luego el usuario presiona el boton "acelerar", empezando la carrera. Algunos usuarion presionan el boton, y otros usan la barra espaciadora.

## 6 · Uso de IA

- Qué le pedí a la IA (herramienta y para qué).
  - Utilize Claude para crear el codigo, pidiendole que tradusca las mecanicas y cada interaccion en codigo. Tambien le pedi que replicara el estilo de los botones basado en el estilo que hice yo en Illustrator
- Qué hice yo y qué cambié de lo que me entregó.
  - Yo cree los modelos usados en el prototipo y ajuste los datos como la velocidad, la aceleracion, la friccion y el agarre del auto para que se sintieran como slot cars cuando presionas el boton y lo sueltas, y que pasa cuando vaz muy rapido entrando a una curva. Tambien ajuste el tiempo de carga y cuanto tiempo el turbo esta activo cuando mantienes presionado el boton

## 7 · Pendientes

- Lo que falta, en orden de importancia.
  - Probar el modo AR
  - Pulir los modelos de los autos y de la pista para que entren en el presupuesto de triangulos propuesto
  - Crear mapas UV para los autos y la pista

## 8 · Hoja de ruta

### Hoy
- Lo que mi escena ya hace: Puedes elegir el carril, acelerar, frenar y usar el turbo. La mecanica de descarrilamiento esta implementada y se puede completar una carrera contra un oponente controlado por la CPU

### Siguiente versión
- La primera mejora que haría, con lo que ya sé: 
  - Probar la funcion de RA con un dispositivo compatible con la funcion.
  - Incorporar el estilo visual completo de la pista.
  - Añadir 2 oponentes controlados por la CPU.
  - Añadir un sistema de creacion de pistas y modo multijugador

### Si el proyecto crece
- Tendencia que sumaría: Computo Espacial. El tamaño de la pista se adapta a la superficie del entorno, adaptandose al lugar y practicamiento convirtiendose en una parte del entorno
- Para qué la usaría en mi experiencia: Aumentar la inmersion de la experiencia, emulando la sensacion de tener y usar una pista de Slot Car sin el tedio de armar, desarmar o mantener la pista o los autos

### Cómo se podría financiar o mostrar
- Quién podría mostrarlo o financiarlo: Influencers y campañas de kickstarter
- Dónde se viviría la experiencia: En tu celular, donde quieras crear una pista para jugar con amigos
