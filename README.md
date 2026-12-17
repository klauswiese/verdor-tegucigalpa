# Tendencias del verdor por colonia — Tegucigalpa y Comayagüela (2016–2026)

Mapa interactivo de la tendencia del verdor (NDVI anual) en las colonias del Distrito Central, Honduras. Al hacer clic en una colonia se ve su serie anual de NDVI 2016–2026 con la recta de tendencia de Sen, el cambio por década, la significancia (Mann-Kendall) y qué parte de su superficie gana o pierde verdor a nivel de píxel.

**Ver el mapa:** <https://klauswiese.github.io/verdor-tegucigalpa/>

## Archivos

- `index.html`: la página (Leaflet 1.9.4 desde cdnjs). Incluye la pestaña de metodología.
- `datos.js`: colonias, distritos, agua y resultados. Lo genera el script `05_DC_mapa_web_colonias.R` del proyecto de análisis; no se edita a mano.

Para actualizar el mapa: vuelve a correr `05_DC_mapa_web_colonias.R` y reemplaza `datos.js` en este repositorio.

## Datos y método

- Imágenes: Copernicus Sentinel-2 L1C (10 m), con nubes enmascaradas por Cloud Score+ en Google Earth Engine.
- NDVI anual: media de las 12 medianas mensuales.
- Tendencia por colonia: pendiente de Sen y prueba de Mann-Kendall sobre el NDVI anual medio de la colonia (p < 0,05).
- Colonias y distritos: AMDC – SIMET (2020). Agua: OpenStreetMap. Mapas base: Esri.

Parte del estudio *Tendencias en el verdor de la vegetación: el caso de Tegucigalpa y Comayagüela, Honduras (2016–2026)*. Autor: Klaus Wiese.
