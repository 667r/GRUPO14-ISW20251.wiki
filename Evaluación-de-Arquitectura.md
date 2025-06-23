# Concerns


### Concern 1: **Modificabilidad** — Integración de nuevas fuentes de datos y servicios IA

#### ¿Cómo impacta decisiones de arquitectura?
- Se requiere un diseño desacoplado entre el backend y las fuentes de datos.
- Necesidad de interfaces genéricas para facilitar la incorporación de nuevas APIs, archivos o modelos IA.
- Impulsa la adopción de patrones como Strategy y módulos plug-and-play.

#### ¿Cómo lo aborda el diseño actual?
- **HU007** implementa una integración inicial con archivos CSV y APIs usando `pandas` y `requests`.
- Datos estructurados en `JSONField`, lo que permite flexibilidad en el modelo de datos.

#### ¿Qué falta o se recomienda mejorar?
- Implementar un sistema de validación de esquemas y errores por tipo de fuente.
- Introducir pruebas automáticas de integración.
- Estandarizar interfaces para futuros módulos IA (resumen).

---

### Concern 2: **Disponibilidad** — Operación continua durante todo el año

#### ¿Cómo impacta decisiones de arquitectura?
- Se deben considerar mecanismos de respaldo, monitoreo y recuperación ante fallos.
- Requiere separación entre servicios críticos y auxiliares.
- Arquitectura tolerante a fallos y recuperable ante eventos inesperados.

#### ¿Cómo lo aborda el diseño actual?
- **HU011** implementa respaldo automático con cron y script `backup.sh`.
- Interfaz accesible para realizar backups manuales.

#### ¿Qué falta o se recomienda mejorar?
- No hay monitoreo activo ni alertas ante fallos.
- Automatizar restauraciones ante desastres.
- Agregar sistema de logging persistente y notificación de errores.

---

### Concern 3: **Desplegabilidad** — Capacidad de actualizar sin interrumpir el servicio

#### ¿Cómo impacta decisiones de arquitectura?
- Implica contenedorización y separación de servicios.
- Necesita control de versiones, pruebas automatizadas y pipelines de CI/CD.

#### ¿Cómo lo aborda el diseño actual?
- Uso de Docker y cronjobs para tareas de mantenimiento.
- Rutas y scripts definidos para backups y pruebas.

#### ¿Qué falta o se recomienda mejorar?
- No se ha integrado un pipeline de integración continua o desplegación continua para despliegues seguros.
- Se recomienda adoptar prácticas como despliegue azul/verde para no interrumpir el servicio en caso de falla.

---

## 3. Análisis del Diseño Actual y Recomendaciones

Los concerns seleccionados han sido parcialmente abordados mediante las historias de usuario HU007 y HU011. No obstante, se identifican oportunidades de mejora relevantes en validación de datos externos, automatización de restauraciones, y actualización segura del sistema.

Para abordar completamente estos concerns, se sugiere:
- Modularizar aún más los componentes críticos.
- Aplicar principios SOLID y usar pruebas automatizadas.
- Incorporar monitoreo  y pipelines de integración continua o desplegación continua.

---

## 4. Trade-offs y Riesgos Detectados

- **Modularidad vs Complejidad**: Diseñar con muchos módulos mejora la extensibilidad pero puede dificultar las pruebas y aumentar el mantenimiento.
- **Disponibilidad vs Facilidad de despliegue**: Mantener el sistema en línea mientras se actualiza requiere infraestructura más compleja (containers, balanceadores de carga, etc.).
- **Desacoplamiento vs Rendimiento**: Abstraer las fuentes externas puede aumentar la latencia si no se gestionan correctamente los cates y procesos traseros(background).

---