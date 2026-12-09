# Keylogger Web en Rust

Keylogger educativo en Rust: captura todas las pulsaciones del teclado a nivel de sistema, las guarda en `keylog.sot` y las publica por HTTP en el puerto 27182. Registra en cualquier aplicación con el foco, no solo en una ventana. Simple a propósito: sin cifrado, sin autenticación y sin ocultación.

El servidor escucha en `0.0.0.0`, es decir, en todas las interfaces de red. Cualquier equipo de tu red local puede leer el log completo.

## Requisitos

- Rust estable (https://rustup.rs).
- Linux: usuario en el grupo `input` (cierra sesión después), `libx11-dev`, `libxtst-dev` y `libxi-dev`. Solo X11; en Wayland usa XWayland.
- macOS: permiso en Privacidad y Seguridad → Accesibilidad.
- Windows: nada.

## Ejecución

    cargo run --release

El proceso reserva el puerto 27182 en todas las interfaces. Teclea lo que quieras y abre desde el navegador:

    http://IP-DE-TU-EQUIPO:27182

Puedes obtener la IP con:

    ip -4 addr show        # Linux
    ipconfig               # Windows
    ipconfig getifaddr en0 # macOS

Desde la propia máquina también funciona `http://127.0.0.1:27182`. `Ctrl+C` detiene la captura.

## Exposición en red

Al usar `0.0.0.0` el puerto deja de ser privado:

- Cualquier dispositivo de tu red (móvil, portátil, televisor, invitados) alcanza el log sin credenciales.
- En redes compartidas (cafetería, hotel, oficina, piso de estudiantes) eso incluye a desconocidos.
- Solo sale a internet si además abres el puerto en el router o usas un túnel.

Para acotarlo, limita el acceso con el firewall del sistema:

    sudo ufw allow from 192.168.1.0/24 to any port 27182   # Linux

En Windows el aviso del firewall al arrancar permite elegir red privada o pública. En macOS, Ajustes → Red → Firewall.

Si quieres volver a restringirlo solo a tu equipo, cambia en el código:

    SocketAddr::from(([0, 0, 0, 0], 27182))

por:

    SocketAddr::from(([127, 0, 0, 1], 27182))

## Funcionamiento

`rdev::listen` corre en un hilo propio y entrega cada evento a `event_handler`, que filtra `KeyPress` y escribe el nombre de la tecla en el archivo (global, abierto una vez con `LazyLock`, protegido por `Mutex`, en modo append). Un servidor `axum` lee el archivo con `tokio::fs` y lo devuelve en `/` como texto plano, con `Content-Type: text/plain; charset=utf-8`.

Al abrir el archivo se consulta su tamaño. Si ya ocupa 5 MB o más, se borra y se crea uno nuevo vacío. La comprobación ocurre una sola vez, en la primera pulsación tras arrancar: mientras el proceso siga vivo el tamaño no se vuelve a mirar y el archivo puede crecer por encima de ese límite.

## Limitaciones

- Sin cifrado ni autenticación; cualquiera en la red lo lee.
- Sin marcas de tiempo ni separadores de sesión.
- La rotación a 5 MB solo se comprueba al arrancar y borra el log anterior sin respaldo.
- No hay refresco automático: la página se recarga a mano.
- No registra `Enter`, `Tab`, `Backspace` ni modificadores como salto o control; se escriben con su nombre (`Return`, `Tab`, `ShiftLeft`…), así que el log mezcla texto y etiquetas.
- No aplica `Shift` ni la distribución del teclado: no distingue mayúsculas y los símbolos salen como su tecla base.
- No se oculta ni persiste tras reiniciar.

## Problemas

- No se escribe nada: faltan permisos (grupo input, Accesibilidad) o estás en Wayland.
- Aborta al instante: el puerto 27182 está ocupado.
- Página vacía: no se ha tecleado nada todavía.
- No carga desde otro equipo: firewall bloqueando, IP incorrecta, o los dispositivos están en VLAN o subredes distintas.

## Aviso

Captura todo lo tecleado, incluidas contraseñas, en texto plano sin cifrar y accesible desde la red local.