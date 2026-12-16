# Dosis de Datos · ficheros abiertos

Ficheros de datos sanitarios públicos de España (y de otros países para comparar) que publica
[Dosis de Datos](https://dosisdedatos.es). Se sirven en
`https://riverlander.github.io/dosisdedatos-ficheros/v1/`. Más adelante tendrán además la
dirección `https://datos.dosisdedatos.es/v1/`.

Este repositorio solo guarda los ficheros ya publicados. Se actualiza solo, desde la tarea de
publicación de Dosis de Datos. No se aceptan cambios a mano.

## Qué hay

- `v1/LEEME.txt`: cómo reutilizar los ficheros. Léelo primero.
- `v1/condiciones.txt` y `v1/condiciones.json`: licencia, cita y fecha de cada fuente.
- `v1/catalogo/`: indicadores, territorios, fuentes, periodos y lista de ficheros.
- `v1/datos/observaciones.csv`: la tabla larga con todos los datos publicados.
- `v1/datos/indicadores/<indicador>.csv` y `.json`: un indicador completo.
- `v1/territorios/<territorio>.json`: la ficha de cada comunidad, que lee el portal.
- `v1/estado.json`: fechas de la última comprobación y carga de cada conjunto.

Las direcciones y las columnas de `v1/` no cambian. Un cambio que rompa algo saldría en `v2/`.

## Condiciones de uso

No hay una licencia única: **cada dato conserva las condiciones de su fuente** (Ministerio de
Sanidad, CIS, INE, Eurostat u OCDE). Están en `v1/condiciones.txt`. Quien reutilice los datos
debe citar la fuente de cada dato y la fecha de su última actualización.

- Lo calculado por Dosis de Datos (marcado «elaboración propia»): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es).
- Plantillas de Power BI y código, cuando se publiquen aquí: licencia MIT, con su fichero `LICENSE` en su carpeta.

Proyecto personal de Israel Álvarez Ramos. No representa a su empleador. No es una fuente oficial:
los datos pueden contener errores ([avisos](https://dosisdedatos.es/avisos)).
