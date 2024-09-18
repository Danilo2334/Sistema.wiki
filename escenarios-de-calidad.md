| *RNF01* | *SEGURIDAD* | *VERSIÓN* |
|------------|---------------|-------------|
| *FUENTE* | *ESTÍMULO* | *ARTEFACTO* | *AMBIENTE* |
| Administrador del sistema | Una solicitud de conexión entre el cliente y el servidor | Comunicaciones del sistema | Entorno en producción |
| *RESPUESTA* | *MEDIDA DE LA RESPUESTA* |
| Todas las comunicaciones deben realizarse a través de HTTPS | Todas las conexiones utilizan HTTPS sin excepciones. |

---

| *RNF02* | *SEGURIDAD* | *VERSIÓN* |
|------------|---------------|-------------|
| *FUENTE* | *ESTÍMULO* | *ARTEFACTO* | *AMBIENTE* |
| Administrador del sistema | Solicitud de creación o modificación de una contraseña | Base de datos de contraseñas | Entorno en producción |
| *RESPUESTA* | *MEDIDA DE LA RESPUESTA* |
| Las contraseñas deben ser almacenadas con un algoritmo de hash seguro | Todas las contraseñas almacenadas deben estar encriptadas con SHA-256 o un algoritmo superior |

---

| *RNF03* | *SEGURIDAD* | *VERSIÓN* |
|------------|---------------|-------------|
| *FUENTE* | *ESTÍMULO* | *ARTEFACTO* | *AMBIENTE* |
| Hacker malintencionado | Intento de ataque de inyección SQL o fuerza bruta | Sistema de seguridad de la base de datos y de autenticación | Entorno en producción |
| *RESPUESTA* | *MEDIDA DE LA RESPUESTA* |
| El sistema debe bloquear el intento de ataque y alertar a los administradores | Se deben registrar y bloquear todos los intentos de inyección SQL o fuerza bruta con una tasa de éxito del 100% |

---

| *RNF04* | *ESCALABILIDAD* | *VERSIÓN* |
|------------|---------------|-------------|
| *FUENTE* | *ESTÍMULO* | *ARTEFACTO* | *AMBIENTE* |
| Usuarios del sistema | Un aumento en la cantidad de usuarios simultáneos hasta 10,000 | Sistema de gestión de usuarios y servidores | Entorno en producción |
| *RESPUESTA* | *MEDIDA DE LA RESPUESTA* |
| El sistema debe mantener su rendimiento sin degradarse | El rendimiento del sistema no debe degradarse al manejar hasta 10,000 usuarios simultáneamente |

---

| *RNF05* | *RENDIMIENTO* | *VERSIÓN* |
|------------|---------------|-------------|
| *FUENTE* | *ESTÍMULO* | *ARTEFACTO* | *AMBIENTE* |
| Usuario | Solicitud de búsqueda de perfiles o empleos | Motor de búsqueda | Entorno en producción |
| *RESPUESTA* | *MEDIDA DE LA RESPUESTA* |
| El sistema debe retornar los resultados de búsqueda en menos de 2 segundos para el 90% de las consultas | El 90% de las búsquedas deben completarse en menos de 2 segundos |

---

| *RNF06* | *RENDIMIENTO* | *VERSIÓN* |
|------------|---------------|-------------|
| *FUENTE* | *ESTÍMULO* | *ARTEFACTO* | *AMBIENTE* |
| Usuario | Publicación de contenido multimedia (imágenes, videos) | Servidor de almacenamiento multimedia | Entorno en producción |
| *RESPUESTA* | *MEDIDA DE LA RESPUESTA* |
| El contenido multimedia debe cargarse en menos de 5 segundos | El 95% del contenido multimedia debe cargarse en menos de 5 segundos |

---

| *RNF07* | *RENDIMIENTO* | *VERSIÓN* |
|------------|---------------|-------------|
| *FUENTE* | *ESTÍMULO* | *ARTEFACTO* | *AMBIENTE* |
| Usuario y empresa | Intento de acceder a la plataforma | Servidores del sistema | Entorno en producción |
| *RESPUESTA* | *MEDIDA DE LA RESPUESTA* |
| El sistema debe estar disponible el 99.9% del tiempo anual | El sistema debe estar disponible por lo menos 8,760 horas al año |

---

| *RNF08* | *RENDIMIENTO* | *VERSIÓN* |
|------------|---------------|-------------|
| *FUENTE* | *ESTÍMULO* | *ARTEFACTO* | *AMBIENTE* |
| Usuario | Intento de acceso desde diferentes dispositivos (móvil y escritorio) | Interfaz de usuario | Entorno en producción |
| *RESPUESTA* | *MEDIDA DE LA RESPUESTA* |
| La interfaz debe ser accesible desde cualquier dispositivo | El sistema debe cumplir con los estándares de usabilidad de W3C y ser accesible desde el 100% de dispositivos móviles y de escritorio compatibles |

---

| *RNF09* | *RENDIMIENTO* | *VERSIÓN* |
|------------|---------------|-------------|
| *FUENTE* | *ESTÍMULO* | *ARTEFACTO* | *AMBIENTE* |
| Usuario | Intento de acceso desde diferentes navegadores (Chrome, Firefox, Safari, Edge) | Interfaz web | Entorno en producción |
| *RESPUESTA* | *MEDIDA DE LA RESPUESTA* |
| El sistema debe ser compatible con las versiones actuales de los principales navegadores | El sistema debe ser compatible con las versiones actuales de Chrome, Firefox, Safari y Edge sin problemas de funcionalidad |

---

| *RNF010* | *RENDIMIENTO* | *VERSIÓN* |
|------------|---------------|-------------|
| *FUENTE* | *ESTÍMULO* | *ARTEFACTO* | *AMBIENTE* |
| Equipo de desarrollo | Necesidad de actualizar o mantener el sistema | Código fuente | Entorno de desarrollo |
| *RESPUESTA* | *MEDIDA DE LA RESPUESTA* |
| El código debe ser modular y estar bien documentado | El 100% del código debe cumplir con las mejores prácticas de programación, ser modular y tener documentación adecuada |