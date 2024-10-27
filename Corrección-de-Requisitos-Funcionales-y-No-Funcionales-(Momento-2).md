# Requisitos Funcionales y No Funcionales

## Requisitos Funcionales

### Registro y Autenticación de Usuarios
- **RF01:** El sistema debe permitir a los usuarios registrarse utilizando su dirección de correo electrónico.
- **RF02:** El sistema debe permitir a los usuarios autenticarse utilizando sus credenciales (correo y contraseña).
- **RF03:** El sistema debe permitir la autenticación utilizando cuentas de redes sociales (Facebook, Google, LinkedIn).
- **RF04:** El sistema debe permitir a los usuarios recuperar su contraseña mediante un proceso de recuperación segura y enviar un enlace de restablecimiento al correo electrónico.
- **RF05:** El sistema debe enviar un correo de verificación al registrarse para confirmar la dirección de correo y activar la cuenta.
- **RF06:** El sistema debe implementar mecanismos anti-bot durante el registro y autenticación para evitar accesos automatizados.
- **RF07:** El sistema debe bloquear las cuentas tras 5 intentos fallidos de inicio de sesión y permitir la recuperación mediante verificación por correo electrónico.

### Gestión de Perfil de Usuario
- **RF08:** El sistema debe permitir a los usuarios crear y editar un perfil profesional que incluya información personal, experiencia laboral, educación, habilidades y certificaciones.
- **RF09:** El sistema debe permitir a los usuarios cargar y modificar una foto de perfil y un banner personalizado.
- **RF10:** Los usuarios deben poder agregar o eliminar habilidades, experiencia y certificaciones en su perfil, y poder importarlas desde plataformas externas.
- **RF11:** El sistema debe permitir a los usuarios configurar la visibilidad de su perfil (público, privado o visible solo para conexiones).

### Conexiones y Red de Contactos
- **RF12:** El sistema debe permitir a los usuarios enviar, recibir y gestionar solicitudes de conexión a otros usuarios.
- **RF13:** El sistema debe permitir a los usuarios aceptar, rechazar y eliminar conexiones.
- **RF14:** Los usuarios deben poder ver las actualizaciones de sus contactos en un feed de noticias.
- **RF15:** El sistema debe permitir a los usuarios bloquear y etiquetar contactos para organizar mejor sus conexiones.

### Publicaciones y Contenido
- **RF16:** El sistema debe permitir a los usuarios crear y publicar actualizaciones de estado, artículos y compartir contenido multimedia (imágenes, vídeos, documentos).
- **RF17:** Los usuarios deben poder editar y eliminar las publicaciones que hayan creado.
- **RF18:** El sistema debe permitir a los usuarios interactuar con las publicaciones mediante funcionalidades de “me gusta” y comentarios.
- **RF19:** El sistema debe permitir a los usuarios compartir publicaciones en redes sociales externas como LinkedIn y Twitter.
- **RF20:** El sistema debe ofrecer una vista previa de las publicaciones antes de publicarlas.

### Búsqueda y Exploración de Perfiles
- **RF21:** El sistema debe permitir a los usuarios buscar perfiles, empresas y ofertas de empleo utilizando un motor de búsqueda.
- **RF22:** El sistema debe permitir a los usuarios filtrar los resultados de búsqueda por criterios como ubicación, industria, nivel de experiencia, tipo de contrato y disponibilidad para trabajo remoto.
- **RF23:** Los resultados de búsqueda deben estar paginados para facilitar la navegación.

### Ofertas de Empleo
- **RF24:** El sistema debe permitir a las empresas publicar ofertas de empleo con detalles específicos (descripción, requisitos, ubicación y tipo de contrato).
- **RF25:** El sistema debe permitir a los usuarios postularse a ofertas de empleo publicadas, adjuntando su currículum y otros documentos necesarios.
- **RF26:** El sistema debe permitir a los usuarios ver y gestionar sus postulaciones a ofertas de empleo, con actualizaciones en tiempo real.
- **RF27:** El sistema debe notificar a las empresas en tiempo real cuando los usuarios se postulan a sus ofertas de empleo.
- **RF28:** Los usuarios deben poder guardar ofertas de empleo como favoritas para revisarlas más tarde.

### Mensajería y Notificaciones
- **RF29:** El sistema debe permitir a los usuarios comunicarse directamente con sus conexiones a través de un sistema de mensajería interna.
- **RF30:** Los usuarios deben poder compartir archivos (imágenes, documentos) a través de los mensajes.
- **RF31:** El sistema debe notificar en tiempo real a los usuarios sobre nuevas solicitudes de conexión, mensajes y actualizaciones relevantes.
- **RF32:** Los usuarios deben poder ver el historial completo de sus conversaciones con otras conexiones.

### Privacidad y Configuración de la Cuenta
- **RF33:** El sistema debe permitir a los usuarios ajustar la privacidad de su perfil y publicaciones.
- **RF34:** Los usuarios deben poder gestionar sus configuraciones de cuenta, como el correo electrónico y la contraseña.
- **RF35:** Los usuarios deben poder eliminar su cuenta de manera definitiva, eliminando todos sus datos personales de la plataforma.

### Integración con Otras Plataformas
- **RF36:** El sistema debe permitir la integración con servicios de terceros para importar datos como portafolios de trabajo y certificaciones (por ejemplo, LinkedIn y GitHub).
- **RF37:** Los usuarios deben poder compartir sus perfiles y publicaciones en otras redes sociales (LinkedIn, Facebook, Twitter).

### Interfaz y Experiencia de Usuario
- **RF38:** El sistema debe proporcionar una interfaz de usuario intuitiva y amigable, adaptable a dispositivos móviles y de escritorio.

---

## Requisitos No Funcionales

### Seguridad
- **RNF01:** El sistema debe utilizar HTTPS para todas las comunicaciones entre el cliente y el servidor.
- **RNF02:** Las contraseñas de los usuarios deben ser almacenadas utilizando técnicas de hash seguras.
- **RNF03:** El sistema debe implementar medidas de protección contra ataques comunes como inyecciones SQL y ataques XSS.
- **RNF04:** El sistema debe realizar auditorías de seguridad periódicas para identificar y solucionar vulnerabilidades.

### Escalabilidad
- **RNF05:** El sistema debe ser capaz de manejar hasta 100.000 usuarios simultáneamente sin degradar el rendimiento.
- **RNF06:** El sistema debe ser capaz de escalar horizontalmente aumentando servidores y verticalmente aumentando los recursos del servidor.

### Rendimiento
- **RNF07:** El tiempo de respuesta del sistema debe ser inferior a 3 segundos en todas las operaciones principales.
- **RNF08:** Las publicaciones de contenido multimedia no deben tardar más de 5 segundos en cargarse.
- **RNF09:** El sistema debe mantener un tiempo de respuesta consistente durante los periodos pico de uso.

### Disponibilidad
- **RNF10:** El sistema debe tener una disponibilidad del 99,9% anual.
- **RNF11:** El sistema debe ser capaz de recuperarse en menos de 5 minutos en caso de fallos críticos.

### Usabilidad
- **RNF12:** La interfaz debe ser accesible desde dispositivos móviles y de escritorio, cumpliendo con los estándares de usabilidad establecidos por W3C.
- **RNF13:** El diseño debe cumplir con los estándares de accesibilidad WCAG para asegurar la usabilidad por parte de personas con discapacidades.

### Compatibilidad
- **RNF14:** El sistema debe ser compatible con las versiones actuales y dos anteriores de Chrome, Firefox, Safari y Edge.
- **RNF15:** El sistema debe ser compatible con iOS y Android.

### Mantenimiento
- **RNF16:** El código debe estar documentado siguiendo buenas prácticas y ser modular para facilitar las actualizaciones.
- **RNF17:** El sistema debe tener un entorno de pruebas automatizadas para asegurar que las nuevas características no afecten las funcionalidades existentes.
