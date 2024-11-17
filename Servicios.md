**Contexto**

En el contexto de la historia de usuario 5, se desea notificar a los usuarios sobre las nuevas publicaciones de sus temas de interés, para lograr ésto se utilizará la [API de Mailgun](https://www.mailgun.com/es/productos/envios/api-email/api-email-gratuita/) para enviar correos electrónicos automatizados a los usuarios suscritos a temas específicos, notificándolos de nuevas publicaciones sin que deban ingresar a la plataforma para comprobar actualizaciones.

**Flujo de notificaciones**
1. El sistema detecta que se ha publicado un nuevo contenido.
2. El sistema consulta las preferencias de contenido y de notificación de los usuarios.
3. Para cada usuario interesado, el sistema crea una solicitud de correo usando la API, personalizando el mensaje con la información del boletín creado.
4. Mailgun procesa la solicitud y envía el correo a los usuarios.

- **Errores en la API:** Si Mailgun devuelve un error, el sistema debe reintentar enviar el correo después de un tiempo determinado.

**Documentación**

1. Ruta: /notificaciones/publicacion
    - Descripción: Endpoint que permite al frontend (el cliente) enviar información sobre las nuevas publicaciones al backend (servidor).
    - Método HTTP: POST (indica que se están enviando datos al servidor)
    - Parámetros:

        - contenido_id(string, requerido): ID de la nueva publicación

        - usuario_id(string, requerido): ID de la persona interesada en la nueva publicación
    - Cuerpo: objeto JSON que contiene los parámetros anteriores

        {
          "contenido_id": "123",

          "usuario_id": "11"
        }

    - 
    - Retorno: la API responde con un mensaje indicando si la operación fue exitosa 

        {

          "status": "success",

          "message": "Notificación enviada correctamente" 

        } 

2. Ruta: /notificaciones/error-reintento
    - Descripción: Endpoint para manejar los errores y reintentar envíos fallidos.
    - Método HTTP: POST (indica que se está enviando información al servidor para procesarla)
    - Parámetros:

        - correo_id(string, requerido): ID del correo fallido

    - Cuerpo: objeto JSON que contiene el parámetro anterior

        {

          "correo_id": "c11"

        }

    - Retorno: el sistema responde indicando que el renintento está en proceso
 
        {

          "status": "reintento_en_proceso",

          "message": "Se intentará enviar el correo nuevamente" 

        } 

