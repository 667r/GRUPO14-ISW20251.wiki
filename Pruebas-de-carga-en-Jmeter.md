## Información General
- Todas las pruebas simulan solicitudes HTTP GET.
- A las pruebas se le configuro el 'duración aserrtion' el cual toma como tiempo de respuesta de 1 segundo si se excede procede a contarse como falla
---

##  Prueba Ejecutada

### `GET /api/boletines/`

- **Usuarios simulados:** `100`
- **Ramp-Up Period:** `2` segundos
- **Archivo:** `prueba_boletines.jmx`[Enlace](https://github.com/667r/GRUPO14-ISW20251/blob/main/loadtests/prueba_boletines.jmx)
- **Resultado esperado:** Tiempo de respuesta menor a 1000 ms.
- **Resultado observado:** falla de un 28% 
### **Observaciones que pueden afectar el tiempo:** 
- Sobrecarga momentánea del servidor por el ramp-up tan agresivo.
- Alguna consulta en el backend más costosa.
- Ausencia de cache o de optimización en ese endpoint en cargas tan agresivas.
### **Razonamiento Final:**
Se alcanza el resultado esperado con un ramp-up de 3 segundos porque el sistema dispone de más tiempo para distribuir y procesar las solicitudes de manera progresiva, evitando la sobrecarga repentina que ocurre con un ramp-up de solo 2 segundos. En ese caso más agresivo, muchas solicitudes llegan casi simultáneamente, lo que puede saturar temporalmente recursos como la base de datos o el servidor de aplicación, provocando respuestas lentas o fallidas. Por lo tanto, la diferencia en el comportamiento no se debe a la cantidad total de usuarios, sino a la velocidad con que se acumula la carga, lo que revela una limitación del sistema frente a aumentos abruptos de tráfico.


---

##  Otras Pruebas Programadas

### `GET /api/ping/`

- Archivo: `prueba_ping.jmx`[Enlace](https://github.com/667r/GRUPO14-ISW20251/blob/main/loadtests/prueba_ping.jmx)

### `GET /api/fuentes/`

- Archivo: `prueba_fuentes.jmx`[Enlace](https://github.com/667r/GRUPO14-ISW20251/blob/main/loadtests/pruebas_fuentes.jmx)
> Para ejecutar esta prueba hay que aplicar las migraciones que están especificadas README general para levantar el proyecto o no se puede acceder al endpoint
---
> Estas pruebas están listas para ser ejecutadas pero el hito pedia el estudio de una.


