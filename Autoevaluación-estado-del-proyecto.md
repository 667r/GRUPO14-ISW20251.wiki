---
title: Autoevaluación del estado del proyecto
---


# Alphas identificados:

* Requisitos
  * Coherentes
  * Definidos
    * El cliente definió los requisitos claramente y aunque hubo agregados, no cambiaron el plan inicial. La mayoría de los funcionales se implementaron bien, pero falta mejorar lo visual.
* Stakeholders
  * Representados
  * Ausentes
    * El cliente participó en la fase inicial y respondió preguntas, pero no evaluó los hitos ni se involucró en la revisión final. No se sabe si está satisfecho con el resultado.
* Oportunidad
  * Esbozada
  * Tratada
    * Se identificó una necesidad real (gestión de material y de PDFs), pero no se ha probado con usuarios finales ni confirmado su utilidad para el cliente.
* Sistema de Software
  * Arquitectura seleccionada
  * Demostrable
    * Existe un prototipo funcional que cumple con los requisitos básicos y que está trabajado y estructurado en una aruqitectura seleccionada, aunque tiene errores y necesita mejoras visuales y de configuración.
* Trabajo
  * En curso
  * Coordinado
  * Lento en un comienzo
    * El trabajo en una primera instancia fue un poco lento y descoordinado ya que no se conocían contenedores para la dockerización del proyecto, pero entre que se dockerizó y se coordinó mejor el trabajo ya se dió una metodología específica para trabajar.
* Forma de trabajo
  * Reconocido
  * En uso
    * Hay un entendimiento general de cómo se va a trabajar, aunque no haya una estructura clara de asignación de tareas.
* Equipo
  * Estable
  * Conocido
    * El equipo está conformado, a pesar del cambio de integrantes, todos están informados sobre el proyecto.

# Alphas prioritarios:

- Para los dos Alphas más prioritarios, nos vamos a enfocar en Requisitos y Stakeholders, ya que ambos impactan directamente la calidad del producto y su aceptación por parte del cliente.

**1.Requisitos De "Definidos" a "Aceptables"**

Medidas concretas para avanzar a "Aceptables":

1. **Revisión detallada de los requisitos visuales:** Identificar específicamente qué aspectos del diseño necesitan mejoras (accesibilidad, usabilidad, seguridad).
2. **Validación con el cliente:** Mostrar las funcionalidades implementadas hasta el momento y obtener retroalimentación sobre si cumplen con sus expectativas.
3. **Establecimiento de criterios de aceptación:** Definir con claridad cómo se considerará un requisito completamente implementado.
4. **Pruebas de usuario:** Hacer pequeñas sesiones con potenciales usuarios para evaluar la experiencia y ajustar según el feedback.

**2. Stakeholders De "Ausentes" a "Colaboradores"**

Medidas concretas para avanzar a "Colaboradores":

1. **Solicitar reuniones periódicas con el cliente:** Asegurar su participación en revisiones de avances y obtener su feedback constante.
2. **Establecer un canal de comunicación más directo:** Puede ser un grupo en una plataforma como el mismo gitlab o un documento compartido para comentarios.
3. **Proponer una revisión formal del producto:** Presentar la versión actual y preguntar qué ajustes considera necesarios.
4. **Documentar las interacciones con el cliente:** Registrar las solicitudes y observaciones del cliente para darles seguimiento.


# Riesgos :

1. **Edición de boletines** (Riesgo de alta exposición)
     * Descripción: En caso de error no se pueden editar , se podrían re-subir pero no hay una 
                    herramienta para eliminar el erróneo.
     * Objetivo Afectado: Calidad del contenido publicado
     * Impacto : Alto.
     * Probabilidad de ocurrencia: Alto.
     * Estado de Riesgo : Activo y no mitigado.

2. **Cambio en requisito** (Riesgo de alta exposición)
     * Descripción: Si los stakeholders tiene cambio en los requerimiento y están conforme con 
                    lo desarrollado.
     * Objetivo afectado : Cumplimiento de requisitos.
     * Impacto : Alto.
     * Probabilidad de ocurrencia : Alto.
     * Estado de Riesgo : Activo y no mitigado.

3. **Problema con el registro e inicio de sesión** (Riesgo de alta exposición)
     * Descripción: El sistema actual no diferencia entre los tipos de usuario, lo que significa 
                    que el inicio de sesión confirma el acceso, pero no tiene un impacto real en 
                    la funcionalidad del sistema.
     * Objetivo Afectado:Gestión y control de usuarios, seguridad, experiencia del usuario.
     * Impacto: Alto.
     * Probabilidad de Ocurrencia: Alta.
     * Estado de Riesgo: Activo y no mitigado.
     
4. **Duplicación de boletines** (Riesgo de media exposición)
     * Descripción: Si dos personas por error crean el mismo boletín el sistema público ambas.
     * Objetivo afectado: Consistencia de información pública.
     * Impacto : Alto.
     * Probabilidad de ocurrencia : Media.
     * Estado de riesgo : Activo y no mitigado.

5. **Bajo rendimiento** (Riesgo de Baja exposición)
     * Descripción: Consultas o transacciones lentas de la página, en caso de consultas masiva a 
                    futuro.
     * Objetivo afectado : Cumplimiento de requisitos
     * Impacto : Bajo
     * Probabilidad de ocurrencia : Alto
     * Estado de Riesgo : No activo

