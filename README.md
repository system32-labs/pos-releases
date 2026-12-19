# pos-releases

Canal de actualizaciones de **Tendero Base**, el punto de venta para tiendas pequeñas de
System32 Labs.

Este repo **no tiene código**. Solo guarda las versiones publicadas (en
[Releases](https://github.com/system32-labs/pos-releases/releases)) para que el POS instalado en
cada tienda pueda buscar y descargar sus actualizaciones solo.

## ¿Por qué existe?

El código del POS vive en un repo privado. Si la app leyera las versiones de ahí, tendría que
llevar un token dentro del instalador, y cualquiera podría sacarlo. El instalador no es secreto,
así que las versiones se publican aquí, en un repo público, y la app las lee sin credenciales.

## Qué trae cada versión

Cada Release `vX.Y.Z` tiene tres archivos:

| Archivo | Para qué sirve |
| --- | --- |
| `pos-generico-X.Y.Z-setup.exe` | El instalador de Windows. Sirve para instalar desde cero o para actualizar a mano (se corre encima de la versión anterior; los datos de la tienda no se tocan). |
| `latest.yml` | Lo que lee la app para saber cuál es la versión más nueva, y la huella (sha512) para comprobar que la descarga llegó completa. |
| `pos-generico-X.Y.Z-setup.exe.blockmap` | Permite descargar solo las partes que cambiaron entre versiones, en vez del instalador completo. |

Las notas de cada Release dicen qué cambió, en español sencillo.

## Cómo sale una versión

1. Al publicarse una versión nueva, se sube aquí automáticamente **como prerelease** (versión de
   prueba). Nadie sube archivos a mano.
2. Mientras es prerelease, **ninguna tienda la recibe**. Solo la ven las instalaciones de prueba
   que tienen activada la opción «Recibir versiones de prueba».
3. Ya probada, se le quita la marca de prerelease y se marca como **Latest**. Desde ese momento,
   las tiendas con internet la reciben al abrir el POS.

Es el mismo instalador el que se prueba y el que llega a las tiendas.

## Reglas para este repo

- **No borrar Releases ni sus archivos.** Las tiendas leen `latest.yml` de la versión marcada como
  Latest; si falta, dejan de actualizarse.
- **No editar ni reemplazar los archivos de un Release.** Si una versión sale mal, se publica una
  nueva con número mayor.
- Editar el texto de las notas de un Release sí se puede.
- La rama `main` solo tiene este README. Las etiquetas `vX.Y.Z` se crean sobre ella al publicar.

## ¿Tienes una tienda con Tendero Base?

No necesitas entrar aquí: el POS se actualiza solo cuando hay internet. Si quieres instalar a mano,
descarga el `.exe` de la versión marcada como **Latest**.
