# GeoSpatial-GIS

Hands-on geospatial Python practice notebooks exploring vector data structures, coordinate reference systems, spatial joins, and analytical spatial SQL workflows.

## Topics & Notebooks
- **GeoPandas Core:** `GeoDataFrame` and `GeoSeries` structures, WKT parsing, and geometry operations (area, boundary, length, centroids, buffers, and spatial predicates).
- **CRS & Projections:** Transforming between geographic (`EPSG:4326`), Web Mercator (`EPSG:3857`), and local projected systems (`EPSG:2263`) for accurate metric measurements.
- **Spatial Joins & Indexing:** Point-in-polygon joins (`gpd.sjoin`), spatial indices, and neighborhood-level aggregations.
- **Out-of-Core Spatial SQL:** Querying large trip and boundary datasets with `DuckDB Spatial` (`ST_Intersects`, `ST_Read`) and `GeoParquet`.
- **Interactive Mapping:** Exploring vector layers with `.explore()`, `leafmap`, and `lonboard`.

## Tech Stack
- **Python:** GeoPandas, Shapely, Pandas, DuckDB (`spatial`), Leafmap, Lonboard, Folium, Matplotlib

## Capstone Project
The final spatial analysis workflow from this curriculum has been expanded into a standalone Indian urban analytics application:
- **[UrbanLivability-H3](https://github.com/Arkadeep01/UrbanLivability-H3)** — H3 hexagonal livability and public service gap analysis using OpenStreetMap, DuckDB Spatial, GeoParquet, and Streamlit.

## Local Setup
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install geopandas duckdb leafmap lonboard folium mapclassify matplotlib