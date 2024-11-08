**Contexto**

En el contexto de la historia de usuario 5, se desea notificar a los usuarios sobre las nuevas publicaciones de sus temas de interés, para lograr ésto se utilizará la [API de Mailgun](https://www.mailgun.com/es/productos/envios/api-email/api-email-gratuita/) para enviar correos electrónicos automatizados a los usuarios suscritos a temas específicos, notificándolos de nuevas publicaciones sin que deban ingresar a la plataforma para comprobar actualizaciones.

**Flujo de notificaciones**
1. El sistema detecta que se ha publicado un nuevo contenido.
2. El sistema consulta las preferencias de contenido y de notificación de los usuarios.
3. Para cada usuario interesado, el sistema crea una solicitud de correo usando la API, personalizando el mensaje con la información del boletín creado.
4. Mailgun procesa la solicitud y envía el correo a los usuarios.

- **Errores en la API:** Si Mailgun devuelve un error, el sistema debe reintentar enviar el correo después de un tiempo determinado.
