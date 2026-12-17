

# Práctica 4: Global Navigation using TeleTaxi

## Objetivo

El objetivo de esta práctica es implementar la lógica de navegación global para un taxi autónomo. El coche debe ser capaz de desplazarse desde su posición actual hasta un destino marcado por el usuario en el mapa, calculando la ruta más corta y esquivando los edificios (obstáculos) del entorno.

Para ello, se implementa el algoritmo **GPP (Gradient Path Planning)** basado en el **Wavefront Algorithm**.

## Herramientas

Para esta práctica he usado:
- **HAL**: para leer la posición del taxi (`getPose3d`) y enviar comandos de velocidad (`setV`, `setW`).
- **WebGUI**: para descargar el mapa en forma de matriz (`getMap`), obtener el destino seleccionado (`getTargetPose`), dibujar el campo de potencial (`showNumpy`) y trazar la ruta final (`showPath`).
- **Frequency**: para regular el bucle a 50 Hz.
- **Numpy y Math**: para el procesamiento matricial del mapa y los cálculos geométricos.

## Teoría: ¿Cómo funciona el GPP?

El algoritmo se divide en dos grandes fases:

1. **Planificación (Wavefront/Dijkstra):**
   El mapa se trata como una rejilla. Desde el destino, se lanza una "onda" que se expande por todas las calles asignando un peso a cada celda. Cuanto más lejos del destino, mayor es el peso. Además, se añade un **peso extra** a las celdas cercanas a las paredes para que el taxi mantenga una distancia de seguridad y no choque.

2. **Navegación (Descenso por el gradiente):**
   Una vez creado el "mapa de calor" (el gradiente), el taxi solo tiene que buscar en cada momento el píxel vecino que tenga el número más bajo. Eso le lleva directamente al destino. Para que el movimiento sea suave, en lugar de ir píxel a píxel, el código extrae una lista de puntos (la ruta) y el taxi los sigue usando un controlador de ángulo.

## Desarrollo: Mi proceso

### Primer intento: Wavefront básico
Empecé implementando el algoritmo Wavefront puro (BFS) desde el destino. Aunque encontraba el camino, el taxi tendía a ir pegado a las esquinas y a veces chocaba, ya que no tenía en cuenta el tamaño del vehículo.

### Segundo intento: Campo de potencial y pesos
Para solucionar los choques, añadí el cálculo de los pesos alrededor de las paredes (el bloque `paredes` del código). Así, el gradiente se deforma y empuja la ruta hacia el centro de las calles. Además, cambié el BFS por una **cola de prioridad (Dijkstra)**, lo que permite que las diagonales cuesten más que las rectas (Pitágoras) y la ruta sea mucho más natural.

### Tercer intento: Navegación por waypoints
Al principio intentaba mover el taxi directamente hacia la siguiente celda del gradiente, pero el coche hacía movimientos muy bruscos. Lo solucioné extrayendo la ruta completa como una lista de puntos (`camino`) y haciendo que el taxi vaya apuntando a ellos. Cuando está a menos de 3.5 metros del punto actual, salta al siguiente. También añadí frenar el coche (velocidad de giro) cuando el ángulo de error es muy grande.

## Resultado

El taxi es capaz de calcular el gradiente (la sombra gris en el WebGUI) y navegar de forma autónoma por las calles de la ciudad hasta el punto seleccionado. La ruta generada evita las paredes y el coche mantiene una velocidad adecuada, frenando en los giros.

### Vídeo
https://github.com/user-attachments/assets/7a564c8f-a83e-4a0f-8dbf-60e22e054bac


## Reflexión

Lo más interesante de esta práctica ha sido entender cómo transformar un mapa de imagen en un grafo de búsqueda. Ver cómo la "onda" del Wavefront se expande en el WebGUI y cómo el taxi sigue esa sombra es muy satisfactorio. 

La parte más difícil fue ajustar los pesos de las paredes (`PESO_OBSTACULO`) y el radio de búsqueda de la ruta, ya que si el gradiente era muy agresivo, el taxi hacía eses; y si era muy suave, se chocaba. Al final, el uso de una cola de prioridad para el cálculo del camino fue clave para que el movimiento fuese fluido.



