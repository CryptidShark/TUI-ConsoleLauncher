# Cythernoir Launcher

**Cythernoir Launcher** es un fork avanzado de T-UI Console Launcher: una pantalla de inicio para Android que combina una terminal interactiva de alto rendimiento con accesos a aplicaciones, tarjetas informativas, automatización con Termux y controles avanzados del sistema.

El nombre de la aplicación, su pantalla “Acerca de” y la documentación usan **Cythernoir Launcher**, conservando el crédito al proyecto base de T-UI.

---

## 🚀 Nuevas Funcionalidades Principales

- **Animación Matrix de Carga Personalizable:** Al conectar tu dispositivo al cargador, aparece un fondo Matrix por detrás del launcher con dígitos binarios fluyendo de abajo hacia arriba (simulando que la energía sube desde el cable) y un gran rayo central (`⚡`). Puedes personalizar su color con:
  ```bash
  theme set charging_color #00FF9F
  ```
- **Integración con Termux:** Ejecuta scripts (`termux run <script>`), conéctate a sesiones tmux (`termux tmux`) y crea tarjetas dinámicas de monitoreo (`visual script <script>`).
- **Storage Access Framework (SAF):** Gestión moderna y segura de archivos en Android 10+ / API 37 mediante selectores de árboles de documentos.
- **Gestos Táctiles y Keybinds:** 
  - Gestos configurables: **Deslizar arriba** (buscador), **deslizar abajo** (notificaciones), **deslizar lateral** (cambio de workspaces) y doble toque.
  - Configura o cambia estos gestos en cualquier momento usando el comando `config`:
    ```bash
    config -set swipe_up_cmd search
    config -set swipe_down_cmd notifications
    config -set swipe_left_cmd workspace next
    config -set swipe_right_cmd workspace prev
    config -set double_tap_lock false
    config -set double_tap_cmd time
    ```
  - Teclas de función virtuales para accesos rápidos escribiendo `F1` hasta `F10` (configurables con `keybind F1 <cmd>`).
- **Comandos Personalizados (`command`):** Crea comandos compuestos y secuencias personalizadas (ej. `command create G search google`, `command create ops clear; time; monitor`), con persistencia en JSON.
- **Bienestar digital consciente:** `mindful mark <app>` pausa la apertura de una app elegida y pide confirmación desde la consola (`mindful continue`, `mindful breathe` o `mindful cancel`). Consulta el tiempo de pantalla de Android con `stats` o `usage`; Android solicita habilitar “Acceso a datos de uso” la primera vez.
- **Edge Dock táctil configurable:** Añade hasta ocho aliases, asigna símbolos o emoji y elige borde y densidad: `alias add w WhatsApp`, `dock add w`, `dock icon w 📱`, `dock side left`, `dock size compact`, `dock enable`. También puedes ajustar borde y tamaño desde `settings`. `dock icon w reset` restaura el alias; `dock disable` oculta el dock.
- **Ayuda contextual y sugerencias:** Escribe un comando seguido de espacio, por ejemplo `widget `, `dock `, `workspace ` o `visual `, para ver sus acciones disponibles. Los comandos basados en parámetros como `config`, `theme` y `notes` ofrecen sugerencias de opciones.
- **Historial CLI consultable:** `history list`, `history find <texto>` y `history run <número>` permiten buscar y recuperar comandos; el comando recuperado se coloca en el prompt para revisarlo antes de ejecutarlo. `history clear` borra el historial guardado. El modo incógnito no guarda ni muestra ese historial.
- **Navegación rápida configurable:** Mantiene aliases, perfiles de workspace con tarjetas/widget, búsqueda con sugerencias y gestos configurables. Cambia de perfil con los gestos laterales (`workspace next` / `workspace prev`) y abre el índice de apps con `apps`.
- **Monitor de Sistema Completo (`monitor` / `visual sys`):** Visualiza en tiempo real uso de CPU, RAM, temperatura de batería, red y señal, con modo CRT opcional (`-crt` / `-nocrt`).
- **Text-to-Speech (TTS) y OCR (`tts`, `ocr`):** Lee texto en voz alta con el motor del sistema o extrae texto óptico de imágenes mediante SAF directo al portapapeles.
- **Asistente Flotante / Overlay (`overlay`):** Mini-terminal flotante accesible desde cualquier aplicación superpuesta en pantalla (`overlay show`).
- **Controles del sistema compatibles con Android moderno:** `wifi`, `data` y `airplane` abren los controles de conectividad de Android para que confirmes el cambio. Las apps normales ya no pueden alternar esos radios directamente en versiones modernas; el launcher informa que abrió los controles en vez de mostrar un estado que no cambió.
- **Brillo preciso (`brightness <0-100>`):** Ajusta el brillo del sistema y de la ventana del launcher usando el rango correcto. Android puede pedir permiso de modificación de ajustes.

---

## 🎨 Temas Modernizados (Tendencia 2026)

Cythernoir incluye paletas de color de primer nivel inspiradas en los estándares de la comunidad de desarrolladores y optimizadas para WCAG AA:
- `catppuccin_mocha` (Pastel cálido oscuro)
- `material_you` (acento dinámico del sistema en Android 12+)
- `tokyo_night` (Azul-púrpura optimizado para OLED)
- `gruvbox_hard` (Retro cálido de alto contraste)
- `catppuccin_latte` (Modo claro limpio)
- `classic_terminal`, `windows_terminal`, `modern_terminal`, `cyber_terminal`, `neo_terminal`, `amber_terminal`, `nord_terminal`, `dracula_terminal`, `amoled_terminal`, `watchdogs_cyber`, `ghost_shell`, `catppuccin_mocha`, `tokyo_night`, `gruvbox_hard` y `catppuccin_latte`.
- `theme preview <nombre>` muestra una tarjeta real con la paleta y un botón para aplicarla. También puedes elegir cualquiera de los 15 temas desde `settings`; los colores de la consola, sugerencias, estado y telemetría HUD se actualizan en conjunto. `material_you` toma los colores del sistema al aplicarlo con `theme -preset material_you` (Android 12+).

---

## Qué puedes hacer

- **Usar Android desde una interfaz de terminal:** abrir aplicaciones, buscar contenido y ejecutar comandos con sugerencias y aliases.
- **Personalizar la pantalla:** elegir entre los temas incluidos, ajustar preferencias de interfaz y fijar tarjetas de información.
- **Cambiar de contexto de trabajo:** `workspace list` muestra los perfiles; `workspace set web_dev` activa el perfil Web Dev y `workspace set authorized_lab` activa el perfil de laboratorio autorizado. Cada perfil configura las tarjetas fijadas, incluida la telemetría y el acceso a Termux cuando corresponda.
- **Añadir widgets Android:** usar `widget add`, `widget list`, `widget move`, `widget height`, `widget remove` y `widget clear`.
- **Buscar y recuperar comandos:** usar `history list`, `history find <texto>` y `history run <número>`; la navegación arriba/abajo conserva el recorrido de la sesión.
- **Controlar música:** reproducir canciones locales o controlar sesiones multimedia con `visual music -fixed`.
- **Consultar información rápida:** fijar tarjetas como batería, sistema, notas, accesos directos, música y monitor de sistema.
- **Ampliar los comandos disponibles:** instalar BusyBox opcionalmente con `bbman -install`. La descarga verifica el archivo con SHA-256.
- **Integrar automatizaciones:** `termux run <script>` invoca comandos de Termux en segundo plano si está instalado y configurado para aceptar solicitudes externas.

---

## Requisitos y compilación

- Android mínimo: **API 24** (Android 8+).
- SDK de compilación y destino: **API 37**.
- Java: **17**.
- Gradle Wrapper: **9.4.1**; Android Gradle Plugin: **8.13.2**.

Con Android SDK y Java configurados, puedes compilar las variantes de depuración:

```powershell
.\gradlew.bat :app:assembleFdroidDebug :app:assemblePlaystoreDebug
```

Las variantes disponibles son `fdroid` y `playstore`.

## ⚠️ Nota sobre Alertas de Antivirus (Falsos Positivos)

Si al escanear el APK compilado en plataformas como **VirusTotal** o mediante antivirus comerciales (por ejemplo, K7GW) observas alertas clasificadas como **Trojan** o **Riskware**, debes saber que se trata de un **falso positivo**. 

Debido a la naturaleza de un lanzador (launcher) de consola y terminal, la aplicación requiere permisos avanzados y características de sistema que las herramientas de seguridad heurísticas suelen marcar de forma genérica:
- **Administrador de dispositivos (`BIND_DEVICE_ADMIN`)**: Utilizado exclusivamente para permitir apagar o bloquear la pantalla mediante comandos de la consola.
- **Permisos amplios del sistema**: Acceso a llamadas, contactos, SMS, cámara, ubicación y `QUERY_ALL_PACKAGES` para gestionar la interfaz de inicio y las herramientas de terminal.
- **Ejecución de procesos y comandos**: Capacidades de terminal que interactúan con comandos del sistema y con Termux.

El código fuente es 100% abierto y transparente. Estas capacidades son estrictamente funcionales para proporcionar la experiencia completa de una terminal interactiva y un lanzador de aplicaciones en Android.

## Guía

Consulta la [guía de usuario en español](docs/USER_GUIDE.md) y el archivo [COMMANDS.md](COMMANDS.md) para conocer todos los comandos y ajustes avanzados.

## Créditos

Cythernoir Launcher parte del proyecto de código abierto [T-UI Console Launcher](https://github.com/Andre1299/TUI-ConsoleLauncher), de Francesco Andreuzzi, y conserva dependencias y componentes de sus autores originales.
