# Riprodurre la pista "Alle sorgenti" da una traccia GeoJSON

Guida operativa per un agente (o una persona) che deve rigenerare **esattamente** questa pista per
Assetto Corsa (AC), oppure produrne una equivalente a partire da un'altra traccia GeoJSON.
Tutto il lavoro è fatto da script Python in questo repository; non serve nessun editor 3D.

Risultato: cartella `alle_sorgenti/` pronta da copiare in `assettocorsa/content/tracks/`, con tre layout
sulla stessa geometria:

| layout | tipo | cosa fa |
|---|---|---|
| `andata` | A2B | dalla partenza (inizio del GeoJSON) all'arrivo, strada chiusa da guardrail ai due capi |
| `ritorno` | A2B | lo stesso percorso al contrario |
| `circuito` | giro chiuso | andata → giro della rotonda finale → ritorno → giro della rotonda iniziale; linea AI per le gare |

---

## 1. Due modi di usare questa guida

- **Rigenerare la pista identica**: usa i dati già versionati in `dati/` (DEM, OSM, edifici, satellite,
  texture, atlante alberi) e salta la sezione 4. Vai direttamente alla sezione 5.
  I dati scaricati oggi sarebbero diversi (OSM e Overture cambiano nel tempo), quindi **non riscaricarli**.
- **Nuova traccia**: segui tutte le sezioni; i comandi di download ricavano i riquadri dalla traccia.

## 2. Prerequisiti

- Linux con Python ≥ 3.11 e [`uv`](https://docs.astral.sh/uv/) (le dipendenze si installano al volo con `uv run --with`).
- `curl`, `zip`.
- Dipendenze Python: `numpy scipy pillow shapely` (build), `moderngl` (anteprime e atlante alberi,
  serve un driver EGL/OpenGL), `overturemaps` (solo per scaricare gli edifici),
  `pyshp pyproj` (solo per convertire gli edifici della Regione Lazio, §4.2).
- Accesso a Internet per i download della sezione 4.
- RAM: la build usa alcuni GB; dura circa 5–10 minuti.

Ambiente consigliato (una volta sola):

```bash
uv venv venv && VIRTUAL_ENV=$PWD/venv uv pip install numpy scipy pillow shapely moderngl
```

(`venv/` non va versionato.) In alternativa ogni comando può essere eseguito con
`uv run --no-project --with numpy --with scipy --with pillow --with shapely python ...`.

## 3. File del repository

| file | ruolo |
|---|---|
| `alle_sorgenti.geojson` | traccia di ingresso: `Feature` con `LineString` (lon, lat), 482 punti, verso = andata |
| `build_track_osm.py` | **generatore principale** (tutta la pista, i tre layout, le linee AI) |
| `scarica_texture.py` | foto CC0 Poly Haven → `dati/texture/*.jpg` |
| `genera_alberi.py` | rende modelli 3D CC0 di alberi in un atlante di billboard → `dati/texture/trees_atlas.{png,json}` |
| `scarica_satellite.py` | tessere Sentinel-2 cloudless 2016 → `dati/sat/` |
| `prepara_edifici_lazio.py` | edifici reali DBGT Regione Lazio + Overture fuori da quei comuni → `dati/edifici.geojson` |
| `anteprima.py` | rendering offline del kn5 (controllo visivo) |
| `build_track.py` | prima versione storica (solo DEM, senza OSM); **non usarla** |
| `dati/dem/` | 78 tessere DEM Terrarium zoom 14 (`14_x_y.png`) |
| `dati/demfar/` | 35 tessere DEM Terrarium zoom 12 per l'orizzonte |
| `dati/osm.json` | estratto Overpass (5464 elementi, base OSM 2026-11-01) |
| `dati/overture/buildings.geojson` | edifici Overture Maps (release 2026-10-21.0) |
| `dati/lazio/dbgt2020/<Comune>/` | unità volumetriche (`UN_VOL`) del DBGT 2020 Regione Lazio per Castrocielo, Esperia, Pontecorvo, Roccasecca |
| `dati/lazio/comuni.geojson` | confini di quei 4 comuni (WFS geoportale, `geonode:limiti_comunali`) |
| `dati/edifici.geojson` | edifici usati dalla build (uscita di `prepara_edifici_lazio.py`) |
| `dati/sat/` | 315 tessere satellitari zoom 14 (`14_x_y.jpg`) |
| `dati/texture/` | foto CC0 + atlante alberi (i modelli grezzi in `dati/modelli/` non sono versionati) |
| `alle_sorgenti/` | output: solo i file piccoli sono versionati; `*.kn5` e `*.ai` sono in `.gitignore` e stanno nella Release GitHub |

## 4. Scaricare i dati (solo per una traccia nuova)

Requisiti della traccia: GeoJSON `Feature`, `FeatureCollection` (si usa la prima feature) o geometria
nuda, di tipo `LineString` o `MultiLineString`, coordinate `[lon, lat]`, **ordinata nel senso
dell'andata**, che segua strade esistenti in OpenStreetMap (il generatore abbina ogni punto a una
strada OSM per larghezza, ponti e gallerie). I nomi dei file in `dati/` codificano zoom e tessera e
vanno rispettati.

### 4.1 DEM (Terrarium, AWS Open Data) e OSM (Overpass)

Riquadro = estremi della traccia ± 0.02° (DEM dettagliato e OSM); orizzonte = ± 0.14° a zoom 12.

```bash
mkdir -p dati/dem dati/demfar
python3 - <<'EOF'
import json, math
c = json.load(open('alle_sorgenti.geojson'))['geometry']['coordinates']
lo = [p[0] for p in c]; la = [p[1] for p in c]
def tiles(m, z, out):
    bb = (min(la) - m, min(lo) - m, max(la) + m, max(lo) + m)
    def t(lat, lon):
        n = 2 ** z
        return int((lon + 180) / 360 * n), int((1 - math.asinh(math.tan(math.radians(lat))) / math.pi) / 2 * n)
    x0, y1 = t(bb[0], bb[1]); x1, y0 = t(bb[2], bb[3])
    return "\n".join(f"url = https://s3.amazonaws.com/elevation-tiles-prod/terrarium/{z}/{x}/{y}.png\n"
                     f"output = {out}/{z}_{x}_{y}.png" for x in range(x0, x1 + 1) for y in range(y0, y1 + 1)), bb
s, bb = tiles(0.02, 14, "dati/dem"); open("tiles.txt", "w").write(s)
s, _ = tiles(0.14, 12, "dati/demfar"); open("tiles_far.txt", "w").write(s)
q = f"""[out:json][timeout:180];
(
 way["building"]({bb[0]},{bb[1]},{bb[2]},{bb[3]});
 way["landuse"]({bb[0]},{bb[1]},{bb[2]},{bb[3]});
 relation["landuse"]({bb[0]},{bb[1]},{bb[2]},{bb[3]});
 way["natural"~"wood|scrub|water|tree_row|grassland|heath|bare_rock"]({bb[0]},{bb[1]},{bb[2]},{bb[3]});
 relation["natural"~"wood|scrub|water"]({bb[0]},{bb[1]},{bb[2]},{bb[3]});
 node["natural"="tree"]({bb[0]},{bb[1]},{bb[2]},{bb[3]});
 way["highway"]({bb[0]},{bb[1]},{bb[2]},{bb[3]});
 way["waterway"~"river|stream|canal"]({bb[0]},{bb[1]},{bb[2]},{bb[3]});
 way["barrier"~"guard_rail|wall|retaining_wall"]({bb[0]},{bb[1]},{bb[2]},{bb[3]});
);
out geom;"""
open("q.txt", "w").write(q)
print("bbox OSM/DEM (S, W, N, E):", bb)
EOF
curl -s -K tiles.txt && curl -s -K tiles_far.txt
curl -s -o dati/osm.json --data-urlencode data@q.txt https://overpass-api.de/api/interpreter
rm tiles.txt tiles_far.txt q.txt
```

`out geom` è obbligatorio: il generatore legge la geometria inline (`"geometry"`) di way e membri delle
relation. Se overpass-api.de è sovraccarico usare `https://overpass.kumi.systems/api/interpreter`.

### 4.2 Edifici Overture Maps

Riquadro un po' più largo della traccia (qui lon 13.575–13.725, lat 41.355–41.575, cioè ± ~0.035°):

```bash
mkdir -p dati/overture && cd dati/overture
uv run --no-project --with overturemaps overturemaps download \
    --bbox=13.575,41.355,13.725,41.575 -f geojson --type=building -o buildings.geojson
cd ../..
```

Facoltativo: senza `--buildings` il generatore usa gli edifici OSM (meno completi).

**Edifici reali della Regione Lazio** (Database Geotopografico 2020, voli AGEA 2020, CC BY 4.0, attribuzione
"Regione Lazio" scritta automaticamente in `CREDITS.md`). Nei comuni attraversati dal percorso sostituiscono
quelli Overture: piante esatte e altezze misurate.

1. Dal browser, https://geoportale.regione.lazio.it/cartografia/files/2020_DBGT_5K_SHP/ (un archivio per comune):
   scaricare gli zip dei comuni attraversati in `comuni/` (in `.gitignore`, ~100–150 MB l'uno).
   Il file browser richiede una sessione: scaricare a mano, non con script.
   Comuni attraversati: si ricavano dal WFS `https://geoportale.regione.lazio.it/geoserver/ows`,
   layer `geonode:limiti_comunali` (qui: Castrocielo, Esperia, Pontecorvo, Roccasecca; Aquino, sfiorato
   per pochi metri, escluso).
2. Estrarre solo le unità volumetriche e convertire:

```bash
for c in Castrocielo Esperia Pontecorvo Roccasecca; do
  unzip -oq comuni/$c.zip "$c/UN_VOL.*" -d dati/lazio/dbgt2020
done
uv run --no-project --with pyshp --with shapely --with pyproj --with numpy python prepara_edifici_lazio.py \
    dati/lazio/dbgt2020 dati/lazio/comuni.geojson dati/overture/buildings.geojson dati/edifici.geojson
# DBGT Lazio: 22292 edifici, 30956 prismi ...; Overture: tenuti 5410 di 23410
```

`UN_VOL` (EPSG:25833): `UN_VOL_AV` altezza, `UN_VOL_QE` quota del tetto, `CEDIUV` edificio di appartenenza,
`UN_VOL_POR` = `01` fuori terra (le altre porzioni sono scartate). Altezza di ogni unità = `QE` − quota del
suolo più alta dell'edificio (max `QE − AV`): le unità dello stesso edificio hanno tetti coerenti. Unità
sovrapposte → prismi disgiunti (vince la più alta); buchi tagliati (il generatore usa solo l'anello esterno).
Nel generatore le unità con lo stesso `group` hanno base comune (terreno più alto sotto l'intero edificio),
stessa facciata e altezza esatta (non arrotondata a piani da 3 m).

### 4.3 Satellite, texture, alberi

```bash
python3 scarica_satellite.py alle_sorgenti.geojson          # margine 10 km, zoom 14 → dati/sat/
python3 scarica_texture.py                               # foto 2K Poly Haven → dati/texture/
uv run --no-project --with numpy --with pillow --with moderngl python genera_alberi.py
```

- Satellite: **solo il layer 2016** di EOX (CC BY 4.0); gli anni successivi sono CC BY-NC-SA, non usarli.
  L'attribuzione è scritta automaticamente in `CREDITS.md` e nella descrizione dei layout.
- Texture: elenco asset in `scarica_texture.py` (es. `asphalt_04`, `concrete_wall_008`, `sparse_grass`...).
  Se una foto manca, il generatore usa una texture procedurale equivalente.
- Alberi: 8 varianti (latifoglie, jacaranda, cipresso, ulivo, conifera, macchia) da modelli glTF Poly
  Haven, atlante 4×2 celle 1024 px. Se l'atlante manca si usa un atlante procedurale 2×2.

## 5. Generare la pista

Comando esatto usato per la versione corrente (3.0):

```bash
PYTHONHASHSEED=0 uv run --no-project --with numpy --with scipy --with pillow --with shapely python build_track_osm.py alle_sorgenti.geojson OUT \
    --dem dati/dem --dem-far dati/demfar --osm dati/osm.json \
    --buildings dati/edifici.geojson --vscale 2 --sat dati/sat
```

- `OUT` è la cartella di destinazione; la pista viene scritta in `OUT/alle_sorgenti/` (`--name`).
  Il titolo (`--title`) predefinito è "Alle sorgenti", l'autore (`--author`) "Buon-Omba".
- Le `preview.png` dall'alto si rendono dopo la build, una per layout, con `anteprima.py` (argomento `top:LAYOUT`).
- Per un'altra traccia passare anche `--name` e `--title`.
- `PYTHONHASHSEED=0`: le texture procedurali di ripiego usano `hash(nome)`, che in Python è casuale per
  processo; fissarlo rende la build ripetibile bit per bit. Tutto il resto usa
  `np.random.default_rng(42)` ed è deterministico.

Opzioni (default tra parentesi):

| opzione | significato |
|---|---|
| `--vscale` (1) | esagerazione verticale del rilievo vicino alla strada; **usato 2** |
| `--vscale-far` (1) | esagerazione delle montagne sullo sfondo (transizione tra 250 e 1500 m dalla strada) |
| `--max-grade` (14) | pendenza massima della strada in %; i tratti più ripidi diventano trincee/rilevati |
| `--width-scale` (1.2705) | allargamento della carreggiata OSM (qui → 7.5 m) |
| `--max-trees` (70000) | numero massimo di alberi |
| `--buildings` | GeoJSON edifici (Overture, o `dati/edifici.geojson` con DBGT Lazio) invece di quelli OSM |
| `--sat` | colori reali di terreno e orizzonte dal satellite |
| `--dem-far` | orizzonte fino a 9 km dalla strada con fisica |

### 5.1 Log atteso (verifica che la build sia identica)

Con i dati del repository il log deve contenere questi valori:

```
esagerazione verticale x2 vicino alla strada, x1 sullo sfondo (riferimento 50 m)
campioni abbinati a OSM: 100%
tipi di strada lungo il percorso: {'unclassified': '5.3 km', 'primary': '4.6 km', 'tertiary': '12.2 km', 'residential': '1.2 km'}
ponti: 444 m, gallerie: 0 m          (8 ponti: 1418-1460, 5546-5614, 7650-7734, 8568-8668, 13268-13368, 14608-14632, 19638-19656, 22290-22298 m)
pendenza limitata a 14%: scostamento dal terreno max 9.6 m ...
dislivello: 175 m, pendenza max ~13.3%
rotonda A: quota 154.3 m, distanza dal resto della strada 150 m
rotonda B: quota 179.8 m, distanza dal resto della strada 148 m
edifici: 36170 (scartati 184 vicini alla strada, 10 duplicati sovrapposti)
margine strada-terreno: min 0.22 m, punti con terreno sopra l'asfalto: 0
margine banchina-terreno: min 0.04 m, punti con terreno sopra la banchina: 0
rotonda A: 945 triangoli, margine asfalto-terreno min 0.22 m
ponti: 8 con spalle, 12 pile
curve lente (R < 45 m): 26, cartelli (due sensi): 83
catarifrangenti: 1892
alberi: 69382
mesh: 6685, kn5: 353 MB
  layout andata: Alle sorgenti (andata), 23.22 km, linea AI 15481 punti / 23.25 km
  layout ritorno: Alle sorgenti (ritorno), 23.22 km, linea AI 15481 punti / 23.25 km
  layout circuito: Alle sorgenti (circuito), 46.84 km, linea AI 31215 punti / 46.89 km
```

Controlli che **devono** valere anche per una traccia nuova: "punti con terreno sopra l'asfalto: 0",
"punti con terreno sopra la banchina: 0", margini rotonda > 0, nessun messaggio
"ATTENZIONE: rotonda ... troppo vicina alla strada" (se compare, la rotonda si sovrappone alla strada:
la traccia torna indietro vicino al capo e va scelta un'altra posizione), e nessuna `AssertionError`
(`KN5.save` rifiuta nomi di nodo duplicati).

### 5.2 Output

```
alle_sorgenti/
  alle_sorgenti.kn5                 geometria comune (~353 MB): strada, rotonde, terreno, orizzonte, edifici, alberi, ...
  alle_sorgenti_<layout>.kn5        per layout: partenza/box (dummy AC_*), arrivo, sbarramenti (solo A2B)
  models_<layout>.ini            alle_sorgenti.kn5 + alle_sorgenti_<layout>.kn5
  <layout>/data/surfaces.ini     ROAD, SHOULDER, GRASS (mai WALL, vedi §7)
  <layout>/data/{map.ini,lighting.ini,ideal_line.ai}
  <layout>/map.png
  <layout>/ai/fast_lane.ai       linea AI con griglia spaziale
  ui/<layout>/{ui_track.json,outline.png,preview.png}
  extension/ext_config.ini       Custom Shaders Patch: GrassFX, fari dell'arrivo di notte
  CREDITS.md
```

## 6. Come funziona il generatore (`build_track_osm.py`, funzione `main`)

Coordinate: proiezione equirettangolare locale attorno al centro della traccia; `x` = est,
`z` = sud (−nord), `y` = quota. `side = cross(up, avanti)` è la **sinistra** del senso di andata
(convenzione usata ovunque: cartelli, catarifrangenti, rotonde, corsie AI).

1. **Tracciato in pianta**: ricampionamento a 2 m (`STEP`), gaussiana σ 6 m, ricampionamento.
2. **Abbinamento OSM**: per ogni campione, la strada carrabile più vicina entro 12 m con direzione
   concorde (|cos| > 0.85) → larghezza (`width`, `lanes`×3 m o tabella `ROAD_W`), `bridge`, `tunnel`.
   Larghezza lisciata (σ 40 m), limitata a 4.5–9 m, × `--width-scale`.
3. **Profilo altimetrico**: DEM (gaussiana 1.2 px) con esagerazione `--vscale` attorno alla quota minima
   del percorso; ponti/gallerie (+10 m di spalle) interpolati linearmente; gaussiana σ 35 m;
   limite di pendenza (media degli inviluppi lipschitziani, al 95% del limite) + gaussiana σ 15 m;
   **ultimi 40 m a ogni capo con pendenza che cala linearmente a zero** (raccordo con le rotonde piane);
   quote riportate a min = 5 m.
4. **Rotonde ai due capi** (geometria comune): centro a 12 m + 32 m oltre l'estremità nella direzione
   della strada; poligono = rettangolo largo quanto la carreggiata ∪ disco R 32 m, chiusura morfologica
   (buffer +12/−12 m) per i raccordi, tagliato al piano della fine strada; isola R 20 m (corsia 12 m).
   L'asfalto ha un colmo di 4 cm che si raccorda a zero nei primi 8 m (continuità con la carreggiata).
5. **Funzione terreno `H(x, z)`**: per ogni punto la "zona spianata" più vicina (strada o rotonda):
   sotto l'asfalto −0.35 m, a 2.5 m dal bordo −0.10 m (`ROAD_DROP`), poi raccordo smoothstep in 35 m
   verso il DEM; isola delle rotonde piana a −0.10; sotto i ponti terreno naturale, sempre ≥ 3 m sotto
   l'impalcato. `mesh_h` restituisce la quota esatta della mesh triangolata (per appoggiare oggetti).
6. **Classi del suolo**: raster a 4 m da landuse/natural OSM (prato, campo, bosco, urbano, acqua,
   macchia, frutteto), edifici, strade; le rotonde sono dipinte a prato.
7. **Terreno**: griglia 4 m entro 70 m dalla strada e attorno alle rotonde, 20 m fino a 1700 m,
   bordi tra le due risoluzioni interpolati (niente buchi); orizzonte 150 m fino a 9 km con fisica e muro
   perimetrale invisibile. Con `--sat`: materiale `ksMultilayer_objsp` per blocco da 1 km, mappa colore
   256 px dal satellite (rapporto rispetto al colore medio della classe) × foto di dettaglio.
8. **Strada**: due falde per blocco da 500 m (`1ROAD_<n>_0/1`), segnaletica nella texture; banchine
   1.6 m (`1SHOULDER_verge*`), ghiaia senza sporco sulle gomme.
9. **Ponti**: sezione per lato = marciapiede fisico 0.6 m (`1SHOULDER_bridgewalk*`), parapetto
   0.85 m (faccia interna, cimasa, faccia esterna, gocciolatoio), fianco della soletta fino a −1.2 m
   (`DECK`) e intradosso; collisione = lastra invisibile; spalle (blocco 5.5 m sotto i due capi) e pile
   ogni ~24 m (fusto a setto + pulvino); UV in metri (`CONC_TILE` = 2.5 m).
10. **Strade laterali** (asfalto o sterrato) appoggiate al terreno, tagliate vicino alla strada e alle rotonde.
11. **Guardrail** (`rail_geometry`): a 1.5 m dal bordo, lama a doppia onda + retro, paletti ogni 4 m,
    collisione a lastra chiusa 0.3 m; su tutta la strada (tranne ponti e interno dei tornanti troppo
    stretti), fino alle estremità, dove continua lungo il bordo esterno delle rotonde; anello attorno
    all'isola. Rotonde: asfalto triangolato (Delaunay su bordi infittiti a 1.5 m + griglia interna 3 m, scartati i
    triangoli col baricentro fuori dal poligono),
    banchine, linea bianca a 30 cm dai bordi, 1 cipresso + 7 ulivi sull'isola.
12. **Cartelli** 200/100/50 m prima delle curve con R < 45 m, per entrambi i sensi; **catarifrangenti** ogni 24 m (bianchi a sinistra, rossi a destra).
13. **Edifici** DBGT Regione Lazio (4 comuni) + Overture/OSM: scartati se a meno di 2.5 m oltre il bordo strada o vicini alle rotonde,
    deduplicati; facciate a piani interi (8 stili), tetti a padiglione o piani; collisione invisibile per
    cella da 250 m, escluse le pareti condivise.
14. **Alberi**: densità per classe, solo entro 350 m (più radi fino a 1600 m), mai sulla strada/acqua/edifici/rotonde.
15. **Layout** (`layout_kn5`):
    - A2B: `AC_AB_START` e `AC_TIME_0` a 60 m, `AC_AB_FINISH` 100 m prima della fine (spazio per
      frenare), 4 box a 45/35/25/15 m sfalsati, portale "ARRIVO" con fari, e **sbarramenti**: guardrail
      trasversali 1 m oltre ciascun capo della strada (`1WALL_endbarrier_A/B`), con le testate sul
      guardrail della rotonda.
    - Circuito: nessuno sbarramento; `AC_TIME_0` sul lato della rotonda A opposto all'innesto (la strada
      è a doppio senso: un traguardo sulla strada verrebbe attraversato due volte per giro),
      `AC_TIME_1` sul lato opposto della rotonda B; griglia di 4 posti dietro il traguardo, sfalsati tra
      corsia interna ed esterna. Senso di marcia sulle rotonde antiorario (isola a sinistra).
16. **Linee AI** (`ai_lines` + `write_ai`, formato in §8): A2B sull'asse della strada con bordi =
    carreggiata; circuito sulla corsia di destra di ciascun senso (a metà della semicarreggiata, bordi =
    mezzeria e bordo asfalto), sull'asse della corsia delle rotonde, con raccordi agli innesti
    (gaussiana σ 7 m pesata entro 30 m dagli spigoli).
17. Scrittura: `alle_sorgenti.kn5`, file comuni (`ext_config.ini`, `CREDITS.md`), e per ogni layout kn5,
    `models_*.ini`, `data/`, mappa, UI, `ai/fast_lane.ai`, `data/ideal_line.ai` (senza griglia).

## 7. Regole di Assetto Corsa imparate a caro prezzo (non cambiarle)

- **Fisica per nome**: le mesh fisiche hanno nome che inizia con `1ROAD`, `1SHOULDER`, `1GRASS`, `1WALL`
  (numero + chiave di `surfaces.ini`). **Nomi duplicati = collisioni perse**: `KN5.save` li rifiuta.
- **Non definire `WALL` in `surfaces.ini`**: è la chiave interna dei muri; ridefinita, le mesh `1WALL`
  non fermano più l'auto.
- **Collisioni come lastre chiuse** (`solid_slab`): due facce parallele distanti 0.3–2 m con normali
  verso l'esterno. Una faccia singola si attraversa da un lato (la fisica di AC orienta le facce al
  contrario della grafica); due facce complanari opposte rendono la collisione inaffidabile.
  Mai triangoli fisici coincidenti (testate solo alle estremità reali).
- **Mesh invisibili ma fisiche**: `isRenderable = 0`, ma `isVisible` sempre 1 (con `isVisible = 0` AC
  le esclude dalla fisica); in più materiale `ksPerPixelAT` con texture trasparente.
- **Grafica e collisione separate** per edifici, guardrail, parapetti: la grafica non è fisica.
- **UV piccole**: `KN5.save` sottrae la parte intera minima delle UV di ogni mesh; con UV di migliaia
  le texture risultano sgranate.
- **Mesh < 65 000 vertici** (indici a 16 bit): `Batch` le divide.
- **Texture DDS** DXT1/DXT5 con catena completa di mipmap (`write_dds`).
- **Più kn5 per layout** (`models_<layout>.ini`): sbarramenti e piloni del portale (`1WALL_*`) stanno nel
  kn5 del layout, assumendo che AC legga la fisica da tutti i kn5 elencati (da confermare in gioco per gli
  sbarramenti).
- **Dummy** di partenza/box/cronometro: `dummy_matrix(pos, avanti)` costruisce assi x = `cross(up, avanti)`,
  y = su, z = avanti; nelle coppie di cancelli `_L` sta a sinistra del senso di marcia, `_R` a destra.

## 8. Formato `fast_lane.ai` (verificato sui file Kunos di Imola e Brands Hatch e su 135 piste installate)

Little-endian:

1. header `int32 × 4`: `7, n, 0, 0`
2. `n` punti: `float32 x, y, z, progressiva (m dal primo punto)`, `int32 indice`
3. `int32 n`, poi `n` blocchi di 18 `float32`: velocità (m/s), gas, freno, accelerazione laterale,
   raggio, distanza dal bordo sinistro, dal bordo destro, camber, verso della curva (±1, segno di
   `cross(avanti_i−6, avanti_i+6).y`), normale x/y/z, distanza dal punto successivo, direzione x/y/z,
   tag (0), pendenza (= direzione.y)
4. griglia spaziale (facoltativa: alcune piste mod hanno solo `int32 0`): `int32 1`, `float32 maxX, 0, maxZ`,
   `float32 minX, 0, minZ` (= riquadro dei punti ± 350 m), `int32 K`, `float32 10.0` (lato cella),
   `int32 nx`; poi per ogni colonna x: `int32 nz` e per ogni cella `int32 K` + `K` indici dei punti più
   vicini al centro della cella, ordinati per distanza. Kunos usa K = 10; qui K = 16 per il circuito,
   così ogni cella della strada a doppio senso contiene punti di entrambe le corsie.

Passo dei punti 1.5 m (Kunos ~1.6 m). Velocità/gas/freno sono indicativi (AC calcola comunque il
comportamento dell'AI dalla geometria). `ideal_line.ai` = stesso file senza griglia.
I file risultano grandi (54–85 MB) perché la griglia copre l'intero riquadro della traccia.

Verifiche fatte (da ripetere): rilettura con lo stesso parser usato sui file Kunos fino all'ultimo
byte; `AC_START_0` a < 3 m dalla linea e con direzione concorde (prodotto scalare 1.00) in tutti i
layout; nel circuito offset laterale −2.2…−1.5 m all'andata e +1.5…+2.2 m al ritorno rispetto all'asse.

## 9. Controllo visivo (`anteprima.py`)

```bash
uv run --no-project --with numpy --with pillow --with moderngl python anteprima.py OUT/alle_sorgenti/alle_sorgenti.kn5+OUT/alle_sorgenti/alle_sorgenti_circuito.kn5 shot.png "500,-3000,s5580,X:Y:Z:TX:TY:TZ"
```

Inquadrature separate da virgole: `N` vista pilota alla progressiva N m, `-N` vista aerea, `sN` vista
laterale (ponti), `ex:ey:ez:tx:ty:tz` camera libera. Le coordinate delle rotonde: centro =
estremità della strada + 44 m nella direzione della strada (per questa traccia ~(−1201, 154, −9205)
e ~(−2939, 180, 7369)). Da controllare: terreno mai sopra l'asfalto, sbarramenti presenti solo nei
layout A2B, portale sulla rotonda A nel circuito, ponti con pile e intradosso.

## 10. Installazione e pubblicazione

```bash
AC=<cartella di Assetto Corsa>
cp -r OUT/alle_sorgenti "$AC/content/tracks/"
```

I file generati grandi (kn5, `.ai`) non sono versionati: ogni build pubblicata va in una Release del repository.

```bash
(cd OUT && zip -q -r -9 ../alle_sorgenti.zip alle_sorgenti)
gh release create vX.Y alle_sorgenti.zip --title "..." --notes "..."
rm alle_sorgenti.zip
```

La pista è distribuita con The Unlicense (`LICENSE`); i dati di terzi mantengono le loro licenze (`ATTRIBUTIONS.md`).

## 11. Limiti noti

- Non c'è `pit_lane.ai`: in gara disattivare i pit stop obbligatori.
- Circuito su strada a doppio senso: l'AI tiene la propria corsia (sorpassi limitati sulla strada,
  più spazio sulle rotonde); i frontali sono possibili se qualcuno invade l'altra corsia. Se in gara
  le classifiche saltano o l'AI si gira, la causa è l'aggancio alla corsia opposta (corsie a 3.75 m):
  soluzione possibile, uno spartitraffico centrale (corsie da 3.75 m).
- Le linee AI e gli sbarramenti sono stati verificati offline (formato, geometria, rendering), non
  ancora in gioco.
- I dati OSM/Overture/DEM sono quelli di novembre 2026: riscaricarli produce una pista diversa.
