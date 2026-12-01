---
title: Datos del Mapa del Delta
---

# Datos del mapa

La app Mapa del Delta está hecha con datos de **OpenStreetMap** © colaboradores de OpenStreetMap, disponibles bajo la [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/). Más información en [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright).

## La red navegable de la app

Para calcular rutas, Mapa del Delta arma a partir de OpenStreetMap una **red de ríos, canales y arroyos navegables**:

- clasifica los cauces por nombre (río, canal, arroyo);
- genera líneas centrales para canales y dársenas que en OpenStreetMap figuran solo como superficie de agua;
- une cauces solo cuando la unión va por agua;
- deja afuera los entubados, los intermitentes y los marcados como no navegables;
- suma algunos ajustes hechos a mano.

Esa red es una base de datos derivada de OpenStreetMap. Como pide la licencia ODbL, **la publicamos bajo la misma licencia** para que cualquiera pueda usarla:

| Archivo | Contenido |
|---|---|
| [graph.json](datos/graph.json) | Red navegable (tramos, uniones, nombres y tipo de cauce) |
| [waterways.geojson](datos/waterways.geojson) | Cauces que dibuja el mapa |
| [water.geojson](datos/water.geojson) | Superficies de agua |
| [piers.geojson](datos/piers.geojson) | Muelles |
| [buildings.geojson](datos/buildings.geojson) | Edificios cerca del agua |
| [pois.json](datos/pois.json) | Lugares de referencia |
| [curation.json](datos/curation.json) | Ajustes hechos a mano |

Versión de los datos: 24 de noviembre de 2026.

Estos datos se ofrecen sin garantía. **No son una carta náutica** y no tienen profundidades.

## ¿Encontraste un error?

Si un arroyo está mal dibujado o falta, lo mejor es corregirlo en [OpenStreetMap](https://www.openstreetmap.org): así lo aprovechan todos, y la próxima actualización de Mapa del Delta lo va a incluir.
