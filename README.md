# Rincón

Lector y editor de PDF para Windows, hecho para leer con calma.

**[Descargar Rincón](https://github.com/yunkara/rincon-descargas/releases)**

Es una versión de prueba: puede tener fallos. Guarda siempre una copia de tus PDF importantes.

## Qué hace

- Abrir, resaltar, escribir, dibujar, tapar, imprimir y guardar PDF
- Escanear hojas con fotos, también enviadas desde el celular por WiFi
- Leer en voz alta y ver solo el texto
- Modo de concentración con regla, reloj y sonido
- Un estante con tus PDF y por dónde ibas en cada uno

Rincón trabaja en tu computadora: no sube tus PDF a internet.

## Cómo se instala

1. Entra a [las descargas](https://github.com/yunkara/rincon-descargas/releases) y baja `Instalar-Rincon.exe`.
2. Dale doble clic y presiona **Instalar**. No pide permisos de administrador.
3. Si Windows muestra "Windows protegió su PC", es porque el programa es nuevo y no tiene firma digital. Para seguir: **Más información** y luego **Ejecutar de todas formas**.

Necesita Windows 10 u 11 de 64 bits y Microsoft Edge.

Para quitarlo: Configuración, Aplicaciones, Rincón, Desinstalar.

## Comprobar la descarga

En cada versión aparece un código SHA-256. En PowerShell, dentro de la carpeta donde lo bajaste:

```powershell
Get-FileHash .\Instalar-Rincon.exe
```

Si el código es el mismo, el archivo es el original.

## Programas de otros que usa

- [pdf.js](https://github.com/mozilla/pdf.js), de Mozilla, licencia Apache 2.0
- [pdf-lib](https://github.com/Hopding/pdf-lib), licencia MIT
- [Node.js](https://github.com/nodejs/node), con su licencia incluida en el instalador
