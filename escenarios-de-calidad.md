# Requisitos No Funcionales

## RNF01 - Seguridad
**Fuente:** Administrador del sistema  
**Estímulo:** Una solicitud de conexión entre el cliente y el servidor  
**Artefacto:** Comunicaciones del sistema  
**Ambiente:** Entorno en producción

**Respuesta:** Todas las comunicaciones deben realizarse a través de HTTPS  
**Medida de la respuesta:** Todas las conexiones utilizan HTTPS sin excepciones.

---

## RNF02 - Seguridad
**Fuente:** Administrador del sistema  
**Estímulo:** Solicitud de creación o modificación de una contraseña  
**Artefacto:** Base de datos de contraseñas  
**Ambiente:** Entorno en producción

**Respuesta:** Las contraseñas deben ser almacenadas con un algoritmo de hash seguro  
**Medida de la respuesta:** Todas las contraseñas almacenadas deben estar encriptadas con SHA-256 o un algoritmo superior.

---

## RNF03 - Seguridad
**Fuente:** Hacker malintencionado  
**Estímulo:** Intento de ataque de inyección SQL o fuerza bruta  
**Artefacto:** Sistema de seguridad de la base de datos y de autenticación  
**Ambiente:** Entorno en producción

**Respuesta:** El sistema debe bloquear el intento de ataque y alertar a los administradores  
**Medida de la respuesta:** Se deben registrar y bloquear todos los intentos de inyección SQL o fuerza bruta con una tasa de éxito del 100%.

---

## RNF04 - Escalabilidad
**Fuente:** Usuarios del sistema  
**Estímulo:** Un aumento en la cantidad de usuarios simultáneos hasta 10,000  
**Artefacto:** Sistema de gestión de usuarios y servidores  
**Ambiente:** Entorno en producción

**Respuesta:** El sistema debe mantener su rendimiento sin degradarse  
**Medida de la respuesta:** El rendimiento del sistema no debe degradarse al manejar hasta 10,000 usuarios simultáneamente.

---

## RNF05 - Rendimiento
**Fuente:** Usuario  
**Estímulo:** Solicitud de búsqueda de perfiles o empleos  
**Artefacto:** Motor de búsqueda  
**Ambiente:** Entorno en producción

**Respuesta:** El sistema debe retornar los resultados de búsqueda en menos de 2 segundos para el 90% de las consultas  
**Medida de la respuesta:** El 90% de las búsquedas deben completarse en menos de 2 segundos.

---

## RNF06 - Rendimiento
**Fuente:** Usuario  
**Estímulo:** Publicación de contenido multimedia (imágenes, videos)  
**Artefacto:** Servidor de almacenamiento multimedia  
**Ambiente:** Entorno en producción

**Respuesta:** El contenido multimedia debe cargarse en menos de 5 segundos  
**Medida de la respuesta:** El 95% del contenido multimedia debe cargarse en menos de 5 segundos.

---

## RNF07 - Rendimiento
**Fuente:** Usuario y empresa  
**Estímulo:** Intento de acceder a la plataforma  
**Artefacto:** Servidores del sistema  
**Ambiente:** Entorno en producción

**Respuesta:** El sistema debe estar disponible el 99.9% del tiempo anual  
**Medida de la respuesta:** El sistema debe estar disponible por lo menos 8,760 horas al año.

---

## RNF08 - Rendimiento
**Fuente:** Usuario  
**Estímulo:** Intento de acceso desde diferentes dispositivos (móvil y escritorio)  
**Artefacto:** Interfaz de usuario  
**Ambiente:** Entorno en producción

**Respuesta:** La interfaz debe ser accesible desde cualquier dispositivo  
**Medida de la respuesta:** El sistema debe cumplir con los estándares de usabilidad de W3C y ser accesible desde el 100% de dispositivos móviles y de escritorio compatibles.

---

## RNF09 - Rendimiento
**Fuente:** Usuario  
**Estímulo:** Intento de acceso desde diferentes navegadores (Chrome, Firefox, Safari, Edge)  
**Artefacto:** Interfaz web  
**Ambiente:** Entorno en producción

**Respuesta:** El sistema debe ser compatible con las versiones actuales de los principales navegadores  
**Medida de la respuesta:** El sistema debe ser compatible con las versiones actuales de Chrome, Firefox, Safari y Edge sin problemas de funcionalidad.

---

## RNF010 - Rendimiento
**Fuente:** Equipo de desarrollo  
**Estímulo:** Necesidad de actualizar o mantener el sistema  
**Artefacto:** Código fuente  
**Ambiente:** Entorno de desarrollo

**Respuesta:** El código debe ser modular y estar bien documentado  
**Medida de la respuesta:** El 100% del código debe cumplir con las mejores prácticas de programación, ser modular y tener documentación adecuada.
