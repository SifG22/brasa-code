<p align="center">
  <img src="resources/brasa-code.svg" width="120" alt="Logo de Brasa Code">
</p>

<h1 align="center">Brasa Code</h1>

<p align="center">
  <strong>El editor de código gratis, rápido y privado.</strong><br>
  Sin cuentas. Sin IA de pago. Sin rastreo. Solo tú y tu código.
</p>

<p align="center">
  <a href="https://github.com/SifG22/brasa-code/releases/latest/download/BrasaCodeSetup.exe"><img alt="Descargar para Windows" src="https://img.shields.io/badge/descargar%20para-Windows-FF6B35?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="https://github.com/SifG22/brasa-code/releases/latest"><img alt="Última versión" src="https://img.shields.io/github/v/release/SifG22/brasa-code?label=versi%C3%B3n&style=flat-square&color=FF6B35"></a>
  <img alt="Windows x64 y ARM64" src="https://img.shields.io/badge/Windows-x64%20%7C%20ARM64-1A1614?style=flat-square">
  <img alt="Precio: gratis" src="https://img.shields.io/badge/precio-gratis-4ADE80?style=flat-square">
  <img alt="Telemetría: apagada" src="https://img.shields.io/badge/telemetr%C3%ADa-apagada-4ADE80?style=flat-square">
  <a href="https://open-vsx.org"><img alt="Extensiones: Open VSX" src="https://img.shields.io/badge/extensiones-Open%20VSX-C160EF?style=flat-square"></a>
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Español</b>
</p>

<p align="center">
  <img src="docs/screenshots/es/editor-dark.png" alt="Editor de Brasa Code con el tema Brasa Dark" width="900">
</p>

<p align="center">
  <a href="#descarga">Descarga</a> ·
  <a href="#por-qué-brasa-code">Por qué Brasa Code</a> ·
  <a href="#comparación">Comparación</a> ·
  <a href="#funciones">Funciones</a> ·
  <a href="#atajos-de-teclado">Atajos</a> ·
  <a href="#preguntas-frecuentes">Preguntas</a>
</p>

---

## Descarga

1. Descarga **[BrasaCodeSetup.exe](https://github.com/SifG22/brasa-code/releases/latest/download/BrasaCodeSetup.exe)** (2 MB).
2. Ábrelo. Busca la última versión, elige la adecuada para tu PC (x64 o ARM64), comprueba que la descarga está intacta y la instala. No necesita permisos de administrador.
3. A programar.

**Se actualiza sola:** Brasa Code te avisa cuando hay una versión nueva y la instala conservando tus ajustes y extensiones. Al actualizar, una ventana te cuenta lo nuevo una sola vez. También puedes buscar actualizaciones en **Ayuda > Acerca de**, o volver a abrir `BrasaCodeSetup.exe`, que siempre instala la más reciente.

<details>
<summary>¿Prefieres el instalador completo de una versión concreta?</summary>

Todas las versiones están en [Releases](https://github.com/SifG22/brasa-code/releases):

- `BrasaCodeSetup-x64-<versión>.exe` para la mayoría de PCs (Intel y AMD).
- `BrasaCodeSetup-arm64-<versión>.exe` para PCs ARM (por ejemplo, Snapdragon). Puedes ver cuál es el tuyo en **Configuración > Sistema > Información > Tipo de sistema**.

Para comprobar una descarga, compara el resultado de este comando de PowerShell con `SHA256SUMS.txt`:

```powershell
Get-FileHash .\BrasaCodeSetup-x64-0.15.3.exe -Algorithm SHA256
```
</details>

**Requisitos:** Windows 10 u 11 de 64 bits (x64 o ARM64).

## ¿Por qué Brasa Code?

| | |
|---|---|
| 🔥 **Gratis para siempre** | Todas las funciones son gratis. No hay planes, ni pruebas, ni botón de "Pásate a Pro". |
| 🔒 **Privado por defecto** | Telemetría, experimentos, informes de errores y encuestas apagados. No se envía nada a ningún sitio salvo que tú lo pidas. |
| 🙅 **Sin cuenta** | Ni avisos para iniciar sesión ni menú de cuentas. Solo se usa GitHub cuando *tú* haces push o clonas con Git. |
| ▶️ **Ejecuta tu código en un clic** | C, C++, Python, JavaScript, Java, Go, Rust, C# y más. Si falta el compilador, Brasa te ofrece instalarlo gratis. |
| 🤖 **IA si la quieres, y la tuya** | Brasa Code no vende IA. Abre junto a tu código el asistente que ya usas (Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code o Aider) y añade autocompletado con un modelo que se ejecuta en tu PC, gratis y sin conexión. |
| 🩺 **Errores explicados** | El panel Errores te dice, en palabras claras, qué significa cada error y cómo arreglarlo. Sin IA y sin cuenta. |
| ⚡ **Te ahorra horas** | Guardado automático, arreglos y formato al guardar, imports ordenados, renombrado de etiquetas pareadas y corrector ortográfico, listos desde el principio. |
| 🏠 **Como en casa** | Importa tus ajustes, atajos, snippets y extensiones de VS Code o Cursor en un clic. |
| 🎨 **A tu gusto** | 15 temas, tu propia imagen de fondo, pestañas en píldora o unidas, iconos pixel y Brasita, la mascota que vive en la ventana. Todo se puede cambiar o apagar. |
| 🪶 **Ligero cuando hace falta** | El Modo ligero usa menos CPU y memoria, ideal para portátiles con batería y equipos antiguos. |
| 🧩 **Miles de extensiones** | Miles de extensiones gratis de [Open VSX](https://open-vsx.org). |
| 🌍 **8 idiomas** | Toda la interfaz en Español, English, Français, Deutsch, Português (Brasil), 简体中文, 日本語 y Русский. |

## Comparación

|  | **Brasa Code** | VS Code | Cursor | Devin Desktop<br><sub>(antes Windsurf)</sub> |
|---|:---:|:---:|:---:|:---:|
| Precio | **Gratis, todo** | Editor gratis; Copilot tiene un plan gratis limitado y planes de pago | Plan gratis limitado; Pro desde 20 $/mes | Plan gratis limitado; Pro desde 20 $/mes |
| Funciona sin cuenta | ✅ | ✅ (Copilot necesita cuenta de GitHub) | El editor sí; la IA pide cuenta | El editor sí; la IA pide cuenta |
| Telemetría apagada de serie | ✅ | ❌ | Modo privacidad opcional | Configurable |
| Ejecutar código en un clic, con el compilador instalado por ti | ✅ | Con extensiones | Con extensiones | Con extensiones |
| Errores explicados en palabras claras, sin IA | ✅ | ❌ | ❌ | ❌ |
| Importar de VS Code **y** Cursor en un clic | ✅ | ❌ | Desde VS Code | Desde VS Code y Cursor |
| Asistente de IA | El que tú ya usas, junto al código; autocompletado local gratis | ✅ Copilot | ✅ Propio | ✅ Propio |
| Extensiones | Open VSX | Visual Studio Marketplace | Open VSX | Open VSX |

Brasa Code es para quien quiere un editor rápido, limpio y privado, sin suscripciones, y usar la IA que ya tiene en vez de pagar otra. Si prefieres una IA propia del editor incluida en una suscripción, Cursor y Devin Desktop están pensados para eso.

<sub>Precios y planes a octubre de 2026. Consulta la web de cada producto para ver los datos más recientes.</sub>

## Funciones

### Un primer arranque que se adapta a ti

La primera vez que abres Brasa Code, una configuración corta te pregunta qué quieres hacer, tu idioma, tu estilo, de qué editor vienes y qué vas a crear. Después instala las herramientas gratis adecuadas: clangd para C/C++, las herramientas de Astro, Ruff para Python y más.

<p align="center">
  <img src="docs/screenshots/es/onboarding.png" alt="Configuración inicial de Brasa Code" width="900">
</p>

### Ejecuta tu código

Pulsa el botón ▶ de arriba a la derecha, o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd>. Brasa compila si hace falta y ejecuta el programa en la terminal, donde puedes escribirle datos. Al terminar ves el código de salida y cuánto tardó.

- **Lenguajes:** C, C++, Python, JavaScript, TypeScript, Java, Go, Rust, C#, PHP, Ruby, Lua, Perl, R, Dart, PowerShell, Batch y Shell.
- **Programas de varios archivos:** en C y C++ se compilan juntos los archivos de la misma carpeta, y solo se vuelve a compilar lo que ha cambiado.
- **¿Falta el compilador?** Brasa lo detecta, lo instala gratis y ejecuta tu archivo en cuanto termina, sin tener que volver a pulsar. Funciona también en PCs sin winget.
- **Tu proyecto se ejecuta igual en todas partes:** clic derecho en un archivo → "Usar como archivo principal al ejecutar". Desde entonces ▶ lo ejecuta aunque tengas otro abierto, con tus argumentos y tu archivo de entrada. Se guarda en `.bscode/run.json`, dentro del proyecto.
- **Páginas web en vivo:** pulsa ▶ en un archivo HTML y la página se abre junto al código y se recarga con cada cambio. Si arrancas un servidor como `npm run dev` en un terminal, Brasa te ofrece abrirlo al lado.
- **Tú eliges la ventana:** en la terminal integrada o en su propia ventana de consola (Ajustes de Brasa).

### El panel Errores

Todos los problemas del proyecto, agrupados por archivo, con filtros, una explicación en palabras claras de qué pasa y cómo arreglarlo, y botones para el arreglo rápido, ir a la línea o buscar el error en internet. Se puede abrir solo cuando ejecutas código con errores.

### IA, la que tú elijas

Brasa Code no tiene IA propia ni vende ninguna: usa el asistente que instales tú, y nada es obligatorio.

- **Tu asistente, junto al código:** <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> abre Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code o Aider al lado de tu archivo. Si no tienes ninguno, Brasa te ayuda a instalarlo.
- **Acciones de IA:** <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd> y eliges: explicármelo, buscar fallos, añadir comentarios, escribir pruebas, mejorar o añadir algo. Sin tener que saber qué pedir.
- **Enséñame o hazlo tú:** tú decides si el asistente te lo explica y el código lo escribes tú, o si lo escribe él.
- **Puntos de control:** Brasa guarda el proyecto antes de cada petición al asistente. Con <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Z</kbd> ves qué ha cambiado y vuelves atrás en un clic, sin saber Git.
- **¿Tu programa ha fallado?** Un clic le manda el error a tu asistente para que te lo explique.
- **Proyecto nuevo a partir de una idea:** describe lo que quieres y tu asistente lo construye en una carpeta nueva. O empieza con un proyecto pequeño de web, Python, JavaScript o C++.
- **Autocompletado con IA local:** sugerencias en gris mientras escribes, con un modelo que se ejecuta en tu PC con Ollama. Gratis, privado y sin conexión.

### Brasita y una ventana con carácter

Brasita, la llamita de Brasa Code, vive en la barra de título y en el editor vacío: parpadea, se alegra cuando tu programa funciona, se preocupa si falla y se echa la siesta cuando no estás. Debajo, tu racha de días seguidos programando, que se cuenta solo en tu equipo. Nunca tapa nada y se puede apagar.

El editor y el panel son tarjetas con aire, las pestañas van en píldora y los iconos están dibujados en pixel art. En **Ajustes de Brasa → Apariencia** eliges diseño compacto o con aire, pestañas en píldora o unidas, dónde van los iconos de la barra lateral e iconos pixel o clásicos.

Sin carpeta abierta, la ventana te ofrece abrir una carpeta, clonar un repositorio, abrir un archivo o empezar un proyecto nuevo, con tus proyectos recientes a un clic.

### Ajustes de Brasa

Todo lo importante en un solo sitio, sin sección de cuenta y sin nada que comprar. Ábrelo con <kbd>Ctrl</kbd>+<kbd>Mayús</kbd>+<kbd>J</kbd> o con la llama de la barra de estado.

<p align="center">
  <img src="docs/screenshots/es/settings.png" alt="Ajustes de Brasa" width="900">
</p>

### Bonito de día y de noche

Quince temas de Brasa (Oscuro, Claro, Ceniza, Medianoche, Carbón, Bosque, Ciruela, Arena, Niebla, Océano, Aurora, Neón, Glaciar, Sakura y Matcha) con sus propios colores de sintaxis, más los iconos de archivo Material. Los diálogos y las notificaciones también siguen tu tema.

- **Tu imagen de fondo:** añade tus imágenes en Ajustes de Brasa → Apariencia → Fondo de la ventana y elige cuál se ve a través de la ventana. Brasa guarda una copia de cada una, así que puedes tener varias, cambiar entre ellas y ajustar cuánto se ve.
- **Logos de antes y de ahora:** elige qué versión de cada logo ves junto a tus archivos (Docker, Android, Angular, CSS, Go, Kotlin, PHP y más).

<table>
  <tr>
    <td><img src="docs/screenshots/es/editor-dark.png" alt="Brasa Dark"></td>
    <td><img src="docs/screenshots/es/editor-light.png" alt="Brasa Light"></td>
  </tr>
  <tr>
    <td align="center">Brasa Dark</td>
    <td align="center">Brasa Light</td>
  </tr>
</table>

### Ahorradores de tiempo incluidos

| Función | Qué hace |
|---|---|
| Guardado automático | Los archivos se guardan mientras escribes. |
| Arreglar y formatear al guardar | Pasa tu formateador, aplica arreglos seguros del linter y ordena los imports. |
| Renombrar etiquetas pareadas | Al editar `<div>` también cambia `</div>`. |
| Actualizar imports al mover | Al mover o renombrar un archivo se actualizan todos los imports. |
| Corrector ortográfico | Detecta faltas en código, comentarios y Markdown, en inglés y en tu idioma. |
| Desplazamiento fijo | La función y la clase actuales siguen visibles mientras te desplazas. |
| Soporte de lenguajes inteligente | Abre un archivo `.astro`, `.vue`, `.svelte`, `.mdx`, `.toml` o `.prisma` y Brasa te ofrece la extensión gratis adecuada en un clic. |

Todas se pueden activar o desactivar en **Ajustes de Brasa**.

### Rápido también en equipos modestos

- **Modo ligero:** usa menos CPU y memoria. Quita animaciones, minimapa y trabajo en segundo plano, y deja abiertos solo los últimos editores.
- **Tres modos de autocompletado:** Aprender (escribes tú cada carácter y las sugerencias solo salen si las pides), Equilibrado y Rápido.
- **Qué está usando recursos:** la memoria y la CPU de cada proceso de Brasa Code, a un clic desde Ajustes de Brasa.

## Atajos de teclado

| Atajo | Acción |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd> | Ejecutar el archivo actual |
| <kbd>Ctrl</kbd>+<kbd>Mayús</kbd>+<kbd>J</kbd> | Ajustes de Brasa |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> | Abrir tu asistente de IA |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd> | Acciones de IA |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Z</kbd> | Puntos de control: ver cambios y volver atrás |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Mayús</kbd>+<kbd>N</kbd> | Proyecto nuevo |
| <kbd>Ctrl</kbd>+<kbd>P</kbd> | Ir a un archivo |
| <kbd>Ctrl</kbd>+<kbd>Mayús</kbd>+<kbd>P</kbd> | Paleta de comandos |
| <kbd>Ctrl</kbd>+<kbd>Ñ</kbd> | Terminal (teclado español) |
| <kbd>Ctrl</kbd>+<kbd>B</kbd> | Mostrar u ocultar la barra lateral |
| <kbd>F12</kbd> | Ir a la definición |
| <kbd>F2</kbd> | Renombrar en todo el proyecto |
| <kbd>Alt</kbd>+<kbd>Clic</kbd> | Añadir un cursor |

¿Vienes de otro editor? Elige su distribución de atajos (Sublime Text, IntelliJ, Vim, Eclipse o Notepad++) en la configuración inicial.

## Preguntas frecuentes

<details>
<summary><b>Windows dice "Windows protegió su PC". ¿Es seguro?</b></summary>

El instalador aún no está firmado digitalmente, así que SmartScreen muestra ese aviso con las descargas nuevas. Pulsa **Más información** y después **Ejecutar de todas formas**. El instalador solo descarga de las releases de este repositorio y comprueba el SHA256 de cada archivo antes de instalarlo.
</details>

<details>
<summary><b>¿De verdad es gratis? ¿Dónde está el truco?</b></summary>

No lo hay. Todas las funciones son gratis, sin cuenta y sin anuncios.
</details>

<details>
<summary><b>¿Brasa Code envía datos?</b></summary>

La telemetría, los informes de errores, los experimentos y las encuestas están apagados. Brasa Code solo se conecta para buscar actualizaciones y cuando tú pides algo: instalar una extensión de Open VSX, descargar un compilador o usar Git con tu propio remoto. Si usas un asistente de IA, es ese asistente el que habla con su servicio; el autocompletado local no sale de tu equipo.
</details>

<details>
<summary><b>¿Puedo usar IA?</b></summary>

Sí, si quieres. Brasa Code no tiene IA propia ni vende ninguna: abre junto al código el asistente que ya uses (Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code o Aider) y ofrece autocompletado con un modelo local gratis. También puedes instalar cualquier extensión de IA de Open VSX. Si no quieres IA, no verás nada de ella.
</details>

<details>
<summary><b>¿Funcionan mis extensiones de VS Code?</b></summary>

La mayoría, sí. Brasa Code usa [Open VSX](https://open-vsx.org), donde están las extensiones populares de cada lenguaje. La configuración inicial puede importar las que ya usas en VS Code o Cursor.
</details>

<details>
<summary><b>¿Cómo lo desinstalo?</b></summary>

Desde **Configuración > Aplicaciones > Aplicaciones instaladas** de Windows, como cualquier otra aplicación.
</details>

## Sugerencias y errores

¿Has encontrado un error o tienes una idea? [Abre un issue](https://github.com/SifG22/brasa-code/issues/new) o escribe a [support@sifg.net](mailto:support@sifg.net). Lo que cambia en cada versión está en [Releases](https://github.com/SifG22/brasa-code/releases).

## Acerca de

Brasa Code lo hace [SifG22](https://github.com/SifG22). Es gratis; su código fuente no es público.

Brasa Code incluye componentes de código abierto. Sus licencias y avisos van incluidos con la aplicación.

Brasa Code es un proyecto independiente y no está afiliado ni respaldado por Microsoft, Anysphere ni Cognition. "Visual Studio Code" y "VS Code" son marcas de Microsoft. "Cursor" es una marca de Anysphere. "Devin" y "Windsurf" son marcas de Cognition.

<p align="center">Hecho con 🔥 por <a href="https://github.com/SifG22">SifG22</a> · <a href="https://sifg.net">sifg.net</a></p>
