## Información General
- Todas las pruebas simulan solicitudes HTTP GET.
- A las pruebas se le configuro el 'duración aserrtion' el cual toma como tiempo de respuesta de 1 segundo si se excede procede a contarse como falla
---

##  Prueba Ejecutada

### `GET /api/boletines/`

- **Usuarios simulados:** `750`
- **Ramp-Up Period:** `30` segundos
- **Archivo:** `prueba_boletines.jmx`[Enlace](https://github.com/667r/GRUPO14-ISW20251/blob/main/loadtests/prueba_boletines.jmx)
- **Resultado esperado:** Tiempo de respuesta menor a 1000 ms.
- **Resultado observado:** falla de un 28.8% 
<img width="837" alt="Response Time Graph" src="https://github.com/user-attachments/assets/1ad16f40-d22b-4fec-9dd3-99c0b4a35855" />

### **Observaciones que pueden afectar el tiempo:** 

- Carga acumulada debido a la gran cantidad de usuarios concurrentes (750).
- Posibles cuellos de botella en consultas a base de datos o de respuestas.
- El sistema puede no estar optimizado para cargas tan grandes de forma continua.
- Recursos limitados del entorno de ejecución (CPU, memoria, red).

### **Razonamiento Final:**
Con 750 usuarios distribuidos en 30 segundos, se observa que el sistema alcanza su límite de rendimiento en ciertos momentos, reflejado en tiempos de respuesta que superan el umbral deseado.  La alta carga total genera un punto de saturación natural donde los recursos del servidor se ven exigidos al máximo. Esto sugiere que, si bien el sistema puede escalar razonablemente bajo cargas medias, no está completamente preparado para soportar una concurrencia tan alta de forma sostenida sin degradación del rendimiento. La causa no parece ser la velocidad del ramp-up, sino la magnitud total del tráfico simulado.


---

##  Otras Pruebas Programadas

### `GET /api/ping/`

- Archivo: `prueba_ping.jmx`[Enlace](https://github.com/667r/GRUPO14-ISW20251/blob/main/loadtests/prueba_ping.jmx)

### `GET /api/fuentes/`

- Archivo: `prueba_fuentes.jmx`[Enlace](https://github.com/667r/GRUPO14-ISW20251/blob/main/loadtests/pruebas_fuentes.jmx)
> Para ejecutar esta prueba hay que aplicar las migraciones que están especificadas README general para levantar el proyecto o no se puede acceder al endpoint
---
> Estas pruebas están listas para ser ejecutadas pero el hito pedia el estudio de una.


