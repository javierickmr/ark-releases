# ARK Mini — versiones publicadas

Este repositorio sólo contiene las versiones de firmware publicadas para ARK Mini. El código fuente no está aquí.

Cada versión se publica como un *Release* con estos archivos:

- `manifest.json`: versión, tamaño, SHA-256 y firma del firmware.
- `ark-mini-<versión>.bin`: imagen del firmware.

Los equipos ARK consultan:

```
https://github.com/javierickmr/ark-releases/releases/latest/download/manifest.json
```

Sólo instalan imágenes con firma válida. No subas archivos a mano sin firmarlos.
