# Keylogger Web en Rust

Keylogger educativo en Rust: captura todas las pulsaciones del teclado a nivel de sistema, las guarda en `keylog.sot` y las publica por HTTP en el puerto 8000. Registra en cualquier aplicación con el foco, no solo en una ventana. Simple a propósito: sin cifrado, sin autenticación y sin ocultación.

El servidor escucha en `0.0.0.0`, es decir, en todas las interfaces de red. Cualquier equipo de tu red local puede leer el log completo.

## Requisitos

- Rust estable (https://rustup.rs).
- Linux: añade tu usuario al grupo input y cierra sesión:

    sudo usermod -aG input "$USER"

- Linux, dependencias de compilación:

    sudo apt install libx11-dev libxtst-dev libxi-dev

- Linux solo X11; en Wayland usa XWayland.
- macOS: permiso en Privacidad y Seguridad → Accesibilidad.
- Windows: sin configuración.

## Dependencias (Cargo.toml)

    [dependencies]
    rdev = "0.5"
    axum = "0.7"
    tokio = { version = "1", features = ["full"] }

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

`rdev::listen` corre en un hilo propio y entrega cada evento a `event_handler`, que filtra `KeyPress` con carácter imprimible y lo añade al archivo (global, abierto una vez con `LazyLock`, protegido por `Mutex`, en modo append). Un servidor `axum` lee el archivo con `tokio::fs` y lo devuelve en `/` como HTML.

## Limitaciones

- Se sirve como HTML: `<`, `>` y `&` alteran la página.
- Sin cifrado ni autenticación; cualquiera en la red lo lee.
- Sin límite de tamaño y sin marcas de tiempo.
- No registra `Enter`, `Tab`, `Backspace` ni modificadores, así que no hay saltos de línea.
- No aplica `Shift` ni la distribución del teclado: no distingue mayúsculas y los símbolos salen como su tecla base.
- No se oculta ni persiste tras reiniciar.

## Problemas

- No se escribe nada: faltan permisos (grupo input, Accesibilidad) o estás en Wayland.
- Aborta al instante: el puerto 8000 está ocupado.
- Página vacía: no se ha tecleado nada imprimible todavía.
- No carga desde otro equipo: firewall bloqueando, IP incorrecta, o los dispositivos están en VLAN o subredes distintas.

## Aviso

Captura todo lo tecleado, incluidas contraseñas, en texto plano sin cifrar y accesible desde la red local.