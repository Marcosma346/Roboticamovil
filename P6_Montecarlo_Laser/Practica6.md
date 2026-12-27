
# Práctica 6: MonteCarlo Laser-Based Robot Localization

## Objetivo

El objetivo de esta práctica es implementar un algoritmo de localización probabilística basado en el filtro de partículas (**Monte Carlo Localization**, en su versión adaptativa **AMCL**) utilizando el sensor láser y la odometría con ruido del robot aspiradora.

El robot debe ser capaz de descubrir dónde está dentro del mapa de la casa partiendo de la incertidumbre total (sin usar `HAL.getPose3d()`), converger hacia su posición real y recuperarse si se le mueve a otra habitación (secuestro).

## Herramientas

Para esta práctica he usado:
- **HAL**: para leer la odometría con ruido (`getOdom`), el sensor láser (`getLaserData`) y enviar comandos de velocidad (`setV`, `setW`).
- **WebGUI**: para cargar el mapa (`getMap`), convertir entre coordenadas del mundo y píxeles (`poseToMap`, `mapToPose`), mostrar las partículas (`showParticles`) y la posición estimada (`showPosition`).
- **Frequency**: para regular el bucle a 30 Hz.
- **Math y Random**: librerías estándar de Python para los cálculos trigonométricos, el modelo probabilístico gaussiano, el ray-casting y el remuestreo. No he necesitado `numpy`.
- **Láser**: sensor principal de 180° (índices de `0` a `179`, siendo `0` derecha, `90` frente y `179` izquierda).

## Teoría: ¿Cómo funciona el Filtro de Partículas (AMCL)?

La idea del algoritmo es representar la posible posición del robot mediante una nube de **partículas** (hipótesis), donde cada partícula guarda `[x, y, yaw, peso]`. El filtro repite cuatro pasos:

1. **Inicialización uniforme:** Se reparten partículas aleatoriamente por todas las celdas libres del mapa con el mismo peso inicial.
2. **Modelo de movimiento:** Cada vez que el robot avanza o gira según la odometría (`HAL.getOdom()`), todas las partículas aplican ese mismo desplazamiento relativo más un pequeño ruido gaussiano para representar la incertidumbre de las ruedas.
3. **Modelo de observación (láser):** Se comparan las lecturas reales del láser con lo que *vería* cada partícula en el mapa mediante *ray-casting*. Las partículas que encajan mejor con la realidad reciben un peso mayor.
4. **Remuestreo:** Se genera una nueva población copiando con reemplazo las partículas con mayor peso y añadiendo un pequeño ruido para mantener diversidad. Así las hipótesis malas desaparecen y la nube se concentra sobre el robot real.

Además, al ser **adaptativo (AMCL)**, el número de partículas varía dinámicamente entre `MIN_PARTICULAS` (80) cuando ya está bien localizado y `MAX_PARTICULAS` (400) cuando está disperso o perdido.

## Desarrollo: Mi proceso

### Primer intento: carga del mapa y partículas iniciales
Empecé cargando el mapa `mapgrannyannie.png` con `WebGUI.getMap()` y guardando las coordenadas de todas las celdas blancas (libres) para repartir las partículas iniciales. Aquí encontré el primer problema importante: el orden de los ejes devuelto por `WebGUI.poseToMap()` corresponde directamente a los índices de la matriz `[i0][i1]`, así que al principio los obstáculos aparecían traspuestos y las partículas caían dentro de las paredes.

### Segundo intento: ray-casting y modelo de observación
Para puntuar cada partícula implementé un *ray-casting* de 25 rayos avanzando en pasos de `0.05 m` hasta `6.0 m`. El primer problema fue que al multiplicar las 25 probabilidades pequeñas entre sí, el peso se redondeaba a `0.0` (*underflow*). Lo solucioné usando:
- **Suma de logaritmos y media geométrica** (`math.exp(log_sum / RAY_NUMBER)`) para evitar el *underflow* y que un solo rayo raro (como una pata de mesa) no matara una partícula buena.
- **Modelo híbrido `Z_HIT + Z_RAND`**: combina una gaussiana (`SIGMA_LASER = 0.30`) para los impactos correctos con un pequeño suelo uniforme (`Z_RAND = 0.10`) para lecturas ruidosas o imprevistas.

### Tercer intento: remuestreo y población adaptativa
Implementé el remuestreo por ruleta usando `random.choices` ponderado por el peso de cada partícula, añadiendo ruido gaussiano (`RESAMPLE_XY_NOISE = 0.03`, `RESAMPLE_YAW_NOISE = 0.05`) y comprobando con `es_libre_mundo` que ninguna partícula cayera dentro de una pared. También añadí el escalado dinámico del número de partículas en función de la dispersión de la nube y la estimación de pose usando solo el clúster cercano a la mejor partícula (en lugar de hacer la media de todo el mapa).

### Cuarto intento: limpieza visual y recuperación ante secuestro
Durante las pruebas vi que si inyectaba demasiadas partículas aleatorias en cada ciclo aparecían puntos sueltos por toda la casa. Probé a quitarlas del todo, pero entonces en ocasiones el filtro se quedaba atascado en 2 o 3 zonas simétricas falsas. La solución final fue dejar el remuestreo limpio sin partículas aleatorias sueltas y añadir una comprobación de **secuestro** (`KIDNAP_ERROR_THRESHOLD = 0.85`): si en un ciclo el error medio de la *mejor* partícula supera ese umbral, la nube se reinicia por completo con `MAX_PARTICLES` para volver a localizar al robot.

## Resultado

El robot navega de forma autónoma esquivando obstáculos con el láser y, en pocos segundos, la nube de partículas converge por completo alrededor de la posición real de la aspiradora. Cuando la nube se concentra, el número de partículas baja automáticamente hasta el mínimo para ir más fluido, y si se mueve el robot manualmente a otra habitación, el filtro detecta el error y se reinicializa para volver a encontrarlo.

### Vídeo

https://github.com/user-attachments/assets/93ff1614-3e66-44e4-8781-6fd521e5c4ab


## Reflexión

Lo más difícil de esta práctica ha sido depurar la correspondencia entre el mapa y el mundo real, y ajustar el modelo de observación para que no convergiera en habitaciones falsas. Cuando por fin se alinearon los índices de `poseToMap` y cambié el cálculo de pesos a logaritmos con `Z_HIT + Z_RAND`, el cambio fue inmediato.

También me ha ayudado mucho ver el compromiso entre tener partículas aleatorias (que ayudan a salir de simetrías pero ensucian el mapa) y tener un buen umbral de reinicio ante secuestro para mantener la nube limpia y siempre clavada sobre el robot.
