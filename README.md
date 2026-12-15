# Mis directos para Windows

Guarda tus videos de YouTube completos o elige un tramo. Puedes revisar el recorte, descargar en MP4 o MP3, preparar una cola y consultar tu historial.

**[Descargar el instalador para Windows x64](https://github.com/Helmut128/mis-directos-releases/releases/latest/download/Mis-directos-Instalador-Windows-x64.exe)** · [Versión portátil](https://github.com/Helmut128/mis-directos-releases/releases/latest/download/Mis-directos-Windows-x64.exe) · [Novedades y sumas SHA-256](https://github.com/Helmut128/mis-directos-releases/releases/latest)

Ambas descargas y las actualizaciones están disponibles sin cuenta de GitHub.

> [!IMPORTANT]
> Desde la versión 2.3.0, Mis directos utiliza un certificado **autofirmado** de **Mis directos - Helmut128**. Windows puede mostrar «Editor desconocido» o una advertencia de SmartScreen. Una autoridad de certificación pública no ha validado la identidad del editor. El sello de tiempo de DigiCert acredita el momento de la firma. Descarga solo desde este repositorio, compara el SHA-256 del archivo con el del lanzamiento correspondiente y mantén activas las protecciones de Windows.

## Primeros pasos

1. **Con instalador**, cierra Mis directos y abre el instalador. La aplicación aparecerá en el menú Inicio de tu usuario. Marca **Escritorio** si quieres otro acceso. **Con la versión portátil**, guarda el archivo en una carpeta con permiso de escritura y ábrelo directamente.
2. Pega el enlace de un video propio o que tengas autorización para descargar. Elige el formato y la carpeta de destino.
3. Para recortar, activa **Descargar solo un tramo**. En modo **Reloj**, escribe `4307` en Inicio y `4317` en Fin para guardar diez segundos, desde 43:07 hasta 43:17. Puedes revisar la selección con **Vista previa**.
4. Pulsa **Descargar**. Encontrarás el resultado en **Historial**.

Las herramientas multimedia se instalan aparte. Para recortes, conversión a MP3 y combinación de pistas necesitas [FFmpeg](https://ffmpeg.org/download.html). La vista previa también usa FFplay. Puedes añadirlas al PATH o colocar `ffmpeg.exe` y `ffplay.exe` junto a la aplicación. Para procesar enlaces de YouTube se recomienda instalar [Deno](https://docs.deno.com/runtime/getting_started/installation/). Conserva tus archivos de sesión en tu equipo.

## Actualizaciones y desinstalación

Abre **Actualizaciones** para buscar una versión nueva o cambiar la instalación automática al cerrar. Las versiones de prueba son opcionales. Si usas la versión 2.2.1, podrás actualizar la copia portátil directamente. Para añadir la aplicación al menú Inicio, usa el instalador. Si todavía tienes la versión 2.2.0 o anterior, cierra la aplicación y usa una de las dos descargas de esta página.

Las copias instalada y portátil comparten la cola, las preferencias y el historial del usuario de Windows. Cada copia se actualiza por separado. Para desinstalar, busca **Mis directos** en **Configuración → Aplicaciones → Aplicaciones instaladas**. Tus videos y tu biblioteca se conservarán.

## Comprobar la descarga

En PowerShell, desde la carpeta de descarga, usa `Get-FileHash -Algorithm SHA256 .\Mis-directos-Instalador-Windows-x64.exe` o sustituye el nombre por el de la versión portátil. Si el resultado difiere del publicado para esa versión, no abras el archivo.

Huella SHA-256 del certificado propio usado desde la versión 2.3.0

`56D91FBF1FAA9A343406C82A011F13C34C688CEF66A74B7FDC4C4E71F0DB620C`

Los ZIP y TAR que GitHub genera automáticamente contienen únicamente esta guía. Para usar Mis directos, elige uno de los dos archivos EXE.
