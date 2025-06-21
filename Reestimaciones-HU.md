
## Reestimación de Historias de Usuario – Hito 5

A continuación se presenta la reestimación de las 5 HU definidas en el Hito 2, ajustando los Story Points en base a la experiencia real del proyecto, considerando tiempo invertido, feedback recibido y complejidad observada en su desarrollo o análisis. La escala utilizada fue la acordada por el grupo (1 a 8).

---

### HU007 – Integración de datos con fuentes externas
- **Estimación inicial:** 5  
- **Reestimación:** 6  
- **Estado:** Implementada  
- **Tiempo aproximado invertido:** 3 horas  
- **Actividades realizadas:**
  - Creación del modelo `FuenteExterna`.
  - Uso de `pandas` y `requests` para cargar y procesar datos desde CSV y APIs.
  - Validación mediante `JSON Schema`.
  - Desacoplamiento de lógica en `services/data_ingestion.py`.
  - Implementación de vista previa para validación visual.

**Justificación:**  
Esta HU fue inicialmente estimada como de complejidad media, pero su implementación reveló una complejidad alta, con validaciones estructurales, modularidad y múltiples puntos de fallo posibles. El feedback de arquitectura recomendó desacoplar y validar mejor las estructuras importadas. Al involucrar tanto lógica de backend como interacción con el usuario y diseño estructural, se eleva su estimación a 6.

---

### HU008 – Exportación de boletines a PDF
- **Estimación inicial:** 2  
- **Reestimación:** 3  
- **Estado:** No implementada  
- **Actividades realizadas:** Análisis técnico previo a implementación.

**Justificación:**  
Aunque parece una funcionalidad simple, mantener el formato visual del boletín al exportar requiere uso de librerías como `pdfkit` o `reportlab`, lo cual implica integración externa no trivial. Además, es posible que existan diferencias entre lo que se visualiza en pantalla y lo que se exporta. Se detectó mayor complejidad de lo esperado al estudiar cómo implementarlo correctamente, por lo que se ajusta a 3.

---

### HU009 – Registro histórico de boletines publicados
- **Estimación inicial:** 3  
- **Reestimación:** 3  
- **Estado:** No implementada  
- **Actividades realizadas:** Revisión y validación de estimación.

**Justificación:**  
Es una funcionalidad basada en lectura y filtrado, con lógica CRUD simple y sin transformaciones complejas. Se prevé implementar una vista ordenada cronológicamente, con bajo impacto en backend. Por su claridad y bajo riesgo técnico, la estimación original se mantiene.

---

### HU010 – Notificación interna de plazos
- **Estimación inicial:** 4  
- **Reestimación:** 5  
- **Estado:** No implementada  
- **Actividades realizadas:** Análisis técnico de lógica de temporización.

**Justificación:**  
Esta historia implica manejo de tiempos y lógica reactiva. Requiere establecer *jobs* que detecten fechas límite, notificaciones visuales en frontend, y respuestas ante cambios. El análisis mostró que es más compleja que otras tareas de backend puro, lo que justifica elevar su estimación a 5.

---

### HU011 – Copia automática de seguridad del sistema
- **Estimación inicial:** 2  
- **Reestimación:** 5  
- **Estado:** Implementada  
- **Tiempo aproximado invertido:** 1 hora 45 minutos  
- **Actividades realizadas:**
  - Script de backup (`backup.sh`) con `pg_dump`.
  - Configuración de cron en Docker y carpeta persistente.
  - Vista manual accesible desde `/admin/backup/manual/`.
  - Registro de logs de respaldo y validación visual de éxito/error.
  - Script `restore.sh` para restauración parcial.

**Justificación:**  
Aunque inicialmente parecía simple, la implementación efectiva implicó múltiples tareas técnicas y ajustes en arquitectura. Además, el feedback del Hito 3 y arquitectura exigió mejorar monitoreo, trazabilidad y restauración. El valor de esta HU en términos de confiabilidad y continuidad operativa es alto, y su esfuerzo se ajusta a 5.
