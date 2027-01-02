<p align="center"><img src="preview.gif" width="120" alt="Janus"></p>

<h1 align="center">Janus</h1>
<p align="center">Two faces, two projects · Premiere Pro and After Effects side by side</p>

<p align="center"><a href="https://github.com/1blindspot/janus-releases/releases/latest/download/JanusSetup.exe"><b>⬇ Download Janus for Windows</b></a><br>
<b>Paid app: the installer needs a license key.</b> One-time payment of $29 · One PC · <a href="#buy">How to buy</a><br>
<sub><a href="https://github.com/1blindspot/janus-releases/releases/latest">All versions and release notes</a> · <a href="#español">Español</a></sub></p>

---

Premiere Pro and After Effects normally let you open one window per version. **Janus** opens up to **4 Premiere Pro and 4 After Effects** windows at the same time, each with its own project.

**Janus is an independent app. It isn't affiliated with Adobe or with Atom.**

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
- **Each window keeps its own agent, model and effort**: Claude in one and ChatGPT in another, at the same time, and the same ones when you open that window again. Without Janus, choosing another agent in one window changes it in all of them and stops the chat that was running.
- **A fixed address per window** for Claude Code and other MCP clients (*Settings → Atom and Claude Code*).

Atom is a separate product and isn't included. Without it, Janus works just the same and shows none of this.

### Buy

**Janus is a paid app.** You can download the installer, but Janus doesn't open projects until you activate it with a key.

- **$29, one single payment.** No subscription and no trial.
- **One license works on one PC.** If you change PCs you get a new key at no cost, and the old PC stops working.

1. Install Janus and open it. Copy the **device code** it shows (`JNS-…`).
2. Pay by **PayPal** or **USDT/USDC on Binance** and send the code: write to **alyquinterocg@gmail.com** (the *Buy Janus* button prepares the email).
3. You receive your key by email once the payment has been checked by hand. Paste it in Janus and click **Activate**.

The key is checked on your own PC. Janus needs internet for the first activation and then at least once every 14 days, to read a list of cancelled license numbers. Your device code is a shortened hash: it doesn't reveal anything about your PC.

### Terms

- **One license, one PC.** It is a single payment and it doesn't expire.
- **Changing PC.** You get a new key at no cost: *Settings → License → Move to another PC*. The old PC stops working.
- **Refund.** If Janus can't be installed or activated on your PC and we can't solve it together, I refund the full price. Write within 14 days of receiving your key. PayPal payments go back through PayPal. For USDT or USDC, I send the same amount in the same currency to the address you confirm by email, not counting network fees. That license is then cancelled.
- **Support.** By email, in English or Spanish. Janus is made by one person, so there is no guaranteed reply time.
- **Adobe updates.** Janus depends on how Premiere Pro and After Effects work inside. An Adobe update can break something until there is a new version of Janus, and I can't promise a date. Before a big Adobe update, check here first if you depend on Janus.
- **Independent product.** Janus isn't made, sponsored or approved by Adobe or by Atom. You need your own Adobe license.

These terms don't take away any right that the law of your country gives you.

### Requirements

- Windows 10 or 11, 64-bit.
- Adobe Premiere Pro and/or After Effects installed (made and tested with the 2026 versions; Janus finds the newest one you have).
- Enough GPU memory: every window uses its own. Open only what your PC can handle.

### Install

1. Download **JanusSetup.exe** and run it. It installs for your user only (`%LOCALAPPDATA%\Programs\Janus`), no admin rights needed.
2. The installer isn't code-signed yet, so Windows may warn you or block it: see [If Windows warns you](#if-windows-warns-you).
3. Paste your license key when Janus opens ([how to buy](#buy)).
4. Uninstall from *Settings → Apps → Installed apps → Janus*.

### If Windows warns you

Janus isn't digitally signed yet, so Windows can't show who made it. Download it only from this page. **Install Janus before you pay**, so you know that it runs on your PC.

- **"Windows protected your PC" (SmartScreen).** It appears with programs that few people have downloaded. Click **More info**, check that the app is `JanusSetup.exe` (or `JanusSetup-` and the version), and then **Run anyway**. "Unknown publisher" is expected. If you downloaded it somewhere else, don't run it.
- **Smart App Control blocks Janus (Windows 11).** This protection has no "Run anyway", and Windows can't make an exception for a single app. If it appears, Janus can't be installed on that PC for now. **Don't turn off Smart App Control or any other Windows protection to install Janus.** Write to alyquinterocg@gmail.com and I'll tell you when there is a signed version.
- **To check the file**: each version has a `.sha256` file next to its installer in [Releases](https://github.com/1blindspot/janus-releases/releases/latest). In PowerShell, `Get-FileHash .\JanusSetup.exe` must give the same code.

### Good to know

- **Second Premiere and "Premiere quit unexpectedly while a project was open"**: Premiere keeps one shared list of open projects, so a second window sees the first one's project and thinks it crashed. Close that message with **×**. Don't click **Reopen**: it would open the other window's project a second time.
- Never open the **same project** in two windows at once.
- **Is Janus open?** Its icon is next to the clock (behind the **^** arrow until you drag it out). The window's **X** closes Janus completely; your Premiere and After Effects windows stay open.
- **Open Janus when Windows starts**: *Settings → When the PC starts* (off until you turn it on).
- **Dynamic Link works with several After Effects open**: Premiere shows each composition from the window that has its project, unsaved changes included. If that project isn't open, Adobe loads it by itself in the background; with a large one, the comps look offline until it finishes. If Janus says **«N graphics saved as offline»**, the project was saved with a fault of earlier versions: updating doesn't repair it. Use ⋯ → *Create a repaired copy*: Janus makes «Name (repaired).prproj» beside it and never changes the original. Or, in Premiere, select those comps, *Link Media* → *Locate* with the same After Effects project, and save. The exception is **Edit Original**: Adobe usually sends it to the After Effects that started first, where it replaces the open project. Go to the right window from Janus instead. If it happens, Janus tells you and can bring your project back.
- How it works: Premiere refuses a second copy while its "already running" lock exists, so Janus releases that lock in the running Premiere just before starting another one. After Effects starts with its own `-m` (multiple instances) option plus a tiny startup script (`janus_startup_stub.jsx` in your After Effects *Scripts\Startup* folder) that only acts when Janus started that window, to open your project.
- **Atom**: Janus doesn't modify it. It keeps each window's agent, model and effort apart in Atom's settings file (a copy is saved first). It works while Janus is open. Your instructions, keys and chat history are still shared by all windows. Keep Atom's *MCP Mode* off.
- Each window gets its own temporary folder, so their caches don't collide. Janus deletes the audio previews left there by closed windows once nobody has touched them for a week; Adobe makes them again if it needs them.
- **CPU temperature** (optional): Windows doesn't report it, so *Settings → CPU temperature → Turn on* installs Janus Sensor, a small helper built on [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) and the [PawnIO](https://pawnio.eu) driver (both free and open source). Windows asks for administrator permission once; after that it opens and closes with Janus (about 18 MB of RAM). *Turn off* removes it.

<sub>Janus is not affiliated with Adobe. Premiere Pro and After Effects are trademarks of Adobe Inc. Nor is it affiliated with Atom, Anthropic or OpenAI.</sub>

---

## Español

<p><a href="https://github.com/1blindspot/janus-releases/releases/latest/download/JanusSetup.exe"><b>⬇ Descargar Janus para Windows</b></a><br>
<b>App de pago: el instalador necesita una clave de licencia.</b> Un solo pago de $29 · Un PC · <a href="#comprar">Cómo comprar</a></p>

Premiere Pro y After Effects normalmente solo dejan abrir una ventana por versión. **Janus** abre hasta **4 Premiere Pro y 4 After Effects** a la vez, cada uno con su proyecto.

**Janus es una app independiente. No está afiliada a Adobe ni a Atom.**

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
- **Cada ventana conserva su agente, su modelo y su esfuerzo**: Claude en una y ChatGPT en otra, a la vez, y los mismos al volver a abrir esa ventana. Sin Janus, elegir otro agente en una ventana lo cambia en todas y detiene el chat que estaba en marcha.
- **Una dirección fija por ventana** para Claude Code y otros clientes MCP (*Ajustes → Atom y Claude Code*).

Atom es un producto aparte y no viene incluido. Sin él, Janus funciona igual y no muestra nada de esto.

### Comprar

**Janus es una app de pago.** Puedes descargar el instalador, pero Janus no abre proyectos hasta que lo actives con una clave.

- **$29, un solo pago.** Sin suscripción ni periodo de prueba.
- **Una licencia sirve para un PC.** Si cambias de PC recibes una clave nueva sin coste, y el anterior deja de funcionar.

1. Instala Janus y ábrelo. Copia el **código de dispositivo** que muestra (`JNS-…`).
2. Paga por **PayPal** o con **USDT/USDC en Binance** y envía el código: escribe a **alyquinterocg@gmail.com** (el botón *Comprar Janus* prepara el correo).
3. Recibes tu clave por correo cuando se comprueba el pago a mano. Pégala en Janus y pulsa **Activar**.

La clave se comprueba en tu propio PC. Janus necesita internet para la primera activación y después al menos una vez cada 14 días, para leer una lista de números de licencia cancelados. Tu código de dispositivo es un resumen cifrado y acortado: no revela nada de tu PC.

### Condiciones

- **Una licencia, un PC.** Es un solo pago y no caduca.
- **Cambio de PC.** Recibes una clave nueva sin coste: *Ajustes → Licencia → Cambiar a otro PC*. El PC anterior deja de funcionar.
- **Reembolso.** Si Janus no se puede instalar o activar en tu PC y no logramos resolverlo juntos, te devuelvo el precio completo. Escríbeme en los 14 días siguientes a recibir tu clave. Los pagos de PayPal se devuelven por PayPal. En USDT o USDC, te envío la misma cantidad en la misma moneda a la dirección que confirmes por correo, sin contar las comisiones de red. Después, esa licencia se cancela.
- **Soporte.** Por correo, en español o inglés. Janus lo hace una sola persona, así que no hay un plazo de respuesta garantizado.
- **Actualizaciones de Adobe.** Janus depende de cómo funcionan por dentro Premiere Pro y After Effects. Una actualización de Adobe puede estropear algo hasta que haya una versión nueva de Janus, y no puedo prometer una fecha. Si dependes de Janus, mira aquí antes de una actualización grande de Adobe.
- **Producto independiente.** Adobe y Atom no han hecho, patrocinado ni aprobado Janus. Necesitas tu propia licencia de Adobe.

Estas condiciones no te quitan ningún derecho que te dé la ley de tu país.

### Requisitos

- Windows 10 u 11 de 64 bits.
- Adobe Premiere Pro y/o After Effects instalados (hecho y probado con las versiones 2026; Janus usa la más reciente que tengas).
- Memoria de GPU suficiente: cada ventana usa la suya. Abre solo las que tu PC aguante.

### Instalar

1. Descarga **JanusSetup.exe** y ábrelo. Se instala solo para tu usuario (`%LOCALAPPDATA%\Programs\Janus`), sin permisos de administrador.
2. El instalador todavía no tiene firma digital, así que Windows puede avisarte o bloquearlo: mira [Si Windows te avisa](#si-windows-te-avisa).
3. Pega tu clave de licencia cuando Janus se abra ([cómo comprar](#comprar)).
4. Para desinstalar: *Configuración → Aplicaciones → Aplicaciones instaladas → Janus*.

### Si Windows te avisa

Janus todavía no tiene firma digital, así que Windows no puede mostrar quién lo hizo. Descárgalo solo desde esta página. **Instala Janus antes de pagar**: así sabes que funciona en tu PC.

- **«Windows protegió su PC» (SmartScreen).** Sale con programas que poca gente ha descargado. Pulsa **Más información**, comprueba que la aplicación es `JanusSetup.exe` (o `JanusSetup-` y la versión) y después **Ejecutar de todas formas**. Es normal que ponga «Editor desconocido». Si lo descargaste de otro sitio, no lo ejecutes.
- **El Control inteligente de aplicaciones (Smart App Control) bloquea Janus (Windows 11).** Esta protección no tiene «Ejecutar de todas formas» y Windows no permite hacer una excepción con una sola app. Si aparece, por ahora Janus no se puede instalar en ese PC. **No desactives el Control inteligente de aplicaciones ni ninguna otra protección de Windows para instalar Janus.** Escribe a alyquinterocg@gmail.com y te avisaré cuando haya una versión firmada.
- **Para comprobar el archivo**: cada versión tiene un archivo `.sha256` junto a su instalador en [Releases](https://github.com/1blindspot/janus-releases/releases/latest). En PowerShell, `Get-FileHash .\JanusSetup.exe` debe dar el mismo código.

### Conviene saber

- **Segundo Premiere y «Premiere quit unexpectedly while a project was open»**: Premiere guarda una sola lista compartida de proyectos abiertos, así que la segunda ventana ve el proyecto de la primera y cree que se cerró mal. Cierra ese aviso con la **×**. No pulses **Reopen**: abriría otra vez el proyecto de la otra ventana.
- Nunca abras el **mismo proyecto** en dos ventanas a la vez.
- **¿Está abierto Janus?** Su icono sale junto al reloj (detrás de la flecha **^** hasta que lo arrastres fuera). La **X** de la ventana cierra Janus del todo; tus ventanas de Premiere y After Effects siguen abiertas.
- **Abrir Janus al encender el PC**: *Ajustes → Al encender el PC* (apagado hasta que lo actives).
- **Dynamic Link funciona con varios After Effects abiertos**: Premiere muestra cada composición desde la ventana que tiene su proyecto, incluidos los cambios sin guardar. Si ese proyecto no está abierto, Adobe lo carga solo en segundo plano; si es grande, las composiciones salen offline hasta que termina. Si Janus dice **«N gráficos guardados como offline»**, el proyecto se guardó con un fallo de versiones anteriores: actualizar no lo repara. Usa ⋯ → *Crear copia reparada*: Janus crea «Nombre (reparado).prproj» al lado y nunca cambia el original. O, en Premiere, selecciona esas composiciones, *Link Media* → *Locate* con el mismo proyecto de After Effects, y guarda. La excepción es **Edit Original**: Adobe suele enviarlo al After Effects que se abrió primero, y reemplaza el proyecto que tenía. Ve mejor a la ventana correcta desde Janus. Si pasa, Janus te avisa y puede recuperar tu proyecto.
- Cómo funciona: Premiere no deja abrir una segunda copia mientras existe su bloqueo de «ya está abierto», así que Janus libera ese bloqueo en el Premiere abierto justo antes de arrancar otro. After Effects arranca con su propia opción `-m` (varias instancias) y un script de inicio mínimo (`janus_startup_stub.jsx` en la carpeta *Scripts\Startup* de After Effects) que solo actúa cuando la ventana la abrió Janus, para abrir tu proyecto.
- **Atom**: Janus no lo modifica. Mantiene separados el agente, el modelo y el esfuerzo de cada ventana en el archivo de ajustes de Atom (antes guarda una copia). Funciona mientras Janus está abierto. Tus instrucciones, claves e historial de chats siguen siendo comunes. Deja apagado el *MCP Mode* de Atom.
- Cada ventana tiene su propia carpeta temporal, así sus cachés no chocan. Janus borra las previsualizaciones de audio que dejan ahí las ventanas cerradas cuando nadie las ha tocado en una semana; Adobe las vuelve a crear si las necesita.
- **Temperatura de la CPU** (opcional): Windows no la da, así que *Ajustes → Temperatura de la CPU → Activar* instala Janus Sensor, un pequeño ayudante hecho con [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) y el driver [PawnIO](https://pawnio.eu) (gratuitos y de código abierto). Windows pide permiso de administrador una vez; después se abre y se cierra con Janus (unos 18 MB de RAM). *Desactivar* lo quita.

<sub>Janus no está afiliado a Adobe. Premiere Pro y After Effects son marcas de Adobe Inc. Tampoco está afiliado a Atom, Anthropic ni OpenAI.</sub>
