# Política de seguridad

Este repositorio es un keylogger: por definición, su función es interceptar y almacenar todo lo que se teclea en la máquina. Además, el servidor escucha en `0.0.0.0`, de modo que el log queda expuesto a toda la red alcanzable. Este documento describe qué garantiza el proyecto, qué no, y cómo reportar fallos.

## Modelo de amenaza

**Qué asume el proyecto**

- La red local es razonablemente de confianza.
- El usuario que ejecuta el binario tiene permisos legítimos sobre su propia sesión.
- El proceso se mantiene en marcha solo el tiempo necesario.

**Qué cubre**

- Captura global de teclado, independiente de la ventana con el foco.
- Persistencia en un archivo local dentro del directorio de trabajo.
- Servicio HTTP en el puerto 27182 sobre todas las interfaces.
- Entrega como `text/plain; charset=utf-8`: el texto tecleado nunca se interpreta como HTML, así que no hay inyección de marcado ni de scripts.
- Descarte del log al alcanzar 5 MB, comprobado una vez en la primera pulsación tras arrancar.

**Qué no cubre**

- Cifrado del log en reposo.
- Cifrado del transporte (HTTP en claro, sin TLS).
- Autenticación de ningún tipo.
- Control de acceso por origen.
- Ocultación del proceso.
- Persistencia tras reinicio.
- Rotación no destructiva: al descartar el archivo se borra el anterior y no se conserva copia.
- Rotación durante la ejecución: el umbral solo se mira al arrancar.
- Integridad del log (sin firmas ni detección de manipulación).

## Superficie expuesta

Con el bind en `0.0.0.0`, la ruta `/` es alcanzable desde cualquier host que llegue a la máquina:

- Cualquier dispositivo de la LAN, incluidos invitados y dispositivos IoT.
- Redes compartidas: cafeterías, hoteles, oficinas, residencias.
- Toda internet, si se abre el puerto en el router o se publica con un túnel.
- Cualquier proceso local, aunque no haya red.

No hay credenciales, ni listas de permitidos, ni límite de peticiones.

## Datos que se recogen

Mientras el proceso está vivo, se captura **todo** lo que se teclee, con independencia de la aplicación:

- Credenciales, contraseñas y frases de contraseña.
- Números de tarjeta y datos bancarios introducidos a mano.
- URLs, búsquedas y parámetros de formulario.
- Correos, mensajes y texto de documentos.
- Nombres de usuario y cualquier identificador tecleado.
- El nombre de cada tecla no imprimible (`Return`, `Tab`, `ShiftLeft`, `CapsLock`…), mezclado con el texto.

Todo queda en `keylog.sot` como texto plano concatenado, sin marcas de tiempo ni separadores de sesión. No se puede saber qué se escribió ni cuándo, solo en qué orden. Las teclas no imprimibles se guardan con su nombre, de modo que el archivo intercala contenido real y etiquetas.

## Debilidades conocidas

Decisiones de diseño del proyecto, documentadas para que nadie asuma garantías que no existen.

**Archivo en claro.** `keylog.sot` no está cifrado ni codificado. Cualquiera con permiso de lectura sobre ese archivo obtiene el historial completo. Los permisos efectivos son los que aplique el `umask` del sistema al crearlo.

**Servidor sin autenticación.** La ruta `/` no pide credenciales: quien alcanza el puerto lee el log.

**Sin TLS.** HTTP en claro; el contenido viaja sin cifrar por la red, incluido el Wi-Fi.

**Escucha en todas las interfaces.** El puerto queda abierto de serie. En una red no confiable es el error de configuración más habitual.

**Rotación destructiva y tardía.** El umbral de 5 MB se comprueba una única vez, en la primera pulsación tras arrancar, y al superarlo se ejecuta `remove_file` sobre `keylog.sot`: el contenido anterior se pierde sin respaldo. Si el proceso sigue vivo, el archivo vuelve a crecer por encima de los 5 MB y no se vuelve a rotar hasta el siguiente arranque. Un log antiguo en disco es un log que sigue filtrando credenciales caducadas.

**Sin límite de peticiones.** Cada `GET` carga el archivo completo en memoria; peticiones repetidas consumen CPU y ancho de banda. El tamaño no está acotado en caliente, así que el coste por petición crece con el tiempo de ejecución.

**Sin caché controlada.** No se envía `Cache-Control`, de modo que el navegador puede conservar una copia del log en su caché en disco y seguir mostrándola después de que el archivo se haya rotado.

**Estado siempre 200.** La ruta devuelve `200 OK` aunque el archivo no exista, con un mensaje de error como cuerpo. Un cliente no distingue "log vacío" de "log inexistente" por el código de estado.

**Captura incompleta.** `Enter`, `Tab`, `Backspace` y modificadores se registran como su nombre en lugar de como salto de línea, tabulación o control, y `Shift` no se aplica, así que mayúsculas y símbolos salen como su tecla base. La reconstrucción del texto original es ambigua.

**Sin ocultación.** El proceso es visible en el listado de tareas y muere con la sesión.