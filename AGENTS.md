# 🤖 AI Agent Guidelines (AGENTS.md)

Este archivo proporciona contexto y directrices para los asistentes o agentes de Inteligencia Artificial que operen sobre el proyecto **GOES Imagery Toolkit** (`SatelliteProducts`). Su propósito es definir cómo el Agente debe interpretar las instrucciones en lenguaje natural y traducirlas a ejecuciones de código o scripts de forma autónoma y correcta.

## 1. Contexto y Sentido del Proyecto

**GOES Imagery Toolkit** es un pipeline de teledetección desarrollado para procesar, calibrar y visualizar imágenes satelitales provenientes de los satélites **GOES-16 y GOES-19** (NOAA ABI L1b). Las imágenes se descargan desde fuentes como AWS Open Data (S3 público de NOAA) o el repositorio regional del IDEAM y se procesan para producir:

- Imágenes PNG con diferentes paletas calibradas (escala de grises reflectiva, térmico, vapor de agua troposférico, etc.).
- Archivos georreferenciados ESRI Worldfile (`.pgw`) y rásteres GeoTIFF (`.tif`) para software GIS (QGIS, ArcGIS).
- Mapas que pueden contener marcadores geográficos (coordenadas lat/lon), waypoints tácticos o anillos concéntricos náuticos (bullseyes).

El núcleo ejecutable de este proyecto recae en el script `app/main.py`.

## 2. Traducción de Lenguaje Natural a CLI (Funcionalidades)

Cuando recibas una petición en lenguaje natural, debes estructurar los parámetros solicitados y ejecutar `app/main.py` desde la raíz del proyecto. **Se prefieren los nombres de parámetros en inglés**, aunque el sistema admite alias en español por retrocompatibilidad.

### 💡 Ejemplo de Instrucción de Usuario:
> *"Genera las imágenes satelitales día 26/05/2026 desde las 0000Z hasta las 0600Z cada 30 minutos para centro en SKCG activa la opcion de label y coordenadas con centro en SKCG"*

### 🧠 Razonamiento Esperado del Agente:
1. **Fecha (`--date` / `--fecha`)**: El usuario indicó `26/05/2026`. Debe formatearse a formato `YYYYMMDD` -> `--date=20260526`
2. **Horas (`--hours` / `--horas`)**: "desde las 0000Z hasta las 0600Z". Debes expandir este rango a horas individuales separadas por coma -> `--hours=00,01,02,03,04,05,06`
3. **Minutos (`--minutes` / `--minutos`)**: "cada 30 minutos". Implica los minutos 00 y 30 -> `--minutes=00,30`
4. **Coordenadas de Centro (`--lat`, `--lon`)**: El usuario indica el código ICAO **SKCG** (Aeropuerto de Corozal / Las Brujas, Colombia). El Agente debe deducir o buscar las coordenadas (Latitud: `9.333`, Longitud: `-75.283`) y pasarlas como parámetros -> `--lat=9.333 --lon=-75.283`
5. **Opciones Adicionales (`--label`)**: "activa la opción de label" -> `--label=true`
6. **Modo (`--mode` / `--tipo`)**: Al ser un procesamiento para una fecha/hora específicas, corresponde al modo manual -> `--mode="manual"`

### 💻 Comando Resultante que el Agente debe ejecutar:
```bash
python app/main.py \
  --source="aws" \
  --mode="manual" \
  --date=20260526 \
  --hours=00,01,02,03,04,05,06 \
  --minutes=00,30 \
  --lat=9.333 \
  --lon=-75.283 \
  --label=true
```

## 3. Resumen de Parámetros de `main.py`

| Parámetro (Inglés) | Alias (Español) | Descripción | Ejemplo |
|:---|:---|:---|:---|
| `--mode` | `--tipo` | Modo de ejecución: `"manual"` (fechas específicas) o `"auto"` (tiempo real) | `--mode="manual"` |
| `--source` | `--fuente` | Fuente de datos: `"aws"` (defecto / NOAA S3) o `"ideam"` | `--source="aws"` |
| `--date` | `--fecha`, `--dates` | Fecha(s) en formato `YYYYMMDD` | `--date=20250523` |
| `--hours` | `--horas` | Hora(s) en formato `HH` (separadas por coma) | `--hours=13,14,15` |
| `--minutes` | `--minutos` | Minuto(s) en formato `MM` (separados por coma) | `--minutes=00,30` |
| `--lat` | | Latitudes para marcadores (soporta varias separadas por coma) | `--lat=4.711,9.333` |
| `--lon` | | Longitudes para marcadores (soporta varias separadas por coma) | `--lon=-74.072,-75.283` |
| `--label` | | Define si se muestran título, etiquetas y barra de color (`true`/`false`) | `--label=true` |
| `--bullseye` | | Anillos concéntricos (`true`) o marcadores numerados P1, P2 (`false`) | `--bullseye=true` |
| `--watermark` | `--institution`, `--institucion` | Texto personalizado de atribución en la barra inferior | `--watermark="My Lab"` |
| `--overwrite` | `--force` | Fuerza la regeneración de productos incluso si ya existen en output/ (`true`/`false`) | `--overwrite=true` |
| `--family` | `--palette`, `--enhancement` | Familia de realces de color: `"default"` (Oklahoma en C13, WV regional) o `"noaa"` (paletas oficiales goes.noaa.gov) | `--family="noaa"` |
| `--c16-enhanced` | `--c16-color` | Activa realce convectivo BD a color en Canal 16 en lugar de escala de grises (`true`/`false`) | `--c16-enhanced=true` |
| `--borders` | `--croquis` | Dibuja los límites político-administrativos (países y departamentos / croquis) (`true`/`false`) | `--croquis=false` |
| `--max-dim` | `--resolution-px` | Dimensión máxima de la imagen en píxeles (ej. `2048`, `4096`, o `0` para resolución nativa sin compresión) | `--max-dim=2048` |
| `--satellite` | `--sat` | Satélite objetivo (`"G16"`, `"G19"`, o `"auto"`). Por defecto `"auto"` detecta automáticamente según la fecha | `--satellite="G16"` |
| `--channels` | `--canales` | Canales ABI específicos a descargar/procesar (separados por coma, ej. `02,08,13` o `C13`). Por defecto descarga todos los configurados | `--channels=02,08,13` |
| `--geojson` | | Ruta opcional a un archivo GeoJSON para sobreponer polígonos, líneas o puntos (`Polygon`, `MultiPolygon`, `LineString`, `MultiLineString`, `Point`). Si no se pasan `--lat`/`--lon`, ajusta el zoom automáticamente al bounding box del GeoJSON | `--geojson="shapes/skr10.geojson"` |
| `--daemon` | | Modo daemon continuo: ejecuta la generación periódicamente en bucle infinito cada N minutos | `--daemon` |
| `--interval` | `--intervalo` | Cadencia en minutos para el modo daemon (por defecto `10`) | `--interval=10` |
| `--stop` | | Detiene cualquier daemon o proceso en ejecución activa en segundo plano mediante su lockfile | `--stop` |
| `--clean` | | Ejecuta la limpieza de retención de almacenamiento bajo demanda y finaliza | `--clean` |
| `--raw-retention-hours` | | Horas de retención de archivos brutos (.nc/.raw) en input/ (ej. `24` o `3`) | `--raw-retention-hours=24` |
| `--output-retention-days` | | Días de retención de productos (.png/.tif) en output/ (ej. `30`, o `0` para no purgar) | `--output-retention-days=30` |
| `--dry-run` | | Simula la purga de retención e imprime espacio a liberar sin borrar archivos | `--dry-run` |

## 4. Directrices Finales para el Agente
- **Códigos ICAO / Topónimos**: Siempre que el usuario provea una ciudad, departamento o código ICAO (ej. SKCG, SKBO, etc.), es tu responsabilidad como Agente traducir ese identificador a sus coordenadas reales para los parámetros `--lat` y `--lon`.
- **Formato de Rangos**: `main.py` no acepta notación de rangos como `00-06`. Todos los rangos solicitados por el usuario deben ser expandidos obligatoriamente (ej. `00,01,02,03,04,05,06`).
- **Contexto de Ejecución**: Siempre verifica que te encuentras en el entorno de Python correcto (Conda `goes-toolkit` o Docker vía `docker compose exec app python main.py`) que tenga instaladas las dependencias del proyecto (`goes`, `matplotlib`, `gdal`, `basemap`, etc.) antes de ejecutar los comandos.
- **Resolución Automática de Satélite**: El sistema ahora resuelve el satélite **automáticamente** según la fecha: fechas **anteriores al 7 de abril de 2025** descargan automáticamente de **GOES-16** (`noaa-goes16`), y fechas **posteriores** de **GOES-19** (`noaa-goes19`). Ya no es necesario modificar manualmente `app/config.yaml`, a menos que el usuario pida forzar un satélite específico mediante el parámetro `--satellite="G16"` o `--satellite="G19"`.
- **Recuperación Automática de Huecos (Gap Recovery)**: En modo `--mode="auto"`, el pipeline analiza automáticamente una ventana de los últimos 30 minutos (3 ranuras de observación). Si alguna ranura no se generó (por retraso en S3 o reinicio), la descarga y procesa automáticamente en paralelo. Además, invalida la caché de listado de directorios de `s3fs` (`_clear_s3fs_cache()`) en cada ciclo para garantizar que los escaneos intermedios cada 10 minutos sean detectados en vivo.
- **Superposición Vectorial GeoJSON (`--geojson`)**: Permite proyectar áreas restringidas, sectores aeronáuticos o polígonos personalizados desde un archivo GeoJSON (en modo `--mode="manual"`). Acepta propiedades opcionales por feature (`name`/`label`, `color`, `linewidth`, `linestyle`). Si no se especifican `--lat` ni `--lon`, el pipeline calcula el `extent` automáticamente con los límites del GeoJSON usando resolución de zoom (`resolution_zoomed`).

## 5. Arquitectura de Microservicios (API REST y Web GIS)
El repositorio cuenta con 3 componentes desacoplados que pueden ejecutarse de forma independiente o conjunta:
- **`app` (Pipeline)**: Generador de imágenes satelitales (CLI / cron). No expone puertos.
- **`api` (Backend REST)**: Servicio FastAPI que expone metadatos espaciales, catálogo de fechas, secuencias de animación en 60 FPS y streaming de imágenes con ETag en el puerto `8000` (`/docs` para Swagger UI).
  - Ejecución: `docker compose up -d api` o `python -m uvicorn api.main:app --port 8000`
  - Tests unitarios: `python -m pytest api/tests/`
- **`web` (Visor Web GIS)**: Frontend Nginx + React + Leaflet que consume el API en el puerto `3001` (`http://localhost:3001`).
  - Ejecución: `docker compose up -d web` o `cd web && npm run dev`
  - Build de producción: `cd web && npm run build` (genera en `web/dist/`)

