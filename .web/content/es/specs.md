# Especificaciones de PortWaver

## Arquitectura

La interfaz HTML, CSS y JavaScript de `GUI/` se ejecuta en una ventana pywebview. La clase `SerialApi` de `main.py` gestiona puertos, transporte, configuración, perfiles, archivos y ventana nativa.

## Transporte y terminal

Puerto, velocidad, tamaño de palabra, paridad, stop bits y controles XON/XOFF, RTS/CTS y DSR/DTR configurables. Recepción asíncrona; UTF-8 o ASCII; finales NONE, LF, CR y CRLF; conversión de líneas y presentación de objetos JSON.

## Señales

Control de RTS y DTR, envío de BREAK y lectura de CTS, DSR, DCD y RI cuando el dispositivo y el controlador lo permiten.

## Reglas y automatización

Comparaciones por prefijo, sufijo, inclusión, igualdad, palabra completa, conjuntos y expresiones regulares. Las reglas permiten mostrar, ocultar, sustituir, añadir texto o responder. Botones configurables, atajos y envío de archivos de texto línea a línea con retardo.

## Persistencia

Ajustes JSON, perfiles `.UserVSP` y registros de recepción en archivos de texto. Estos archivos son datos de ejecución y no forman parte del contenido publicable de `.web/`.

## Dependencias declaradas

- `pywebview >=6.2,<7`
- `pyserial >=3.5,<4`

El empaquetado usa PyInstaller. La plataforma documentada es Windows; no se declara compatibilidad adicional sin validación.
