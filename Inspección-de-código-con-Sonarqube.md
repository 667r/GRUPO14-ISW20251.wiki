# Issue de Calidad 1: Complejidad Cognitiva Excesiva en `vista_csv`

## ![image](https://github.com/user-attachments/assets/d388a88b-828c-418a-8140-6792dfb2fb09)


**Ubicación:** `vigifia_app/views.py`  
**Función:** `vista_csv`  
**Regla:** `python:S3776 - Cognitive Complexity of functions should not be too high`  
**Severidad:** 🟠 **Major**  
**Complejidad actual:** 21  
**Complejidad permitida:** 15  
**Impacto:** _Mantenibilidad_

---

## Descripción del problema

La función `vista_csv`, encargada de procesar y mostrar contenido de fuentes CSV o API en la vista web, excede el umbral de **complejidad cognitiva permitido por Sonarqube**, lo que hace difícil su comprensión y mantenimiento.

Esto se debe principalmente a:

- Uso excesivo de condicionales anidados (`if`, `elif`, `else`).
- Lógica ramificada con múltiples casos para distintas estructuras de datos.
- Repetición de patrones de renderizado.

---