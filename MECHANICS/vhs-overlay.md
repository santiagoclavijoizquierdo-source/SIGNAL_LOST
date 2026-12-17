# Sistema de Overlay VHS

## Elementos visuales

1. **Líneas de Tracking**  
   Líneas horizontales que se desplazan verticalmente de forma irregular.

2. **Ruido Estático**  
   Capa de ruido blanco/negro con opacidad variable.

3. **Aberración Cromática**  
   Separación de canales RGB, especialmente en los bordes de la pantalla.

4. **Glitches de Frame**  
   Momentos en los que la imagen se "congela", se desplaza o se fragmenta.

5. **Texto de Emergencia**  
   Mensajes superpuestos como:
   - `NO SIGNAL`
   - `SIGNAL LOST`
   - `PLEASE STAND BY`
   - Códigos de error aleatorios

## Intensidad

La intensidad del overlay está ligada directamente al nivel de Corrupción y a la proximidad de fuentes de señal (torres, entidades, cintas activas).

## Implementación sugerida

- Shader post-procesado personalizado
- O uso de librerías de efectos visuales en Fabric
- El overlay debe ser sutil al principio y abrumador en niveles altos
