# 🪟 UnattendBuilder — Edición española

![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011-0A84FF?style=for-the-badge&logo=windows)
![Idioma](https://img.shields.io/badge/Idioma-Espa%C3%B1ol-DC3545?style=for-the-badge)
![Licencia](https://img.shields.io/badge/Licencia-CC%20BY--SA%204.0-2EA44F?style=for-the-badge)

<div align="center">
  <a href="https://github.com/csjdeacon/UnattendBuilder/releases/latest/download/UnattendBuilder-ES.exe">
    <img src="https://img.shields.io/badge/⬇_Descargar-UnattendBuilder--ES.exe-2EA44F?style=for-the-badge&logo=windows" alt="Descargar UnattendBuilder ES" />
  </a>
</div>

**UnattendBuilder ES** es una adaptación al español de [UnattendBuilder](https://github.com/Esam-Haraz/UnattendBuilder), basada en la **versión 1.2** de **Esam-Haraz**, para generar archivos de respuesta `autounattend.xml` válidos para **Windows 10 y Windows 11**, con integración de autoinstalación para USB **Ventoy**.

La aplicación permite configurar visualmente todas las fases de Windows Setup —idioma, cuentas, privacidad, ajustes del sistema, eliminación de software preinstalado y una nueva fase de instalación de programas— y exportar el XML listo para usar, sin tocar el registro ni el USB a mano.

![Vista general de UnattendBuilder ES](docs/Screenshot_5.jpg)

*Vista general de la edición española sobre v1.2: navegación lateral con iconos, interfaz completa en español, sin botón de idioma y con el tema Claro/Oscuro sin iconos.*

---

## ✨ Cambios respecto a la versión original de Esam-Haraz

| Área | Versión original | Edición española |
| :--- | :--- | :--- |
| **Interfaz** | Bilingüe inglés/árabe | **100 % en español**, sin textos en árabe ni en inglés |
| **Sección 1 — Región e idioma** | Idiomas y teclados internacionales | **23 variantes de español**, **22 teclados** y **21 GeoIds** hispanos |
| **Idiomas de entrada** | Lista con entradas preestablecidas | **Sección vacía por defecto**, sin entradas preestablecidas en los desplegables |
| **Sección 16 — Bloatware** | Apps preinstaladas de Windows | Se añade **Microsoft Edge** como opción extraíble, con aviso de que puede romper partes del sistema |
| **Sección 17** | No existía | **Nueva fase de instalación posterior** con 59 programas y 10 categorías |
| **Navegación (v1.2)** | Menú lateral con iconos y encabezado de sección | Se conserva la navegación lateral con iconos de v1.2, incluido el icono de la sección 17 |
| **Barra lateral y barra inferior** | Botón de idioma con globo 🌐 (v1.1) y etiquetas con emojis | Botón de idioma eliminado; **Claro/Oscuro**, **Acerca de**, **USB Ventoy** y las acciones de perfil/XML sin iconos ni emojis |
| **Acerca de** | Autor original y copyright | Autor original, fork y licencia **CC BY-SA 4.0**, sin el símbolo `©` |
| **Catálogo** | Apps básicas | Se añaden ArtCraft Launcher, FotoSimple, .NET 10, K-Lite, Java, Winhance, PC Manager, WinUtil y Optimizer |

Además, esta edición incorpora las novedades de **UnattendBuilder v1.2** (navegación lateral con iconos, encabezado de la sección activa, barra inferior de perfil y XML, y transiciones suaves), manteniendo toda la personalización en español de ediciones anteriores.

### 🌍 Sección 1: español completo

- 23 variantes: España, México, Argentina, Bolivia, Chile, Colombia, Costa Rica, Cuba, República Dominicana, Ecuador, El Salvador, Guatemala, Honduras, Nicaragua, Panamá, Paraguay, Perú, Puerto Rico, Uruguay, Venezuela, Estados Unidos, Guinea Ecuatorial y Latinoamérica.
- 22 distribuciones de teclado en español.
- 21 ubicaciones/GeoIds hispanos.
- El perfil por defecto usa `es-ES`, teclado `0c0a:0000040a`, GeoId **217** y zona horaria **Romance Standard Time**.
- Los idiomas de entrada se dejan **vacíos**: no se rellenan solos ni al cargar un perfil antiguo. El XML conserva el teclado de instalación de `windowsPE` y omite el `<InputLocale>` vacío de `oobeSystem`.

### 🧹 Sección 16: quitar Microsoft Edge

Se incorpora **Microsoft Edge** a la lista de software preinstalado que se puede eliminar. La opción incluye una advertencia clara: **quitar Edge puede romper partes del sistema**, como WebView2 o aplicaciones que dependen de él. Se genera un bloque de PowerShell específico y la eliminación solo se aplica si el usuario la marca.

### 🆕 Sección 17: instalar programas después de Windows

La nueva página **«17. Instalación de programas posteriores a la instalación»** permite seleccionar aplicaciones para que se instalen automáticamente tras el primer inicio de sesión. Incluye:

- Interruptor general para activar o desactivar toda la fase.
- Buscador y contador de programas seleccionados.
- **10 categorías** y **59 aplicaciones**.
- Instalación mediante **winget**, **Microsoft Store**, **MSI**, **EXE portable** o **script de PowerShell**.
- Generación automática del script `07-Install-Apps.ps1` dentro de `C:\Windows\Setup\Scripts`.

![Sección 17: instalación de programas](docs/Screenshot_8.jpg)

*Sección 17: cabecera, contador y catálogo de programas por categorías (vista ampliada del panel de contenido).*

| Categoría | Apps | Ejemplos |
| :--- | :---: | :--- |
| Navegadores | 5 | Chrome, Firefox, Brave, Opera, Vivaldi |
| Compresores y archivadores | 4 | 7-Zip, WinRAR, NanaZip, PeaZip |
| Personalización | 5 | PowerToys, Nilesoft Shell, AutoHotkey, TranslucentTB, Rainmeter |
| PDF y ofimática | 6 | Acrobat Reader, SumatraPDF, PDF-XChange, LibreOffice, WPS Office, ArtCraft Launcher |
| Lanzadores de juegos | 6 | Steam, Epic Games, GOG Galaxy, Ubisoft Connect, Playnite, EA App |
| Imágenes y capturas | 7 | FastStone Capture, Lightshot, Greenshot, ShareX, IrfanView, Paint.NET, FotoSimple |
| Clientes y mensajería | 7 | Discord, Telegram, Zoom, Slack, Signal, Beeper, WhatsApp |
| Reproductores multimedia | 5 | VLC, AIMP, Audacity, foobar2000, MPC-HC |
| Dependencias y entornos de ejecución | 10 | Visual C++ x64/x86, DirectX, .NET 8/10, .NET Desktop 10, WebView2, K-Lite, Java 21, Java 8 |
| Optimizadores | 4 | Winhance, Microsoft PC Manager, WinUtil, Optimizer |

### 📦 Paquetes que no están en winget

| Paquete | Origen | Forma de instalación |
| :--- | :--- | :--- |
| **ArtCraft Launcher** | GitHub `storytold/craft-launcher` | MSI silencioso con `msiexec /qn` |
| **FotoSimple** | GitHub `csjdeacon/FotoSimple` | EXE portable + acceso directo |
| **WinUtil** | GitHub `ChrisTitusTech/winutil` | Script PowerShell + acceso directo |
| **Optimizer** | GitHub `hellzerg/optimizer` | EXE + acceso directo |
| **Microsoft PC Manager** | Microsoft Store (`9PM860492SZD`) | `winget install --source msstore` |

El resto de programas usan `winget install --id … --source winget --exact --silent`.

### ⚙️ Qué hace el script `07-Install-Apps.ps1`

1. Espera unos segundos tras el inicio de sesión para dejar que Windows termine de arrancar.
2. Crea la carpeta `%ProgramData%\UnattendBuilder\Apps`.
3. Para winget y Microsoft Store ejecuta `winget install` con aceptación automática de acuerdos.
4. Para MSI, EXE y scripts consulta la **API de GitHub** para localizar el asset más reciente, lo descarga y lo instala.
5. Crea accesos directos en el escritorio público y en el menú Inicio para los programas portables.
6. Registra todo en `C:\Windows\Setup\Scripts\AutoDeploy-Unattend.log`.

### 🪟 Barra lateral, barra inferior y «Acerca de»

- Se elimina el botón del globo 🌐 que antes mostraba «Español» y no enlazaba a nada; el selector de idioma no cambia la interfaz ni activa escritura de derecha a izquierda.
- El botón de tema muestra solo **«Claro»** u **«Oscuro»**, sin iconos.
- «Acerca de» muestra el autor original, el fork y la licencia **Creative Commons CC BY-SA 4.0**, sin el símbolo `©`.
- Los botones de la barra inferior (**Restablecer valores**, **Guardar perfil**, **Vista previa XML**, **Exportar XML**) y **USB Ventoy** tampoco llevan emojis, en coherencia con el estilo de v1.2.

---

## ⬇️ Descarga

El ejecutable está publicado en la sección **Releases** del repositorio:

- **[Descargar UnattendBuilder-ES.exe](https://github.com/csjdeacon/UnattendBuilder/releases/latest/download/UnattendBuilder-ES.exe)**

| Dato | Valor |
| :--- | :--- |
| Archivo | `UnattendBuilder-ES.exe` |
| Versión | 1.2 (edición española `v1.2-es`) |
| Tamaño | 37.279.186 bytes |
| SHA-256 | `7176C245C1E770B6AA3AF750D7D2D952B41854978C668AE71ED8C19369E95DB5` |

Es portable: no requiere instalación, solo Windows 10/11 x64. Para comprobar la descarga:

```powershell
Get-FileHash .\UnattendBuilder-ES.exe -Algorithm SHA256
```

---

## 🚀 Uso

1. Ejecuta `UnattendBuilder-ES.exe` (Windows 10/11 x64, portable, sin instalación).
2. Selecciona el sistema destino: **Windows 11** o **Windows 10**.
3. Recorre las secciones 1–16 y ajusta lo que necesites. Cada opción incluye una descripción en español.
4. En la sección **17**, activa la instalación posterior y marca los programas que quieras.
5. Pulsa **Exportar XML** o **Vista previa XML** para revisar el resultado.
6. Copia el XML a `/ventoy/autounattend.xml` o usa **USB Ventoy** para aplicarlo automáticamente.

> La partición del disco sigue siendo interactiva durante Windows Setup: UnattendBuilder no borra ni particiona discos automáticamente.

---

## ✅ Validación

La edición española se ha comprobado con:

- **71 comprobaciones automáticas** sobre los módulos de v1.2: perfil, XML, catálogo, scripts y textos en español.
- **Análisis sintáctico de PowerShell** de todos los scripts generados, incluido `07-Install-Apps.ps1`: sin errores.
- **Arranque real del ejecutable final** en Windows, con verificación de la navegación lateral, la barra inferior y las 10 categorías / 59 aplicaciones de la sección 17.

---

## 📄 Créditos y licencia

- **Proyecto original:** [Esam-Haraz/UnattendBuilder](https://github.com/Esam-Haraz/UnattendBuilder) — autor original **Esam-Haraz**.
- **Edición española y fork:** [csjdeacon/UnattendBuilder](https://github.com/csjdeacon/UnattendBuilder).
- **Licencia:** [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

Copyright 2026 Esam-Haraz (autor original) y csjdeacon (fork). Distribuido bajo licencia Creative Commons CC BY-SA 4.0.
