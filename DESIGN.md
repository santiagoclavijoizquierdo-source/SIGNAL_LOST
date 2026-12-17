# SIGNAL_LOST — Documento de Diseño Principal

## Visión General

**SIGNAL_LOST** transforma Minecraft en una experiencia de terror analógico.  
El jugador no enfrenta un enemigo tradicional. Enfrenta una **señal** que se ha filtrado en el mundo del juego.

La señal no quiere matarte de inmediato. Quiere que **la veas**. Quiere que la escuches. Quiere que te quedes sintonizado.

---

## Ambientación

- Estética VHS: líneas de tracking, ruido estático, distorsión de color, glitches de frame.
- Sonido: hums de baja frecuencia, estática blanca, voces distorsionadas, silencio inquietante.
- Estructuras que parecen restos de un estudio de televisión o torres de transmisión que no deberían existir en el Overworld.
- Mensajes en chat que parecen provenir de un canal de emergencia o de una transmisión pirata.

---

## Sistemas Principales

### 1. Sistema de Corrupción (Corruption)

El jugador tiene un medidor invisible de **Corrupción de Señal** (0-100).

- Aumenta al encontrar cintas, acercarse a torres de transmisión, escuchar broadcasts completos o mirar demasiado tiempo a ciertas entidades.
- Efectos progresivos:
  - 0-20: Interferencias leves ocasionales.
  - 21-40: Overlay VHS intermitente, sonidos extraños.
  - 41-60: Entidades empiezan a aparecer más cerca. Chat comienza a mostrar mensajes rotos.
  - 61-80: El mundo cambia visualmente (bloques con texturas corruptas, cielo distorsionado).
  - 81-100: Eventos graves. Posible "final" o estado permanente de corrupción.

### 2. Overlay VHS

Un sistema de post-procesado que aplica:
- Líneas de tracking horizontales
- Ruido estático
- Aberración cromática
- Glitches de frame
- Texto de emergencia superpuesto ("SIGNAL LOST", "NO SIGNAL", códigos de error)

La intensidad del overlay escala con el nivel de Corrupción y la proximidad a anomalías.

### 3. Sistema de Broadcasts

De forma aleatoria (o al entrar en ciertas biomas/zonas), el jugador recibe transmisiones:

- Mensajes en el chat con formato de emergencia
- Sonidos ambientales de radio/TV
- Eventos visuales (pantalla parpadea, texto aparece)

Ejemplos de mensajes:

```
[EMERGENCY BROADCAST SYSTEM]
THIS IS NOT A TEST.
DO NOT LOOK DIRECTLY AT THE SIGNAL.
```

```
[CHANNEL 0]
We are still here.
We never left.
```

### 4. Cintas (Tapes)

Ítems coleccionables que se encuentran en estructuras o como drops raros.

Al usar una cinta:
- Se reproduce un sonido/mensaje de lore
- Aumenta ligeramente la Corrupción
- Puede desbloquear nuevas estructuras o eventos

---

## Entidades Principales

| Entidad          | Comportamiento                              | Terror principal                  |
|------------------|---------------------------------------------|-----------------------------------|
| **The Watcher**  | Observa desde lejos. No ataca directamente. | Presencia constante e inquietante |
| **Static Crawler** | Se mueve de forma errática entre la estática | Amenaza física + visual           |
| **The Anchorman**| Aparece en pantallas y estructuras          | Lore + jumpscare controlado       |

---

## Estructuras

- **Torres de Transmisión Abandonadas**: Generadas en el Overworld. Contienen cintas y aumentan la Corrupción al acercarse.
- **Estudios Fantasma**: Habitaciones interiores que parecen sets de televisión de los 80s/90s.
- **Señalizadores**: Pequeños altares o dispositivos que emiten la señal.

---

## Progresión y Finales

El mod no tiene un "jefe final" clásico. Tiene **estados de corrupción** y posibles desenlaces:

1. **Resistencia**: El jugador evita maximizar la Corrupción y encuentra una forma de "apagar" la señal.
2. **Sintonización**: El jugador abraza la señal. El mundo se transforma permanentemente.
3. **Pérdida de Señal**: El jugador es consumido. El juego entra en un estado de glitch permanente o se cierra de forma inquietante.

---

## Notas de Implementación (Sugerencias)

- **Loader recomendado**: Fabric (más ligero para efectos visuales personalizados).
- **Render**: Usar shaders o post-processing custom para el overlay VHS.
- **Sonido**: Sistema de sonidos posicionales + ambient tracks que se mezclan con el nivel de corrupción.
- **Datos**: Usar datapacks + código para estructuras y entidades.

---

## Filosofía de Diseño

> Menos es más.  
> El silencio es un arma.  
> La incertidumbre es más aterradora que la revelación completa.

El jugador nunca debe sentirse completamente seguro de lo que está pasando. Esa es la esencia del terror analógico.
