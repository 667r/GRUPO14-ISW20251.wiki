**Contexto**

En el contexto de la historia de usuario 5, se desea notificar a los usuarios sobre las nuevas publicaciones de sus temas de interés, para lograr ésto se utilizará la [API de Mailgun](https://www.mailgun.com/es/productos/envios/api-email/api-email-gratuita/) para enviar correos electrónicos automatizados a los usuarios suscritos a temas específicos, notificándolos de nuevas publicaciones sin que deban ingresar a la plataforma para comprobar actualizaciones.

**Flujo de notificaciones**
1. El sistema detecta que se ha publicado un nuevo contenido.
2. El sistema consulta las preferencias de contenido y de notificación de los usuarios.
3. Para cada usuario interesado, el sistema crea una solicitud de correo usando la API, personalizando el mensaje con la información del boletín creado.
4. Mailgun procesa la solicitud y envía el correo a los usuarios.

- **Errores en la API:** Si Mailgun devuelve un error, el sistema debe reintentar enviar el correo después de un tiempo determinado, con un límite de 3 intentos.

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

    - El servidor, al recibir la solicitud, procesa los datos:
        - Verifica que el contenido_id y usuario_id existan en la base de datos
        - Genera el mensaje del correo con los detalles del contenido
        - Envía los datos del correo a la API para que procese el envío
    
    - Retorno: la API responde con un mensaje indicando si la operación fue exitosa 

        {

          "status": "success",

          "message": "Notificación enviada correctamente" 

        } 

2. Ruta: /notificaciones/error-reintento
    - Descripción: el sistema backend hace la solicitud al endpoint para manejar los errores y reintentar envíos fallidos.
    - Método HTTP: POST (indica que se está enviando información al servidor para procesarla)
    - Parámetros:

        - correo_id(string, requerido): ID del correo fallido

    - Cuerpo: objeto JSON que contiene el parámetro anterior

        {

          "correo_id": "c11"

        }
    - El servidor realiza lo siguiente:
        - Comprueba que correo_id sea válido y verifica cuantos intentos se han realizado
        - Vuelve a enviar el correo utilizando la API
        - Si es exitoso, marca el correo como enviado en la base de datos y actualiza los registros de notificaciones
        - si falla, aumenta el contador de intentos y programa otro intento

    - Retorno: el sistema responde indicando el estado del renintento 
        - Si el correo se envía correctamente:
 
            {

              "status": "success",

              "message": "Correo reenviado correctamente" 

            } 

        - Si el correo falla nuevamente, pero se permite otro intento:
 
            {

              "status": "reintento_programado",

              "message": "El correo no pudo ser enviado, se intentará nuevamente en 10 minutos" 

            } 

        - Si el correo no se envía correctamente y se ha llegado al límite de intentos:
 
            {

              "status": "error",

              "message": "No se pudo enviar el correo tras múltiples intentos" 

            } 
