# Práctica 5: Laser Mapping

## Objetivo

El objetivo de esta práctica es programar un robot autónomo capaz de explorar un almacén completo y construir un mapa de ocupación (occupancy grid map) 2D a partir de las lecturas de su sensor láser y su odometría. Además, se analiza cómo afecta el ruido de la odometría en la calidad y alineación del mapa final.

## Herramientas

Para esta práctica he usado:
- **HAL**: para leer la odometría (`getOdom`), el sensor láser (`getLaserData`) y enviar comandos de velocidad (`setV`, `setW`).
- **WebGUI**: para convertir las coordenadas del mundo a píxeles del mapa (`poseToMap`) y mostrar el mapa generado en pantalla (`setUserMap`).
- **Numpy y Math**: para gestionar la matriz de probabilidades del mapa (`970 x 1500` píxeles), los cálculos trigonométricos y las estadísticas de cada sector del láser.
- **Time**: para controlar los tiempos de giro/retroceso en la máquina de estados y regular el bucle.
- **Láser**: sensor principal de 360° que devuelve la distancia a los obstáculos en cada ángulo.

## Teoría: ¿Cómo funciona el Occupancy Grid Mapping?

En lugar de pintar directamente píxeles blancos y negros, el mapa se representa como una **matriz de probabilidades** (`prob_mapa`) inicializada a `0.5` (desconocido, que equivale a `127` en escala de grises). Cada vez que llega una lectura del láser, se actualiza siguiendo tres ideas clave:

1. **Trazado axial del rayo (Bresenham):** Desde la posición del robot hasta el punto donde impacta el láser, se recorren todas las celdas atravesadas. Las celdas intermedias reciben evidencia de espacio libre (`P_LIBRE = 0.40`) y el punto final (si hubo impacto dentro del rango) recibe evidencia fuerte de obstáculo (`P_OCUPADO = 0.85`) con un espesor de `3x3` píxeles para que las paredes queden sólidas y sin huecos.
2. **Actualización Bayesiana:** Para cada celda se combina la probabilidad previa con la nueva lectura del sensor usando la regla de Bayes:
   $$P(m \mid z) = \frac{P(z \mid m) \cdot P(m)}{P(z \mid m) \cdot P(m) + (1 - P(z \mid m)) \cdot (1 - P(m))}$$
3. **Saturación (*clamping*):** Se limitan los valores entre `P_MIN = 0.05` y `P_MAX = 0.95`. Esto evita que una celda acumule demasiada inercia probabilística y permite corregir el mapa si en algún momento una lectura anterior fue errónea o imprecisa.

Al visualizar el mapa en WebGUI, se convierte la probabilidad a escala de grises `[0..255]` con `((1.0 - prob_mapa) * 255.0)`: `0` (negro) para ocupado, `255` (blanco) para libre y `127` (gris) para desconocido.

## Diseño: máquina de estados

Para explorar el almacén de forma segura y ordenada, el robot alterna entre tres estados:

### AVANZAR
El robot avanza recto por el pasillo mientras corrige ligeramente su trayectoria si una pared lateral se acerca demasiado (`< 0.75 m`). En paralelo, comprueba si hay pasillos laterales despejados (`> 3.0 m`) que lleven a zonas no visitadas o todavía grises en el mapa para desviarse y explorarlos. Si detecta un obstáculo frontal a menos de `0.80 m`, decide el mejor sentido de giro y pasa a RETROCEDER.

### RETROCEDER
El robot da marcha atrás suavemente (máximo `0.9 s` o hasta detectar un obstáculo trasero a `< 0.55 m`) girando ligeramente en sentido contrario para despegarse de la pared o estantería antes de rotar.

### GIRAR
El robot gira en el sitio hacia el lado elegido hasta que ha transcurrido el tiempo mínimo de giro y tiene el frente despejado (`> 1.15 m`). Si se agota el tiempo máximo (`3.5 s`) sin encontrar salida, vuelve a RETROCEDER para reposicionarse.

```
┌─────────────┐
│   AVANZAR   │ ◄──────────────────────┐
└──────┬──────┘                        │
       │ obstáculo                     │
       ▼                               │
┌─────────────┐                        │
│ RETROCEDER  │ ◄──────┐               │
└──────┬──────┘        │ sin salida    │
       │ separado      │ (timeout)     │
       ▼               │               │
┌─────────────┐        │               │
│    GIRAR    │ ───────┘               │
└──────┬──────┘                        │
       │ frente despejado              │
       └───────────────────────────────┘
```

```mermaid
flowchart TD
    A[AVANZAR] -->|obstaculo| B[RETROCEDER]
    B -->|separado| C[GIRAR]
    C -->|frente despejado| A
    C -->|timeout| B
```
```mermaid
flowchart LR
    A[Láser 360° + Odometría] --> B[poseToMap]
    B --> C[Bresenham\nTrazado axial]
    C -->|Celdas libres| D[P_LIBRE = 0.40]
    C -->|Impacto 3x3| E[P_OCUPADO = 0.85]
    D --> F[Regla de Bayes\n+ Clamping 0.05..0.95]
    E --> F
    F --> G[WebGUI.setUserMap]

    style A fill:#2b6cb0,color:#fff
    style F fill:#2f855a,color:#fff
    style G fill:#805ad5,color:#fff
```
```mermaid
stateDiagram-v2
    [*] --> AVANZAR

    AVANZAR --> RETROCEDER : obstáculo < 0.80 m
    RETROCEDER --> GIRAR : separado (0.9 s o trasero < 0.55 m)
    GIRAR --> AVANZAR : frente despejado (> 1.15 m)
    GIRAR --> RETROCEDER : timeout (3.5 s)

    note right of AVANZAR
        Corrige si pared < 0.75 m
        Entra a pasillos > 3.0 m
    end note
```
## Desarrollo: Mi proceso

### Primer intento: mapeo básico y navegación simple
Empecé proyectando los rayos del láser a coordenadas de imagen con `WebGUI.poseToMap` y pintando los píxeles de forma directa. El robot solo avanzaba y giraba cuando encontraba una pared delante, pero dejaba muchas zonas del almacén sin recorrer y los muros se veían demasiado finos o con huecos.

### Segundo intento: algoritmo de Bresenham y espesor de pared
Para obtener un mapa limpio y continuo, implementé el trazado de línea de Bresenham desde la posición del robot hasta el impacto del láser. Además, añadí un bloque de `3x3` píxeles en el punto de impacto para darle grosor físico a las paredes y estanterías, y protegí las celdas con probabilidad alta (`> 0.85`) para que los rayos rasantes no las "borraran".

### Tercer intento: modelo probabilístico de Bayes con *clamping*
Para cumplir con la teoría de occupancy grid mapping, sustituí la escritura directa por una matriz de probabilidades (`prob_mapa`) actualizada con la regla de Bayes y limitada con `P_MIN = 0.05` y `P_MAX = 0.95`. De esta forma, el mapa gana confianza progresivamente con múltiples pasadas del láser sin saturarse.

### Cuarto intento: exploración inteligente hacia zonas desconocidas
Me di cuenta de que con una navegación reactiva simple el robot acababa volviendo a las mismas zonas. Para cubrir todo el almacén añadí:
- **Historial de posiciones (`ruta_visitada`)**: para saber cuántas veces ha pasado cerca de cada punto.
- **Detección de celdas desconocidas (`contar_sin_explorar`)**: comprueba en el mapa si en una dirección todavía quedan celdas grises (`0.45..0.55`) antes de encontrarse un muro.
- **Entrada a pasillos laterales**: cuando detecta un hueco abierto a izquierda o derecha que aún no ha visitado o tiene zona gris, se desvía para mapearlo.
- **Gestión de atascos**: si no consigue alejarse más de `1.2 m` de su posición anterior, mantiene el sentido de giro para salir del rincón en lugar de oscilar de lado a lado.

## Resultado

El robot recorre todo el almacén de forma autónoma, entrando en los pasillos secundarios y esquivando las estanterías sin quedarse atascado. El mapa generado en condiciones de bajo ruido (*Low Noise*) es nítido, con las paredes bien definidas y todo el espacio interior despejado en blanco.

### Efecto del ruido en la odometría
Al ejecutar exactamente el mismo código en los escenarios con ruido medio y alto (*Medium Noise* y *High Noise*), se aprecia cómo la deriva acumulada en `HAL.getOdom()` provoca que los muros aparezcan desalineados o duplicados conforme el robot avanza por el almacén.

### Vídeos / Imágenes

#### Low Noise

#### Medium Noise

#### High Noise

## Reflexión

Lo más difícil de esta práctica ha sido conseguir el equilibrio entre que el robot explore zonas nuevas y que no se quede chocando contra las estanterías. Probé varias estrategias (como apuntar directamente a celdas lejanas), pero al final la más estable fue combinar una máquina de estados reactiva limpia con el historial de visitas y la comprobación de celdas desconocidas a corta-media distancia.

También me resultó muy útil ver de forma práctica cómo un buen mapeo depende totalmente de la localización: con odometría precisa el mapa de Bayes queda perfecto, pero en cuanto aparece ruido, el error se acumula y se ve claramente reflejado en los muros del gridmap.
