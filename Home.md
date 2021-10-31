Welcome to the _r.cfdtools@gmail.com_ wiki!

## Proyectos en desarrollo

### Mapa CN Soil Colombia

Mapa de número de curva CN del SCS para todo Colombia. Este mapa es requerido por HEC-HMS en la modelación de eventos discretos de precipitación y permite estimar las pérdidas.
* Prototipo funcional para el Departamento del Cesar - Colombia - Suramérica.
* Herramienta base: HEC-GeoHMS versión 10.2.
* Estado: versión alpha no liberada en GitHub.

### Modelo de terreno integrado Colombia - Suramérica

Modelos: ASTER GDEM v2. Alos Palsar, SRTM.

Funcionalidades: a partir de la definición de una zona de estudio a través de un polígono en formato ESRI Shapefile, esta herramienta permitirá
* Recortar las grillas del modelo de terreno.
* Crear curvas de nivel categorizadas de acuerdo a los intervalos principales y secundarios definidos por el usuario.
* A partir de las curvas de nivel obtenidas creará el modelo digital de pendientes reclasificado por rangos de inclinación.
* A partir del recorte de grillas de terreno creará el modelo de sombreado de colinas utilizado como fondo en mapas.

