## Martín Senderowicz — herramientas de post-producción

Montajista y coordinador de post-producción (Argentina). Acá están las herramientas que armé para mi trabajo de edición: plugins, scripts y apps para **Premiere Pro**, **DaVinci Resolve** y **Avid Media Composer**. Son de uso libre: entrá a cada una para ver qué hace, cómo se instala y para bajarla lista para usar (carpeta `descargas/`).

---

### 🟣 Premiere Pro

| Herramienta | Qué hace |
|---|---|
| [**ReconformMC**](https://github.com/martinsender86/premiere-reconform-mc) | Reconforma una edición para que use Multicamera Source Sequences o merged clips en lugar de los master clips sueltos. Plugin `.ccx`. |
| [**Multicam desde Sincro**](https://github.com/martinsender86/premiere-multicam-desde-sincro) | Arma una multicam por cada grupo de una secuencia de sincro, en una copia del proyecto. |
| [**Desgrabador**](https://github.com/martinsender86/premiere-desgrabador) | Exporta las transcripciones de Premiere y arma un Word por entrevista, con TC y entrevistado / entrevistador. |

### 🔵 DaVinci Resolve

| Herramienta | Qué hace |
|---|---|
| [**Scripts para Resolve**](https://github.com/martinsender86/resolve-scripts) | Reporte de FPS, timelines por FPS con ALE, render clip por clip, render por carpeta del Media Pool, listado de clips con markers y cruce con carpetas MXF de Avid. |

### 🟢 Avid Media Composer

| Herramienta | Qué hace |
|---|---|
| [**Subsecuencias Avid**](https://github.com/martinsender86/avid-subsecuencias) | Crea una subsecuencia por cada corte de una secuencia y las convierte en subclips (como AutoSync). App para Windows y Mac. |
| [**ScriptSync casero**](https://github.com/martinsender86/avid-scriptsync-casero) | Convierte desgrabaciones en Scripts de Avid enlazados a los subclips, con una marca por párrafo. |
| [**MXF Folder**](https://github.com/martinsender86/avid-mxf-folder) | Escribe en una columna del bin en qué carpeta MXF está la media de cada clip, y renombra bins. |
| [**Copiar Otros FPS**](https://github.com/martinsender86/avid-copiar-otros-fps) | Copia los clips que no tienen el FPS del proyecto a bins nuevos, uno por FPS. |
| [**Copiar Entrevistas**](https://github.com/martinsender86/avid-copiar-entrevistas) | Copia las entrevistas de un FPS a un bin de otro proyecto (23.98 / 25). |
| [**Renombrar MXF Folders**](https://github.com/martinsender86/avid-renombrar-mxf-folders) | Numera carpetas de media para Avid y después les devuelve el nombre original, normalizado. |

### 🛠️ Utilitarios

| Herramienta | Qué hace |
|---|---|
| [**MonoPoly**](https://github.com/martinsender86/monopoly) | Une WAV mono en un poly, separa polys en monos y edita la metadata de sonido de rodaje, sin tocar el audio. Reemplazo del viejo Wave Agent. |
