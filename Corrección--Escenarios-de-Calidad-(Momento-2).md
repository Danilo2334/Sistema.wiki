# Escenarios de Calidad 

## ID-EC01 - RQ-NF01 (Seguridad)

| FUENTE   | ESTÍMULO                                                       | ARTEFACTO             | AMBIENTE                                             |
|----------|-----------------------------------------------------------------|-----------------------|------------------------------------------------------|
| Atacante | Un atacante intenta realizar una inyección SQL en el sistema de autenticación. | Sistema de autenticación. | Sistema en producción con acceso a base de datos en la nube |

| RESPUESTA                                                                                          | MEDIDA DE LA RESPUESTA                                                                     |
|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| El sistema detecta el ataque, bloquea el acceso y registra el evento de seguridad en los logs. | El acceso debe ser bloqueado inmediatamente y el evento debe ser registrado en los registros de seguridad en menos de 1 segundo. |

---

## ID-EC02 - RQ-NF01 (Escalabilidad)

| FUENTE  | ESTÍMULO                                      | ARTEFACTO       | AMBIENTE                                          |
|---------|-----------------------------------------------|-----------------|---------------------------------------------------|
| Usuario | Incremento repentino de usuarios en el sistema. | Aplicación web | Sistema en producción con múltiples usuarios |

| RESPUESTA                                                                 | MEDIDA DE LA RESPUESTA                                                                   |
|---------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| El sistema distribuye la carga entre varios servidores para manejar el tráfico sin degradar el rendimiento. | El sistema debe soportar hasta 100.000 usuarios simultáneos sin pérdida de rendimiento. |

---

## ID-EC03 - RQ-NF01 (Rendimiento)

| FUENTE  | ESTÍMULO                                 | ARTEFACTO         | AMBIENTE                                         |
|---------|------------------------------------------|-------------------|--------------------------------------------------|
| Usuario | Un usuario ejecuta una búsqueda en el sistema | Motor de búsqueda | Sistema en operación con alta carga de trabajo |

| RESPUESTA                                                    | MEDIDA DE LA RESPUESTA                                          |
|--------------------------------------------------------------|-----------------------------------------------------------------|
| El sistema devuelve los resultados de búsqueda en menos de 2 segundos. | El sistema debe responder a las consultas en menos de 2 segundos |

---

## ID-EC05 - RQ-NF01 (Disponibilidad)

| FUENTE  | ESTÍMULO                                         | ARTEFACTO       | AMBIENTE                 |
|---------|--------------------------------------------------|-----------------|--------------------------|
| Usuario | Usuario intenta acceder al sistema en cualquier momento del día. | Aplicación web | Sistema en producción |

| RESPUESTA                                             | MEDIDA DE LA RESPUESTA                              |
|-------------------------------------------------------|-----------------------------------------------------|
| El sistema garantiza la disponibilidad del servicio sin interrupciones. | El sistema debe tener una disponibilidad del 99.9% anual. |

---

## ID-EC07 - RQ-NF01 (Usabilidad)

| FUENTE  | ESTÍMULO                                    | ARTEFACTO          | AMBIENTE                        |
|---------|---------------------------------------------|--------------------|---------------------------------|
| Usuario | Un usuario interactúa con la interfaz desde un dispositivo móvil | Interfaz de usuario | Uso en dispositivos móviles y escritorio |

| RESPUESTA                                         | MEDIDA DE LA RESPUESTA                                                              |
|---------------------------------------------------|-------------------------------------------------------------------------------------|
| La interfaz se adapta automáticamente a las diferentes resoluciones de pantalla. | El sistema debe cumplir con los estándares de usabilidad y debe ser completamente funcional en dispositivos móviles y de escritorio. |

---

## ID-EC06 - RQ-NF01 (Compatibilidad)

| FUENTE  | ESTÍMULO                                  | ARTEFACTO       | AMBIENTE                                              |
|---------|-------------------------------------------|-----------------|-------------------------------------------------------|
| Usuario | Un usuario accede al sistema utilizando diferentes navegadores web. | Aplicación web | Acceso desde navegadores modernos como Chrome, Firefox, Safari y Edge |

| RESPUESTA                                            | MEDIDA DE LA RESPUESTA                                                            |
|------------------------------------------------------|-----------------------------------------------------------------------------------|
| El sistema se visualiza y opera correctamente en todos los navegadores soportados. | El sistema debe ser completamente compatible con las versiones actuales de los navegadores más utilizados. |

---

## ID-EC08 - RQ-NF01 (Mantenibilidad)

| FUENTE              | ESTÍMULO                                     | ARTEFACTO       | AMBIENTE                 |
|---------------------|----------------------------------------------|-----------------|--------------------------|
| Equipo de desarrollo | Se debe actualizar el sistema con una nueva funcionalidad | Código fuente | Sistema en desarrollo |

| RESPUESTA                                                                                          | MEDIDA DE LA RESPUESTA                                                      |
|----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| La nueva funcionalidad se implementa sin causar errores en las partes existentes del sistema. | El código debe estar modularizado y documentado para facilitar las futuras actualizaciones y mantener el tiempo de mantenimiento en menos de 2 horas por tarea. |

---

## ID-EC09 - RQ-NF01 (Escalabilidad)

| FUENTE  | ESTÍMULO                                                  | ARTEFACTO                     | AMBIENTE                                         |
|---------|-----------------------------------------------------------|-------------------------------|--------------------------------------------------|
| Usuario | Múltiples usuarios intentan cargar archivos multimedia grandes al mismo tiempo | Sistema de almacenamiento de archivos | Sistema en producción con alta concurrencia |

| RESPUESTA                                                                                       | MEDIDA DE LA RESPUESTA                                                    |
|-------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| El sistema balancea la carga entre servidores de almacenamiento para procesar las cargas sin retrasos. | Los archivos deben cargarse en menos de 10 segundos en condiciones de alta demanda. |

---

## ID-EC10 - RQ-NF01 (Rendimiento)

| FUENTE  | ESTÍMULO                                               | ARTEFACTO                 | AMBIENTE                                         |
|---------|--------------------------------------------------------|---------------------------|--------------------------------------------------|
| Usuario | Un usuario intenta cargar una imagen o video a su perfil. | Interfaz de usuario y sistema de almacenamiento | Sistema en operación con alta carga de trabajo |

| RESPUESTA                                                     | MEDIDA DE LA RESPUESTA                                               |
|---------------------------------------------------------------|----------------------------------------------------------------------|
| El sistema procesa la carga del contenido multimedia y lo muestra en el perfil del usuario. | La carga del archivo no debe tardar más de 5 segundos para los usuarios. |

---

## ID-EC11 - RQ-NF01 (Seguridad)

| FUENTE  | ESTÍMULO                                                       | ARTEFACTO             | AMBIENTE                        |
|---------|----------------------------------------------------------------|-----------------------|---------------------------------|
| Usuario | El usuario realiza una operación que requiere transmisión de datos sensibles | Sistema de autenticación | Producción, con HTTPS habilitado |

| RESPUESTA                                                         | MEDIDA DE LA RESPUESTA                                           |
|-------------------------------------------------------------------|------------------------------------------------------------------|
| El sistema debe proteger los datos en tránsito mediante HTTPS. | El sistema debe asegurar que todas las comunicaciones sean encriptadas mediante HTTPS. |

---

## ID-EC11 - RQ-NF01 (Seguridad)

| FUENTE               | ESTÍMULO                                       | ARTEFACTO                       | AMBIENTE       |
|----------------------|------------------------------------------------|---------------------------------|----------------|
| Equipo de desarrollo | Se realiza una actualización en el sistema con una nueva funcionalidad | Código fuente y entorno de pruebas | Desarrollo     |

| RESPUESTA                                                                               | MEDIDA DE LA RESPUESTA                                                               |
|-----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| El sistema ejecuta pruebas automatizadas para verificar que las nuevas funcionalidades no afecten las existentes | Las pruebas automatizadas deben ejecutarse con una tasa de éxito del 100% antes de cada despliegue. |
