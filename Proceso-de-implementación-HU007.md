# Implementación de HU: Importación de fuentes externas

## Historia de Usuario implementada

> **HU: Importación de datos externos**  
> *Como administrador de contenidos*, quiero que la plataforma permita importar fuentes externas, ya sea mediante archivos CSV o APIs, para garantizar que los boletines puedan generarse con información actualizada.

---

## Descomposición de tareas

| # | Tarea | Descripción |
|:-|:------|:------------|
| 1 | Crear modelo `FuenteExterna` | Definir un modelo en Django para almacenar información de fuentes CSV/API. |
| 2 | Crear formulario `FuenteExternaForm` | Crear un formulario para subir CSVs o registrar URLs de APIs. |
| 3 | Crear vista `crear_fuente` | Programar la vista para procesar el formulario y guardar la fuente. |
| 4 | Leer contenido de fuentes externas | Procesar el CSV con `pandas` o consumir la API externa usando `requests`. |
| 5 | Guardar contenido en campo `contenido` | Almacenar los datos extraídos en un `JSONField` en la base de datos. |
| 6 | Crear vista previa de las fuentes | Implementar una página para mostrar el contenido cargado de una fuente. |
| 7 | Agregar rutas en `urls.py` | Agregar las rutas para crear, listar, eliminar y ver fuentes. |

---

## Registro de trabajo realizado

| Tarea | Descripción | Tiempo empleado |
|:-----|:-------------|:----------------|
| 1 | Se creó el modelo `FuenteExterna` en `models.py` para registrar CSVs y APIs externas. | 20 min |
| 2 | Se desarrolló el formulario `FuenteExternaForm` en `forms.py` para gestionar el ingreso de nuevas fuentes. | 15 min |
| 3 | Se implementó la vista `crear_fuente` en `views.py`, permitiendo el procesamiento de archivos y URLs. | 40 min |
| 4 | Se agregó la lectura de archivos CSV usando `pandas` y de APIs usando `requests`. | 40 min |
| 5 | Se guardó el contenido estructurado en un campo `JSONField` en el modelo. | 10 min |
| 6 | Se programó la vista `vista_fuente` para mostrar el contenido de la fuente subida. | 30 min |
| 7 | Se actualizaron las rutas en `urls.py` para soportar las nuevas operaciones (listar, crear, ver, eliminar fuentes). | 10 min |

** Tiempo total estimado invertido:** `2 horas y 55 minutos`

---