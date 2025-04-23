# Actores relevantes
## Actores Internos (actualizados)
###  Administrador

* Unidad de Información.

* Encargado de la gestión general del sistema, configuración de roles, permisos y mantenimiento.

### Colaboradores

* Equipo de U3I, Ejecutivos de Innovación de la UPP y Unidad de Desarrollo Territorial (UDT).

* Realizan análisis de información, creación y edición de contenido (boletines, estudios, panoramas).

###  Validador de contenido (Nuevo)

* Puede ser un rol asignado a un colaborador o usuario especializado.

* Su función es revisar y aprobar los boletines antes de su publicación final.

### Motor de notificaciones (Nuevo, automatizado)

* Componente automatizado del sistema.

* Encargado de enviar alertas por correo o dentro del sistema (plazos, nuevos boletines, cambios en fuentes).

## Actores Externos (actualizados)
### Usuarios

* Usuarios finales que consumen la información generada (boletines, panoramas, estudios).

* Solo lectura, pero pueden suscribirse y recibir notificaciones.

### Profesionales

* De instituciones asociadas como FIA, INIA, Ciren, CONAF, Odepa, Infor, SAG, INDAP, Corfo, MinCiencia, universidades, consultoras.

* Utilizan la información como base para decisiones estratégicas o difusión.

### Fuentes externas (Nuevo)

* APIs, bases de datos y sistemas de información científica confiables como FAO, boletines meteorológicos, revistas académicas, etc.


***


# Diagrama de contexto

![03-_Modelo_de_contexto___dominio](uploads/c98a819ff2fccf6753f729d83425c91e/03-_Modelo_de_contexto___dominio.jpeg)

***

# Justifiacion de las actualizaciones

> La incorporación de nuevos actores al modelo del sistema y la actualización del diagrama de contexto se fundamentan en la necesidad de reflejar adecuadamente las funcionalidades solicitadas por el cliente en los nuevos requerimientos. Por ejemplo, el requerimiento 1. Recopilación de datos indica que el sistema debe conectarse a fuentes externas como la FAO o boletines meteorológicos, lo que justifica la incorporación del actor Fuentes externas, que ahora forma parte del flujo de datos hacia Vigifia. Asimismo, el punto 2. Procesamiento de información establece que se debe permitir una validación previa del contenido antes de su publicación, lo que motivó la adición del rol Validador de contenido, encargado de asegurar la calidad editorial y científica. Además, en el requerimiento 4. Publicación y distribución, se menciona explícitamente el uso de notificaciones y envío automático por correo electrónico, lo que sustenta la inclusión del actor automatizado Motor de notificaciones, como parte del sistema interno. Estos cambios permiten al sistema representar con fidelidad los nuevos parametros exigidos por el cliente.

