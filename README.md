<p align="center"><img src="preview.gif" width="120" alt="Janus"></p>

<h1 align="center">Janus</h1>
<p align="center">Two faces, two projects · Premiere Pro and After Effects side by side</p>

<p align="center"><a href="https://github.com/1blindspot/janus-releases/releases/latest/download/JanusSetup.exe"><b>⬇ Download Janus for Windows</b></a><br>
<sub><a href="https://github.com/1blindspot/janus-releases/releases/latest">All versions and release notes</a> · <a href="#español">Español</a></sub></p>

---

Premiere Pro and After Effects normally let you open one window per version. **Janus** opens up to **4 Premiere Pro and 4 After Effects** windows at the same time, each with its own project.

- **Drag and drop** a `.prproj` or `.aep` onto Janus: it opens in the first free window (or drop it on a row to choose).
- **Open with Janus** when you right-click a project in Explorer (an entry in your user's registry; turn it off in *Settings → Files*).
- **Guided tutorial** the first time, and again whenever you want from the **?** button.
- **Recent projects** from Premiere, After Effects and Janus in one list, colour-coded, with search.
- **Status at a glance**: what each window has open, unsaved changes, and blocking dialogs (with a button to accept them).
- **Themes** (Midnight, Graphite, Ocean, Daylight), **English and Spanish**, and an animated logo.
- **Updates itself**: Janus tells you when there is a new version (or press *Check for updates*), downloads the new version, checks its SHA-256 and installs it.
- Light: about 25 MB of RAM.

### Bonus: several projects at once with Atom

If you use **Atom** inside Premiere Pro or After Effects, each window can work with its own chat on its own project:

- **One chat per window**: a chat in one Premiere and a different one in another. The same in After Effects.
- **Each window keeps its own agent and model**: Claude in one and ChatGPT in another, at the same time. Without Janus, choosing another agent in one window changes it in all of them and stops the chat that was running.
- **A fixed address per window** for Claude Code and other MCP clients (*Settings → Atom and Claude Code*).

Atom is a separate product and isn't included. Without it, Janus works just the same and shows none of this.

### Requirements

- Windows 10 or 11, 64-bit.
- Adobe Premiere Pro and/or After Effects installed (made and tested with the 2026 versions; Janus finds the newest one you have).
- Enough GPU memory: every window uses its own. Open only what your PC can handle.

### Install

1. Download **JanusSetup.exe** and run it. It installs for your user only (`%LOCALAPPDATA%\Programs\Janus`), no admin rights needed.
2. The installer isn't code-signed, so Windows may show **"Windows protected your PC"**: click **More info → Run anyway**.
3. Uninstall from *Settings → Apps → Installed apps → Janus*.

### Good to know

- **Second Premiere and "Premiere quit unexpectedly while a project was open"**: Premiere keeps one shared list of open projects, so a second window sees the first one's project and thinks it crashed. Close that message with **×**. Don't click **Reopen**: it would open the other window's project a second time.
- Never open the **same project** in two windows at once.
- **Dynamic Link works with several After Effects open**: Premiere shows each composition from the window that has its project, unsaved changes included. The exception is **Edit Original**: Adobe usually sends it to the After Effects that started first, where it replaces the open project. Go to the right window from Janus instead. If it happens, Janus tells you and can bring your project back.
- How it works: Premiere refuses a second copy while its "already running" lock exists, so Janus releases that lock in the running Premiere just before starting another one. After Effects starts with its own `-m` (multiple instances) option plus a tiny startup script (`janus_startup_stub.jsx` in your After Effects *Scripts\Startup* folder) that only acts when Janus started that window, to open your project.
- **Atom**: Janus doesn't modify it. While two or more windows of an app are open, it keeps each window's agent and model apart in Atom's settings file (a copy is saved first). It works while Janus is open. Your instructions, keys and chat history are still shared by all windows. Keep Atom's *MCP Mode* off.
- Each window gets its own temporary folder, so their caches don't collide.
- **CPU temperature** (optional): Windows doesn't report it, so *Settings → CPU temperature → Turn on* installs Janus Sensor, a small helper built on [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) and the [PawnIO](https://pawnio.eu) driver (both free and open source). Windows asks for administrator permission once; after that it opens and closes with Janus (about 18 MB of RAM). *Turn off* removes it.

<sub>Janus is not affiliated with Adobe. Premiere Pro and After Effects are trademarks of Adobe Inc. Nor is it affiliated with Atom, Anthropic or OpenAI.</sub>

---

## Español

<p><a href="https://github.com/1blindspot/janus-releases/releases/latest/download/JanusSetup.exe"><b>⬇ Descargar Janus para Windows</b></a></p>

Premiere Pro y After Effects normalmente solo dejan abrir una ventana por versión. **Janus** abre hasta **4 Premiere Pro y 4 After Effects** a la vez, cada uno con su proyecto.

- **Arrastrar y soltar** un `.prproj` o `.aep` sobre Janus: se abre en la primera ventana libre (o suéltalo sobre una fila para elegirla).
- **Abrir con Janus** al hacer clic derecho en un proyecto en el Explorador (una entrada en el registro de tu usuario; se desactiva en *Ajustes → Archivos*).
- **Tutorial guiado** la primera vez, y cuando quieras repetirlo con el botón **?**.
- **Proyectos recientes** de Premiere, After Effects y Janus en una sola lista, por colores y con buscador.
- **Estado de un vistazo**: qué tiene abierto cada ventana, cambios sin guardar y diálogos que la bloquean (con un botón para aceptarlos).
- **Temas** (Medianoche, Grafito, Océano, Día), **inglés y español** y logo animado.
- **Se actualiza solo**: Janus te avisa cuando hay una versión nueva (o pulsa *Buscar actualizaciones*), descarga la versión nueva, comprueba su SHA-256 y la instala.
- Ligero: unos 25 MB de RAM.

### Bonus: varios proyectos a la vez con Atom

Si usas **Atom** dentro de Premiere Pro o After Effects, cada ventana puede trabajar con su propio chat en su propio proyecto:

- **Un chat por ventana**: uno en un Premiere y otro distinto en otro Premiere. Igual en After Effects.
- **Cada ventana conserva su agente y su modelo**: Claude en una y ChatGPT en otra, a la vez. Sin Janus, elegir otro agente en una ventana lo cambia en todas y detiene el chat que estaba en marcha.
- **Una dirección fija por ventana** para Claude Code y otros clientes MCP (*Ajustes → Atom y Claude Code*).

Atom es un producto aparte y no viene incluido. Sin él, Janus funciona igual y no muestra nada de esto.

### Requisitos

- Windows 10 u 11 de 64 bits.
- Adobe Premiere Pro y/o After Effects instalados (hecho y probado con las versiones 2026; Janus usa la más reciente que tengas).
- Memoria de GPU suficiente: cada ventana usa la suya. Abre solo las que tu PC aguante.

### Instalar

1. Descarga **JanusSetup.exe** y ábrelo. Se instala solo para tu usuario (`%LOCALAPPDATA%\Programs\Janus`), sin permisos de administrador.
2. El instalador no tiene firma digital, así que Windows puede mostrar **«Windows protegió tu PC»**: pulsa **Más información → Ejecutar de todas formas**.
3. Para desinstalar: *Configuración → Aplicaciones → Aplicaciones instaladas → Janus*.

### Conviene saber

- **Segundo Premiere y «Premiere quit unexpectedly while a project was open»**: Premiere guarda una sola lista compartida de proyectos abiertos, así que la segunda ventana ve el proyecto de la primera y cree que se cerró mal. Cierra ese aviso con la **×**. No pulses **Reopen**: abriría otra vez el proyecto de la otra ventana.
- Nunca abras el **mismo proyecto** en dos ventanas a la vez.
- **Dynamic Link funciona con varios After Effects abiertos**: Premiere muestra cada composición desde la ventana que tiene su proyecto, incluidos los cambios sin guardar. La excepción es **Edit Original**: Adobe suele enviarlo al After Effects que se abrió primero, y reemplaza el proyecto que tenía. Ve mejor a la ventana correcta desde Janus. Si pasa, Janus te avisa y puede recuperar tu proyecto.
- Cómo funciona: Premiere no deja abrir una segunda copia mientras existe su bloqueo de «ya está abierto», así que Janus libera ese bloqueo en el Premiere abierto justo antes de arrancar otro. After Effects arranca con su propia opción `-m` (varias instancias) y un script de inicio mínimo (`janus_startup_stub.jsx` en la carpeta *Scripts\Startup* de After Effects) que solo actúa cuando la ventana la abrió Janus, para abrir tu proyecto.
- **Atom**: Janus no lo modifica. Con dos o más ventanas de una app abiertas, mantiene separados el agente y el modelo de cada una en el archivo de ajustes de Atom (antes guarda una copia). Funciona mientras Janus está abierto. Tus instrucciones, claves e historial de chats siguen siendo comunes. Deja apagado el *MCP Mode* de Atom.
- Cada ventana tiene su propia carpeta temporal, así sus cachés no chocan.
- **Temperatura de la CPU** (opcional): Windows no la da, así que *Ajustes → Temperatura de la CPU → Activar* instala Janus Sensor, un pequeño ayudante hecho con [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) y el driver [PawnIO](https://pawnio.eu) (gratuitos y de código abierto). Windows pide permiso de administrador una vez; después se abre y se cierra con Janus (unos 18 MB de RAM). *Desactivar* lo quita.

<sub>Janus no está afiliado a Adobe. Premiere Pro y After Effects son marcas de Adobe Inc. Tampoco está afiliado a Atom, Anthropic ni OpenAI.</sub>
