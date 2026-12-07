<img src="assets/banner.webp" width="100%" alt="Banner de inspection-photo-archiver"/>

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

# Inspection Photo Archiver

Un servicio de escritorio 24/7 que vigila carpetas sincronizadas en la nube a la espera de exportaciones de inspecciones, descarga la evidencia
fotográfica desde una app de inspección de terceros, la archiva según un esquema de carpetas por proyecto y mantiene un
registro acumulativo y con enlaces que lleva de cada fichero archivado a su origen. Desarrollado en **Intervalor Data**
(2026) para el equipo de operaciones de un cliente del sector público.

> Este repositorio es un **caso de estudio más una reimplementación clean-room** de patrones seleccionados.
> No contiene código, datos, nombres ni detalles de infraestructura del cliente. Todos los datos de ejemplo son sintéticos.

---

## Contexto

- Los técnicos de campo realizan inspecciones de cumplimiento en cientos de locales comerciales, agrupados en
  una docena de líneas de negocio, y toman fotos en una app de inspección de terceros.
- Los entregables del cliente necesitan esa evidencia **archivada en un árbol de carpetas compartido**, con nombres y
  organización que permitan a una persona encontrar "la foto del local X el día Y" en segundos.
- Empezó como dos scripts con todo fijado en el código, uno por contrato, cada uno con su propio bucle y configuración.
  Añadir un proyecto suponía copiar un script.
- El archivo vive en una carpeta sincronizada en la nube y compartida con el equipo del cliente, así que los ficheros llegan
  poco a poco, pueden estar abiertos en una hoja de cálculo o existir solo como marcadores aún no descargados.

## Mi papel

Único diseñador y desarrollador: arquitectura, implementación, soporte en producción y los informes de
incidentes. Convertí las reglas de archivo del equipo de operaciones en configuración y escribí la guía que
permitió a un compañero añadir nuevas líneas de negocio **sin tocar código**. ~100 commits, 19 registros de decisión.

## Arquitectura

```mermaid
flowchart LR
  T[El técnico deja la exportación<br/>en la bandeja de entrada de una línea] --> W[Watcher por sondeo<br/>+ espera de estabilización]
  W --> S[Detección del esquema<br/>por la forma de la hoja]
  S --> X[Extracción de fotos<br/>sujeto, fecha, campo]
  X --> D[Descargador<br/>cookie de sesión, reintentos]
  D --> N[Normalizar a JPEG<br/>nombre + carpeta según el perfil]
  N --> L[(Registro<br/>fichero → URL de origen<br/>enlaces relativos)]
  N --> A[(Archivo compartido<br/>árbol sincronizado en la nube)]
  L --> M[Mover la exportación a<br/>procesados / error]
  M --> E[Correo: inicio · éxito<br/>parcial · error]
  P[Perfiles de proyecto<br/>JSON versionado] -.-> X & N & L & E
```

Una app de escritorio (una pestaña y un watcher por proyecto) lee **dos capas de configuración**: las instancias
de proyecto (qué carpetas, qué perfil, retardo de detección) y los perfiles de procesamiento (nombres, niveles de
carpeta, modo del registro, notificaciones). Añadir un proyecto es un perfil más una fila; las pestañas, las rutas y
el arranque automático se derivan de la configuración.

## Decisiones clave

| Decisión | Alternativa descartada | Por qué |
|---|---|---|
| Una app, un watcher por proyecto, comportamiento en perfiles JSON | Un script por proyecto | Añadir un proyecto pasó a ser configuración; se pasó de 2 a 14 watchers |
| Observador por sondeo con espera de estabilización y filtro de ficheros temporales | Eventos nativos del sistema de ficheros | El cliente de sincronización escribe los ficheros por etapas; los eventos nativos saltaban con ficheros a medio escribir |
| La carga del registro puede migrar, hacer copia de seguridad o **abortar**, nunca reiniciar | Recrearlo vacío ante un error de lectura | Ese reinicio "seguro" borró en silencio meses de histórico ([lección 01](docs/lessons/01-ledger-that-emptied-itself.md)) |
| Un registro ilegible **aborta toda la ejecución** | Descargar igualmente y saltarse el registro | Las filas omitidas nunca se registran después; abortar se corrige solo |
| Enlaces guardados **de forma relativa al registro** | Enlace absoluto por celda | Los enlaces absolutos se rompieron en tres reorganizaciones de carpetas ([lección 03](docs/lessons/03-absolute-links-broke-three-times.md)) |
| Sujeto de la foto: manda el local de la inspección; el elemento de la fila es la alternativa | Una lista de formularios que se comportan distinto | Una sola regla de datos cubre las dos formas y la siguiente ([lección 06](docs/lessons/06-whose-photo-is-it.md)) |
| Avisar cuando una exportación está en la bandeja de una línea de negocio equivocada; no redirigirla | Redirección automática | Solo movería un pequeño porcentaje de fotos y cambiaría dónde esperan los técnicos sus ficheros; un aviso es reversible |
| Abortar una exportación en la que un formulario en migración lleva las mismas fotos dos veces | Avisar y descargar | La deduplicación es por URL y las imágenes resubidas reciben URL nuevas; los duplicados en un registro acumulativo cuestan mucho de deshacer |
| Cada nivel de carpeta declara de qué campo lee | Un nuevo tipo de nivel para cada caso | Una palanca genérica en lugar de un cambio de código por cada nueva agrupación |

## Resultados

| Área | Antes | Después |
|---|---|---|
| Proyectos atendidos | 2 scripts con todo fijado en el código | **14 watchers** a partir de configuración; 8 líneas añadidas por un compañero sin cambiar código |
| Histórico del registro | Meses borrados en silencio por un error de lectura | **~21k registros reconstruidos**; un fichero abierto, sin sincronizar o en formato antiguo ya no puede borrarlo |
| Exportaciones atascadas en la bandeja de entrada (y descargadas de nuevo) | 2 de 4 entradas reales no se movían | **0**, fijado con un test que mueve el fichero con el GC desactivado |
| Enlaces tras una reorganización de carpetas | Se rompieron 3 veces (hasta ~8k enlaces de golpe) | Los enlaces relativos sobreviven al traslado del árbol; las reparaciones se verifican resolviendo cada enlace a un fichero en disco (p. ej. ~8k de ~8k) |
| Fotos archivadas cuando el informe llega tarde | "0 errores" con fotos que faltaban | Archivadas en el mes correcto; la carpeta de errores solo contiene casos reales |
| Cambio del esquema de carpetas | — | Simulado sobre una exportación real sin descargar y luego coincidente con producción **foto a foto** |
| Regresión detectada antes del despliegue | — | Las fotos de un local se habrían repartido en ~40 carpetas en lugar de 2 |
| Longitud de rutas en producción | — | Peor caso medido, un par de caracteres por debajo del límite de 260, con una mitigación documentada |

## Prácticas de ingeniería

- **Tests que demuestran que detectan.** Cada test de regresión se comprobó reintroduciendo el fallo y
  viendo cómo falla. Los tests se ejecutan contra entradas reales cuando el fallo solo aparece con datos reales.
- **Invariantes, no instantáneas.** Reglas comprobadas sobre *todos* los perfiles en reposo (prefijo de correo propio,
  registro presente, niveles de carpeta conocidos…) y "todo código que podemos emitir existe como carpeta", en lugar de
  congelar los valores de hoy en un test que falla el día en que alguien corrige los datos.
- **Verificación del despliegue que ejecuta el código.** Una comprobación tras descomprimir ejercita las reglas críticas en la
  máquina de destino e informa desde dónde se importa cada módulo. Una cadena de versión no demuestra nada.
- **Tests que no tocan el mundo real.** Los tests de rutas de error llegaron a enviar correos de alerta reales; ahora las
  notificaciones se sustituyen por stubs antes de que cualquier test llegue al pipeline.
- **Fallar de forma ruidosa, degradar de forma suave.** Las situaciones destructivas o ambiguas abortan y avisan; si faltan
  datos de referencia opcionales, solo se registra un aviso y el procesamiento continúa.
- **Secretos.** El token de sesión de la API se resuelve desde el entorno → fichero local → valor de reserva, así que se puede
  rotar sin cambiar código ni reiniciar.
- **Docs as code.** 19 registros de decisión, un changelog con el antes y el después medido de cada corrección, y
  herramientas de reparación que por defecto hacen una simulación, primero hacen copia de seguridad y son idempotentes.

## Lecciones

- [El registro que se vació solo](docs/lessons/01-ledger-that-emptied-itself.md)
- [El recolector de basura escondía un bloqueo de fichero](docs/lessons/02-garbage-collector-hid-a-file-lock.md)
- [Los enlaces absolutos se rompieron tres veces](docs/lessons/03-absolute-links-broke-three-times.md)
- [Un objeto, cinco proyectos: el correo con el asunto equivocado](docs/lessons/04-one-object-five-projects.md)
- ["Miles descargadas, 0 errores" y faltaban fotos](docs/lessons/05-zero-errors-missing-photos.md)
- [¿De quién es la foto? Una regla que dos tests deben cumplir a la vez](docs/lessons/06-whose-photo-is-it.md)
- [El despliegue borra la instalación: diseñar contando con ello](docs/lessons/07-deploy-wipes-the-install.md)

## Demo

Tres reimplementaciones clean-room, solo con la biblioteca estándar, con datos sintéticos en carpetas temporales.

- [`src/safe_ledger.py`](src/safe_ledger.py) — un registro acumulativo cuya carga solo puede ser `new`,
  `loaded`, `migrated` o `reset` **tras una copia de seguridad**; un fichero ilegible se reintenta y después lanza una excepción.
  Las escrituras son atómicas.
- [`src/destination_resolver.py`](src/destination_resolver.py) — índice, en una sola pasada, de todos los meses en los que un local
  tiene carpeta, y la regla "mismo mes → primer mes posterior → errores".
- [`src/relative_links.py`](src/relative_links.py) — enlaces relativos al registro, verificación
  resolviendo cada enlace a un fichero, y una reparación que vuelve a apuntar los ficheros movidos, se niega a adivinar entre
  dos candidatos y aborta si fallan demasiados enlaces a la vez.

```bash
python -m unittest discover -s tests -v        # 21 tests, Python >= 3.10, sin dependencias
```

Validado con mutaciones: hacer que el registro se reinicie ante un error de lectura, buscar solo en el mes de la propia foto,
guardar enlaces absolutos o quitar el umbral de reparación hace, en cada caso, que la suite falle.

## Stack

Python (pandas, openpyxl, watchdog, requests, Pillow) · Tkinter · notificaciones SMTP ·
carpetas compartidas sincronizadas en la nube · scripts de empaquetado y despliegue en PowerShell · registros de decisión en Markdown.

> Aviso: reimplementación clean-room; no contiene código ni datos del cliente.
