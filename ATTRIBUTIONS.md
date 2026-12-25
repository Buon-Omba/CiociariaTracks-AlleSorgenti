# Attribuzioni

Questo progetto genera una pista per Assetto Corsa a partire da dati geografici aperti.
Di seguito tutte le fonti usate: prima quelle la cui attribuzione è **obbligatoria** per licenza,
poi quelle citate per **cortesia e trasparenza**.

---

## Attribuzioni obbligatorie

### OpenStreetMap — strade, uso del suolo, parte degli edifici
© OpenStreetMap contributors — dati disponibili con licenza
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
<https://www.openstreetmap.org/copyright>

File: `dati/osm.json` (estratto Overpass, base OSM 2026-11-01).

> **Nota ODbL (share-alike):** le banche dati derivate da OSM (es. `dati/osm.json`,
> `dati/edifici.geojson`) se ridistribuite devono restare sotto ODbL. Le opere prodotte
> (la pista, le immagini) sono un "Produced Work" e richiedono solo l'attribuzione.

### Overture Maps Foundation — edifici fuori dai comuni coperti dal DBGT
Edifici dal tema *buildings* di [Overture Maps](https://overturemaps.org), licenza
[ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Fonti degli edifici effettivamente usati:
- **Microsoft ML Buildings** (Microsoft Global ML Building Footprints), ODbL 1.0 — 4993 edifici
- **OpenStreetMap** contributors, ODbL 1.0 — 417 edifici

### Regione Lazio — Database Geotopografico 2020
Edifici di Castrocielo, Esperia, Pontecorvo e Roccasecca (unità volumetriche `UN_VOL`, scala 1:5000,
da voli AGEA 2020): © **Regione Lazio**, Database Geotopografico v. 2020, licenza
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I dati sono stati convertiti e rielaborati
(fusione delle unità sovrapposte, calcolo delle altezze) da `prepara_edifici_lazio.py`.
<https://geoportale.regione.lazio.it>

### Immagini satellitari — Sentinel-2 cloudless 2016
Sentinel-2 cloudless — <https://s2maps.eu> by **EOX IT Services GmbH**
(Contains modified Copernicus Sentinel data 2016), licenza
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

File: `dati/sat/`. Viene usato **solo il layer 2016**: le annate successive sono CC BY-NC-SA.

### Rilievo — Terrain Tiles (Mapzen / Tilezen, AWS Open Data)
Tessere altimetriche in formato Terrarium da [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/)
(Mapzen, ora progetto [Tilezen](https://github.com/tilezen/joerd) della Linux Foundation),
ospitate su AWS Open Data. Fonti che coprono quest'area, come richiesto dalla
[documentazione delle attribuzioni](https://github.com/tilezen/joerd/blob/master/docs/attribution.md):
- **SRTM** — NASA / USGS, pubblico dominio
- **GMTED2010** — USGS / NGA, pubblico dominio
- **ETOPO1** — NOAA National Centers for Environmental Information, pubblico dominio
- **EU-DEM** — prodotto con finanziamento dell'Unione Europea; © Copernicus Land Monitoring Service,
  European Environment Agency (EEA)

File: `dati/dem/`, `dati/demfar/`.

---

## Attribuzioni non obbligatorie (per cortesia)

### Poly Haven — texture e modelli 3D (CC0)
Texture fotografiche e modelli degli alberi da [Poly Haven](https://polyhaven.com), in pubblico dominio
([CC0](https://polyhaven.com/license)). Grazie agli autori e ai sostenitori di Poly Haven.

- Texture (`scarica_texture.py` → `dati/texture/`): `asphalt_04`, `asphalt_02`, `sparse_grass`,
  `withered_grass`, `forest_leaves_02`, `grass_ground`, `gravel_ground_01`, `aerial_grass_rock`,
  `plastered_wall`, `yellow_plaster`, `red_plaster_weathered`, `white_plaster_rough_01`, `grey_plaster`,
  `clay_roof_tiles_02`, `bitumen`, `concrete_wall_008`
- Alberi (`genera_alberi.py` → `dati/texture/trees_atlas.png`): `island_tree_01`, `island_tree_02`,
  `island_tree_03`, `jacaranda_tree`, `fir_tree_01`

### Servizi usati per scaricare i dati
- [Overpass API](https://overpass-api.de) — estrazione dei dati OpenStreetMap
- [EOX Maps WMTS](https://maps.eox.at) — distribuzione delle tessere Sentinel-2 cloudless
- [Registry of Open Data on AWS](https://registry.opendata.aws) — hosting delle Terrain Tiles
- [Geoportale Regione Lazio](https://geoportale.regione.lazio.it) — download del DBGT e limiti comunali (WFS)
- [overturemaps-py](https://github.com/OvertureMaps/overturemaps-py) — download dei dati Overture
- [Poly Haven API](https://api.polyhaven.com) — download di texture e modelli
- Programma europeo [Copernicus](https://www.copernicus.eu) ed ESA, per i dati Sentinel-2 e EU-DEM
- AGEA (Agenzia per le Erogazioni in Agricoltura), per i voli 2020 alla base del DBGT

### Software
- [Python](https://www.python.org) (PSF License)
- [NumPy](https://numpy.org), [SciPy](https://scipy.org) (BSD)
- [Pillow](https://python-pillow.org) (MIT-CMU)
- [Shapely](https://shapely.readthedocs.io) (BSD) e [GEOS](https://libgeos.org) (LGPL)
- [pyproj](https://pyproj4.github.io/pyproj/) (MIT) e [PROJ](https://proj.org) (MIT)
- [pyshp](https://github.com/GeospatialPython/pyshp) (MIT)
- [ModernGL](https://github.com/moderngl/moderngl) (MIT) — anteprime e atlante degli alberi
- [uv](https://github.com/astral-sh/uv) (MIT / Apache 2.0)

### Simulatore
- **Assetto Corsa** — © Kunos Simulazioni / 505 Games. La pista è un contenuto amatoriale non
  ufficiale, non affiliato né approvato da Kunos Simulazioni.
- **Custom Shaders Patch** (CSP) — usata per illuminazione ed effetti (`extension/ext_config.ini`).

### Sviluppo
Codice scritto con l'assistenza di [Claude Code](https://claude.com/claude-code) (Anthropic).
