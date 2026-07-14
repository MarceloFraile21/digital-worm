# Digital Worm Architecture — El simbionte interior

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/deed.es)

Simulador de morfogénesis voxel para volúmenes arquitectónicos. Agentes morfogenéticos digieren la masa interna de un volumen voxelizado, abren depresiones y perforaciones pasantes, y excretan la materia digerida sobre la envolvente. El sistema clasifica las emergencias resultantes según los cinco conceptos de una taxonomía post-racionalista.

Desarrollado en el marco de **FabBox URJC** (Escuela de Ingeniería de Fuenlabrada, Universidad Rey Juan Carlos).

## Versiones

**[Geometría propia](https://marcelofraile21.github.io/digital-worm/)** — Permite subir una malla en formato `.obj` o `.stl`. El sistema la voxeliza rellenando su volumen interno mediante *flood fill*, con resolución ajustable y selector de eje vertical (Y estándar / Z para modelos procedentes de Rhino).

**[Cuatro volúmenes base](https://marcelofraile21.github.io/digital-worm/formas.html)** — Versión con cuatro volúmenes precargados (Bloque, Cajones, Escalonado y Torre) para explorar el proceso sin aportar geometría propia.

## Uso

Ambas versiones son archivos HTML autónomos que se ejecutan íntegramente en el navegador, sin servidor ni instalación. Basta con abrir el enlace correspondiente. El resultado de cada simulación puede exportarse como malla `.obj`.

Para incrustarlas en otra web, un `<iframe>` apuntando a cualquiera de las dos direcciones es suficiente.

## Requisitos

Un navegador moderno con WebGL. El motor de render (three.js r128) se carga desde CDN, por lo que se requiere conexión a internet.

## Licencia

Este trabajo está publicado bajo licencia [Creative Commons Reconocimiento 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es): libre para usar, compartir y adaptar, incluso con fines comerciales, siempre que se cite la autoría.

## Cita

> Fraile Narváez, Marcelo. *Digital Worm Architecture: el simbionte interior*. FabBox URJC, 2026. https://github.com/MarceloFraile21/digital-worm

## Autor

**Marcelo Fraile Narváez** — Profesor Titular, Departamento de Expresión Gráfica Arquitectónica, Escuela de Ingeniería de Fuenlabrada, Universidad Rey Juan Carlos. Grupo de investigación DiReA (Diseño Digital y Representación Avanzada).
