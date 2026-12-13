---
title: "One Earth, Many Representations: Why Geospatial Data Needs More Than One Format"
description: GeoTIFF, COG, Zarr, NetCDF, GeoParquet, GeoJSON and STAC each solve a different problem. Here is what happens when you need all of them in the same platform — and what actually gets lost when you convert between them.
topic: "Geospatial formats"
theme: "Data trust & interoperability"
tags: [geospatial, earth-observation, data-engineering, cloud-native-geo]
---

Imagine you're building an environmental monitoring platform for a city.

A satellite provider hands you a GeoTIFF of vegetation reflectance over Bengaluru. A climate research group shares a NetCDF file with daily temperature going back ten years. A conservation dataset arrives as GeoJSON — lake boundaries, monitoring stations, land parcels. Another provider exposes thousands of satellite acquisitions through a STAC catalog. And a government agency has observation records for 2,000 stations in GeoParquet.

They all describe the same physical world.

**You might be thinking: can't we just convert everything into one format and move on?**

It sounds reasonable. One format would simplify ingestion, storage, querying and processing.

But a satellite image, a multidimensional climate dataset and a table of geographical features aren't different versions of the same data. They have different structures, different access patterns, and different requirements for preserving what the data actually means.

A format designed to store an image efficiently isn't the right tool for querying millions of vector features. A format designed for multidimensional scientific arrays doesn't automatically solve the problem of discovering those arrays across different providers.

And converting between them is not always a neutral operation. Let's break it down!

---

## Contents
{:.no_toc}

* TOC
{:toc}

## First: There Are Three Shapes of Geospatial Data

Before worrying about formats, it helps to understand that geospatial data comes in fundamentally different shapes. Same Bengaluru lake — three representations:

<div class="gss-shape" role="region" aria-label="Same location in three data models — select a tab to compare">
<style>
.gss-shape{background:var(--sheet,#fbfbf7);border:1px solid var(--sheet-line,#d9ddd3);border-radius:4px;padding:1.25rem;margin:1.5rem 0;font-family:'Overpass','Segoe UI',system-ui,sans-serif}
.gss-tabs{display:flex;gap:.4rem;flex-wrap:wrap;margin-bottom:1rem}
.gss-tab{padding:.3rem .75rem;border:1px solid var(--sheet-line,#d9ddd3);background:white;color:var(--sheet-muted,#4b5650);cursor:pointer;font-size:.8rem;font-weight:600;border-radius:3px;transition:background .15s,color .15s,border-color .15s}
.gss-tab[aria-selected=true]{background:var(--leaf,#2f6332);color:white;border-color:var(--leaf,#2f6332)}
.gss-tab:hover:not([aria-selected=true]){background:var(--slip,#e4eedd);border-color:var(--sheet-line,#b0bfaa)}
.gss-panel{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
@media(max-width:600px){.gss-panel{grid-template-columns:1fr}}
.gss-code{background:white;border:1px solid var(--sheet-line,#d9ddd3);border-radius:3px;padding:.75rem;font-family:monospace;font-size:.73rem;line-height:1.6;color:var(--sheet-ink,#1d231f);white-space:pre;overflow-x:auto;margin:0}
.gss-meta dt{font-weight:700;color:var(--sheet-muted,#4b5650);font-size:.7rem;text-transform:uppercase;letter-spacing:.04em;margin-top:.6rem;margin-bottom:.15rem}
.gss-meta dd{margin:0;font-size:.82rem;color:var(--sheet-ink,#1d231f)}
.gss-lbl{font-size:.7rem;color:var(--sheet-muted,#4b5650);font-weight:700;text-transform:uppercase;letter-spacing:.04em;margin-bottom:.5rem;margin-top:0}
.gss-note{font-size:.72rem;color:var(--sheet-muted,#4b5650);margin-top:.75rem;font-style:italic}
</style>
<div class="gss-tabs" role="tablist">
  <button class="gss-tab" role="tab" aria-selected="true" onclick="gssShow(0,this)">Raster</button>
  <button class="gss-tab" role="tab" aria-selected="false" onclick="gssShow(1,this)">Vector</button>
  <button class="gss-tab" role="tab" aria-selected="false" onclick="gssShow(2,this)">N-D Array</button>
</div>
<div id="gss-panel"></div>
<p class="gss-note">Coordinates, values and attributes are illustrative.</p>
<script>
(function(){
var panels=[
{code:'     easting   e+500m  e+1000m  e+1500m\nnorthing +------+------+------+------+\n         | 0.21 | 0.34 | 0.38 | 0.29 |\n n+500m  +------+------+------+------+\n         | 0.19 | 0.41 | 0.45 | 0.31 |\n n+1000m +------+------+------+------+\n         | 0.18 | 0.37 | 0.42 | 0.28 |\n         +------+------+------+------+',
meta:[['Format','GeoTIFF / COG'],['CRS','EPSG:32643 (UTM 43N, covers Bengaluru)'],['Pixel size','10 m x 10 m (Sentinel-2 Band 8)'],['Value meaning','NIR surface reflectance x 10000 + 1000'],['Nodata','DN=0 marks pixels outside scene boundary']]},
{code:'{\n  "type": "Feature",\n  "geometry": {\n    "type": "Polygon",\n    "coordinates": [[\n      [77.65, 12.90], [77.68, 12.90],\n      [77.68, 12.88], [77.65, 12.88],\n      [77.65, 12.90]\n    ]]\n  },\n  "properties": {\n    "name": "example lake",\n    "area_ha": 285.0,\n    "water_quality": "moderate"\n  }\n}',
meta:[['Format','GeoJSON / GeoParquet'],['CRS','WGS84 lon/lat (GeoJSON requires this per RFC 7946)'],['Geometry','Polygon boundary'],['Attributes','Any properties per feature'],['Query pattern','Filter by attribute or spatial predicate']]},
{code:'dimensions:\n  time  = 3650  # daily 2016-2025\n  lat   = 500   # 0.01 deg spacing\n  lon   = 500   # 0.01 deg spacing\n\nvariables:\n  float temperature(time, lat, lon)\n    :standard_name = "air_temperature"\n    :units         = "K"\n    :cell_methods  = "time: mean"',
meta:[['Format','NetCDF + CF / Zarr'],['CRS','Geographic (lat/lon)'],['Array shape','(3650, 500, 500) = 912 M values'],['Key metadata','standard_name, units, cell_methods'],['Chunk strategy','Design choice -- see Zarr section']]}
];
function gssShow(i,btn){
  document.querySelectorAll('.gss-tab').forEach(function(t){t.setAttribute('aria-selected','false');});
  btn.setAttribute('aria-selected','true');
  var p=panels[i],meta='';
  p.meta.forEach(function(kv){meta+='<dt>'+kv[0]+'</dt><dd>'+kv[1]+'</dd>';});
  document.getElementById('gss-panel').innerHTML=
    '<div class="gss-panel">'+
      '<div><p class="gss-lbl">Representation</p><pre class="gss-code">'+p.code+'</pre></div>'+
      '<div><p class="gss-lbl">What this tells you</p><dl class="gss-meta">'+meta+'</dl></div>'+
    '</div>';
}
window.gssShow=gssShow;
gssShow(0,document.querySelector('.gss-tab'));
})();
</script>
</div>

Here's the first thing worth locking in: **the shape of the data should drive the format choice**, not the other way around.

---

## GeoTIFF: Putting Geography Into an Image

TIFF is a mature image format. GeoTIFF extends it by embedding geographic reference information — coordinate reference system, pixel dimensions, geographic transform, band metadata and nodata interpretation.

Without georeferencing, a pixel is just a position in an image — like a numbered seat with no stadium address.

With georeferencing, that pixel has a home on Earth: a known area, a known CRS, a physical quantity with a name and units.

**But there's an engineering problem.** A satellite scene can be 800 MB or more. Do you download the whole thing to query a 50 km region around Bengaluru?

## COG: Reading Only What You Need

Cloud Optimized GeoTIFF reorganises a GeoTIFF so it can be accessed efficiently over HTTP. The mechanisms are:

- **Internal tiling** — the raster is divided into smaller sections
- **Reduced-resolution overviews** — lower-resolution versions for display at smaller scales
- **Organised layout** — an index at the start so a reader knows where each tile lives
- **HTTP range requests** — the client requests only the byte ranges it actually needs

The result? You ask for Bengaluru. You get Bengaluru. Not the entire country.

<div class="cog-viz" role="region" aria-label="COG: how much of a Sentinel-2 scene you fetch depends on your area of interest">
<style>
.cog-viz{background:var(--sheet,#fbfbf7);border:1px solid var(--sheet-line,#d9ddd3);border-radius:4px;padding:1.25rem;margin:1.5rem 0;font-family:'Overpass','Segoe UI',system-ui,sans-serif}
.cog-btns{display:flex;gap:.4rem;margin-bottom:1rem;flex-wrap:wrap}
.cog-btn{padding:.3rem .75rem;border:1px solid var(--sheet-line,#d9ddd3);background:white;color:var(--sheet-muted,#4b5650);cursor:pointer;font-size:.8rem;font-weight:600;border-radius:3px;transition:background .15s,color .15s,border-color .15s}
.cog-btn[aria-pressed=true]{background:var(--stamp,#2a5a93);color:white;border-color:var(--stamp,#2a5a93)}
.cog-btn:hover:not([aria-pressed=true]){background:var(--slip,#e4eedd);border-color:var(--sheet-line,#b0bfaa)}
.cog-body{display:grid;grid-template-columns:auto 1fr;gap:1.5rem;align-items:start}
@media(max-width:560px){.cog-body{grid-template-columns:1fr}}
.cog-grid{display:grid;grid-template-columns:repeat(10,1.55rem);grid-template-rows:repeat(10,1.55rem);gap:2px}
.cog-cell{border-radius:2px;background:var(--slip,#e4eedd);transition:background .22s ease}
@media(prefers-reduced-motion:reduce){.cog-cell{transition:none}}
.cog-cell.fetched{background:var(--stamp,#2a5a93)}
.cog-stats dt{color:var(--sheet-muted,#4b5650);font-size:.7rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;margin-top:.8rem;margin-bottom:.15rem}
.cog-stats dd{margin:0;font-weight:600;font-size:.85rem;color:var(--sheet-ink,#1d231f)}
.cog-bar-wrap{height:8px;background:var(--slip,#e4eedd);border-radius:3px;margin-top:.5rem;overflow:hidden;width:100%;max-width:200px}
.cog-bar{height:100%;background:var(--stamp,#2a5a93);border-radius:3px;transition:width .4s ease}
@media(prefers-reduced-motion:reduce){.cog-bar{transition:none}}
.cog-note{font-size:.72rem;color:var(--sheet-muted,#4b5650);margin-top:.85rem;font-style:italic}
</style>
<div class="cog-btns" role="group" aria-label="Area of interest size">
  <button class="cog-btn" aria-pressed="true" onclick="cogShow('small',this)">Small (10 km)</button>
  <button class="cog-btn" aria-pressed="false" onclick="cogShow('medium',this)">Medium (30 km)</button>
  <button class="cog-btn" aria-pressed="false" onclick="cogShow('large',this)">Large (50 km)</button>
</div>
<div class="cog-body">
  <div><div class="cog-grid" id="cog-grid"></div></div>
  <dl class="cog-stats" id="cog-stats"></dl>
</div>
<p class="cog-note">Illustrative. Scene: 100 km x 100 km, 10 m/pixel, 4 bands (uint16) = 800 MB. Each cell = 10 km x 10 km = 8 MB. Blue = tiles fetched for the selected AOI.</p>
<script>
(function(){
var TOTAL=800,TILE=8;
var configs={small:{size:2,label:'10 km x 10 km'},medium:{size:4,label:'30 km x 30 km'},large:{size:6,label:'50 km x 50 km'}};
function cogShow(key,btn){
  document.querySelectorAll('.cog-btn').forEach(function(b){b.setAttribute('aria-pressed','false');});
  btn.setAttribute('aria-pressed','true');
  var cfg=configs[key],s=cfg.size,off=Math.floor((10-s)/2),gHTML='';
  for(var r=0;r<10;r++){for(var c=0;c<10;c++){gHTML+='<div class="cog-cell'+(r>=off&&r<off+s&&c>=off&&c<off+s?' fetched':'')+'"></div>';}}
  document.getElementById('cog-grid').innerHTML=gHTML;
  var n=s*s,mb=n*TILE,pct=Math.round(mb/TOTAL*100);
  document.getElementById('cog-stats').innerHTML=
    '<dt>Area of interest</dt><dd>'+cfg.label+'</dd>'+
    '<dt>Tiles fetched</dt><dd>'+n+' of 100 ('+pct+'%)</dd>'+
    '<dt>Data read</dt><dd>'+mb+' MB of '+TOTAL+' MB</dd>'+
    '<dt>Saving vs full download</dt><dd>'+(100-pct)+'%</dd>'+
    '<dd style="padding-top:.3rem"><div class="cog-bar-wrap"><div class="cog-bar" style="width:'+pct+'%"></div></div></dd>';
}
window.cogShow=cogShow;
cogShow('small',document.querySelector('.cog-btn'));
})();
</script>
</div>

One thing worth noting: a `.tif` extension doesn't make a file a COG. Its internal organisation and how it's served are what matter.

COG improves access efficiency — not the meaning of the measurements themselves. It's the packaging, not the science.

---

## NetCDF: When Your Data Has More Than Two Dimensions

Climate datasets rarely exist in just two spatial dimensions.

A temperature dataset might look like this:

```text
temperature(time=3650, latitude=500, longitude=500)
```

That's 912.5 million values for a single variable. Add precipitation and humidity, and representing all of this as separate rasters becomes difficult — especially when analysis involves time-series relationships between variables.

**NetCDF** was designed for this. It stores multidimensional arrays alongside metadata that describes their structure and meaning.

### CF Conventions: What the Array Actually Means

NetCDF gives us the storage model. CF (Climate and Forecast) Conventions give us the vocabulary for describing what variables represent:

- `standard_name` — the recognised physical quantity ("air_temperature")
- `units` — measurement units ("K")
- `cell_methods` — how a value represents a cell in space or time ("time: mean" for a daily average with time bounds)

That last one is subtle. A temperature value might be an instantaneous measurement or an average over a time interval. Those are not interchangeable interpretations — and `cell_methods` is how you tell them apart.

**You might be thinking:** does it really matter? It matters a lot when you join a daily average with an instantaneous observation on the same date column and wonder why your numbers don't agree.

CF Conventions 1.13 was released in December 2025. Version 1.14 is in development.

---

## Zarr: Arrays Designed for the Cloud — and Why the Chunk Shape Matters

NetCDF and Zarr are both used for multidimensional scientific data, but their storage approaches differ.

Zarr stores N-dimensional arrays as independently addressable **chunks** — think of it like slicing the whole dataset into smaller blocks that cloud storage can serve independently. The chunk layout is a design decision. And that decision changes dramatically how efficiently the dataset answers different queries.

Take the same temperature dataset: 3,650 days × 500 lat × 500 lon = 912 million values.

Two different chunking strategies solve for two different access patterns. Toggle between them and see how the number of chunks read changes:

<div class="zrr-exp" role="region" aria-label="Zarr chunk layout: how the chunk shape affects query cost">
<style>
.zrr-exp{background:var(--sheet,#fbfbf7);border:1px solid var(--sheet-line,#d9ddd3);border-radius:4px;padding:1.25rem;margin:1.5rem 0;font-family:'Overpass','Segoe UI',system-ui,sans-serif}
.zrr-sel{display:grid;grid-template-columns:1fr 1fr;gap:.4rem;margin-bottom:1rem}
.zrr-btn{padding:.45rem .7rem;border:1px solid var(--sheet-line,#d9ddd3);background:white;color:var(--sheet-muted,#4b5650);cursor:pointer;font-size:.78rem;font-weight:600;border-radius:3px;text-align:left;line-height:1.35;transition:background .15s,color .15s,border-color .15s}
.zrr-btn[aria-pressed=true]{background:var(--leaf,#2f6332);color:white;border-color:var(--leaf,#2f6332)}
.zrr-btn:hover:not([aria-pressed=true]){background:var(--slip,#e4eedd);border-color:var(--sheet-line,#b0bfaa)}
.zrr-body{display:grid;grid-template-columns:auto 1fr;gap:1.25rem;align-items:start}
@media(max-width:580px){.zrr-body{grid-template-columns:1fr}}
.zrr-vis{display:grid;gap:2px}
@keyframes zrrIn{from{opacity:0;transform:scale(0.6)}to{opacity:1;transform:scale(1)}}
.zrr-chunk{width:1.45rem;height:1.45rem;border-radius:2px}
.zrr-chunk.read{background:var(--leaf,#2f6332);animation:zrrIn .18s ease backwards}
.zrr-chunk.idle{background:var(--slip,#e4eedd)}
@media(prefers-reduced-motion:reduce){.zrr-chunk{animation:none!important}}
.zrr-stats dt{color:var(--sheet-muted,#4b5650);font-size:.7rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;margin-top:.8rem;margin-bottom:.15rem}
.zrr-stats dd{margin:0;font-size:.84rem;color:var(--sheet-ink,#1d231f);font-weight:600}
.zrr-verdict{margin-top:.6rem;font-size:.8rem;padding:.35rem .6rem;border-radius:3px;border-left:3px solid currentColor}
.zrr-verdict.good{color:var(--leaf,#2f6332);background:#f0f9f0}
.zrr-verdict.bad{color:var(--rev,#a3342a);background:#fdf4f4}
.zrr-note{font-size:.72rem;color:var(--sheet-muted,#4b5650);margin-top:.85rem;font-style:italic}
</style>
<div class="zrr-sel" role="group" aria-label="Select chunk layout and query">
  <button class="zrr-btn" aria-pressed="true" onclick="zrrShow(0,this)">Chunk A (30, 500, 500)<br>+ Query 1: time series</button>
  <button class="zrr-btn" aria-pressed="false" onclick="zrrShow(1,this)">Chunk A (30, 500, 500)<br>+ Query 2: spatial</button>
  <button class="zrr-btn" aria-pressed="false" onclick="zrrShow(2,this)">Chunk B (3650, 10, 10)<br>+ Query 1: time series</button>
  <button class="zrr-btn" aria-pressed="false" onclick="zrrShow(3,this)">Chunk B (3650, 10, 10)<br>+ Query 2: spatial</button>
</div>
<div class="zrr-body">
  <div id="zrr-vis-wrap"></div>
  <dl class="zrr-stats" id="zrr-stats"></dl>
</div>
<p class="zrr-note">Each cell represents one chunk. Cells shown are representative of the total chunk count (shown in stats). Query 1 = all 3,650 days at one lat/lon. Query 2 = one day across all 500 x 500 locations. Float32 values (4 bytes each).</p>
<script>
(function(){
/* Chunk A (30,500,500): 122 time-chunks x 1 lat x 1 lon = 122 total; chunk size = 30MB
   Chunk B (3650,10,10): 1 time x 50 lat x 50 lon = 2500 total; chunk size = 1.46MB */
var combos=[
  {cfg:'Chunk A (30, 500, 500)',q:'Query 1: time series, one point',
   total:122,read:122,fetchedMB:3660,neededKB:14,
   gridCols:10,gridRows:1,litCells:10,totalCells:10,good:false,
   note:'All 122 time-chunks must be read. Each is 30 MB. The full 500x500 spatial extent is fetched 122 times for one point.'},
  {cfg:'Chunk A (30, 500, 500)',q:'Query 2: spatial snapshot, one day',
   total:122,read:1,fetchedMB:30,neededMB:1,
   gridCols:10,gridRows:1,litCells:1,totalCells:10,good:true,
   note:'One time-chunk covers one day across the full 500x500 grid. Efficiency: 1 of 122 chunks, 1 MB needed from 30 MB read.'},
  {cfg:'Chunk B (3650, 10, 10)',q:'Query 1: time series, one point',
   total:2500,read:1,fetchedMB:1.46,neededKB:14,
   gridCols:10,gridRows:10,litCells:1,totalCells:100,good:true,
   note:'One spatial chunk covers our lat/lon point with all 3,650 time steps. Efficiency: 1 of 2,500 chunks, 14 KB needed from 1.46 MB read.'},
  {cfg:'Chunk B (3650, 10, 10)',q:'Query 2: spatial snapshot, one day',
   total:2500,read:2500,fetchedMB:3650,neededMB:1,
   gridCols:10,gridRows:10,litCells:100,totalCells:100,good:false,
   note:'All 2,500 spatial chunks must be read. Each carries all 3,650 time steps. That is 2,500 separate GETs -- exactly why Zarr v3 sharding exists.'}
];
var rm=window.matchMedia('(prefers-reduced-motion:reduce)').matches;
function zrrShow(i,btn){
  document.querySelectorAll('.zrr-btn').forEach(function(b){b.setAttribute('aria-pressed','false');});
  btn.setAttribute('aria-pressed','true');
  var c=combos[i];
  /* grid */
  var gHTML='<div class="zrr-vis" style="grid-template-columns:repeat('+c.gridCols+',1.45rem)">';
  for(var j=0;j<c.totalCells;j++){
    var isLit=j<c.litCells;
    var style=isLit&&!rm?' style="animation-delay:'+(j*0.04)+'s"':'';
    gHTML+='<div class="zrr-chunk '+(isLit?'read':'idle')+'"'+style+'></div>';
  }
  gHTML+='</div>';
  document.getElementById('zrr-vis-wrap').innerHTML=gHTML;
  /* stats */
  var fetched=c.fetchedMB>=1000?(c.fetchedMB/1000).toFixed(2)+' GB':c.fetchedMB+' MB';
  var needed=c.neededKB?c.neededKB+' KB':c.neededMB+' MB';
  var rawPct=c.neededKB?(c.neededKB/1024/c.fetchedMB*100):(c.neededMB/c.fetchedMB*100);
  var pct=rawPct<0.01?rawPct.toFixed(4)+'%':rawPct<1?rawPct.toFixed(3)+'%':rawPct.toFixed(1)+'%';
  document.getElementById('zrr-stats').innerHTML=
    '<dt>Query</dt><dd>'+c.q+'</dd>'+
    '<dt>Chunks read</dt><dd>'+c.read.toLocaleString()+' of '+c.total.toLocaleString()+'</dd>'+
    '<dt>Data fetched</dt><dd>'+fetched+'</dd>'+
    '<dt>Data needed</dt><dd>'+needed+' ('+pct+')</dd>'+
    '<dd style="padding-top:.5rem"><div class="zrr-verdict '+(c.good?'good':'bad')+'">'+c.note+'</div></dd>';
}
window.zrrShow=zrrShow;
zrrShow(0,document.querySelector('.zrr-btn'));
})();
</script>
</div>

**Zarr v3** introduced a more extensible codec model and chunk-grid definitions. One new capability is **sharding** — storing multiple inner chunks within a larger shard object. When every small chunk is a separate object in cloud storage, a large dataset can generate thousands of objects with significant operational overhead. The Zarr component above shows exactly why: with Chunk B on a spatial query, you're making 2,500 GETs.

### GeoZarr

A generic Zarr array doesn't tell a geospatial application about spatial dimensions or coordinate reference systems. GeoZarr is an active OGC Standards Working Group effort to establish those conventions. As of its mid-2026 roadmap, the specification was targeting OAB review — not yet an approved standard. Check implementation maturity before depending on it in a production system.

---

## GeoJSON and GeoParquet: When Features Meet Analytics

**GeoJSON** represents geographical features as JSON — readable, easy to exchange, supported by nearly every web mapping library.

For small feature sets and web applications, it's hard to beat. But what happens when you have 2 million station observations with multi-year attributes?

JSON is not designed for columnar analytical access.

**GeoParquet** extends Apache Parquet with geometry column encoding and spatial metadata. Parquet stores data organised around columns — an application can read only the columns it needs without scanning every row. For analytical workloads over large feature sets, that is a meaningful difference.

```text
station_id | observation_date | temperature_k | geometry
-----------------------------------------------------------
BNG_001    | 2026-11-01       | 302.5         | POINT(...)
BNG_002    | 2026-11-01       | 301.8         | POINT(...)
```

GeoParquet 1.1 is the production-ready release. GeoParquet 2.0 describes Parquet's native `GEOMETRY` and `GEOGRAPHY` logical types — but as of late 2025 the community was recommending 1.1 while engine support for the native types matures. GeoParquet 2.0 was at release candidate stage; check the [GeoParquet GitHub releases](https://github.com/opengeospatial/geoparquet/releases) for the current status before adopting it in a system that needs to exchange data reliably today.

GeoJSON and GeoParquet solve different problems. GeoJSON stays better for web applications and feature exchange. GeoParquet for analytical storage.

---

## STAC: What If You Can't Even Find the Data?

Suppose your platform now has thousands of satellite acquisitions from three providers. How do you answer:

- Which images cover this lake boundary?
- Which were acquired in the last 30 days?
- Which assets are COG format?

A file format alone can't answer this.

**STAC** (SpatioTemporal Asset Catalog) is a specification for describing and discovering geospatial assets — independent of how those assets are stored. A STAC Item describes an asset: its spatial extent, acquisition time, collection, available assets, and links to the actual data.

The raster might be a COG. The climate data might be in Zarr. The vectors might be GeoParquet. STAC describes all of them through a common catalog layer.

**Discovery and storage are separate responsibilities.** That's the core idea.

**Here's the secret:** you don't need to migrate your data to use STAC. The catalog is a description layer — it points to what already exists, wherever it lives.

STAC 1.1.0 was released in September 2024. Its key addition was a unified band construct — bringing `eo:bands` and `raster:bands` into a common metadata model so band information from different sensor types could be described consistently. The specification became an OGC Community Standard in October 2025.

---

## What Actually Gets Lost in Conversion

This is the part I keep coming back to.

A conversion can succeed technically — the file opens, the values look plausible — and still produce a dataset that means something different from the original. Here are five things that can get lost. For risks 2 and 3, toggle the switch to see the effect directly:

<div class="conv-risks" role="region" aria-label="Five conversion risks — click each to see the effect">
<style>
.conv-risks{background:var(--sheet,#fbfbf7);border:1px solid var(--sheet-line,#d9ddd3);border-radius:4px;padding:1.25rem;margin:1.5rem 0;font-family:'Overpass','Segoe UI',system-ui,sans-serif}
.conv-steps{display:flex;gap:.35rem;flex-wrap:wrap;margin-bottom:1rem}
.conv-step{padding:.3rem .7rem;border:1px solid var(--sheet-line,#d9ddd3);background:white;color:var(--sheet-muted,#4b5650);cursor:pointer;font-size:.78rem;font-weight:600;border-radius:3px;transition:background .15s,color .15s,border-color .15s}
.conv-step[aria-selected=true]{background:var(--rev,#a3342a);color:white;border-color:var(--rev,#a3342a)}
.conv-step:hover:not([aria-selected=true]){background:var(--slip,#e4eedd);border-color:var(--sheet-line,#b0bfaa)}
.conv-card{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
@media(max-width:580px){.conv-card{grid-template-columns:1fr}}
.conv-title{font-size:.9rem;font-weight:700;color:var(--sheet-ink,#1d231f);margin:0 0 .4rem}
.conv-desc{font-size:.82rem;color:var(--sheet-ink,#1d231f);line-height:1.5;margin:0}
.conv-example{background:white;border:1px solid var(--sheet-line,#d9ddd3);border-radius:3px;padding:.75rem;font-family:monospace;font-size:.73rem;line-height:1.6;color:var(--sheet-ink,#1d231f);white-space:pre;overflow-x:auto;margin:0}
.conv-lbl{font-size:.7rem;color:var(--sheet-muted,#4b5650);font-weight:700;text-transform:uppercase;letter-spacing:.04em;margin:0 0 .4rem}
.conv-warn{font-size:.8rem;padding:.4rem .65rem;border-left:3px solid var(--rev,#a3342a);background:white;color:var(--sheet-ink,#1d231f);margin-top:.6rem}
.conv-toggle-row{display:flex;align-items:center;gap:.5rem;margin-top:.8rem;font-size:.82rem;font-weight:600;cursor:pointer;color:var(--sheet-ink,#1d231f)}
.conv-toggle-row input{cursor:pointer;width:1rem;height:1rem;flex-shrink:0}
.conv-result{margin-top:.6rem;font-family:monospace;font-size:.8rem;padding:.5rem .7rem;border-radius:3px;border:1px solid var(--sheet-line,#d9ddd3);background:white;line-height:1.6}
</style>
<div class="conv-steps" role="tablist" id="conv-steps"></div>
<div id="conv-card"></div>
<script>
(function(){
var risks=[
  {label:'1. CRS',
   title:'Original coordinate reference system not preserved',
   desc:'A raster in EPSG:32643 (UTM 43N) reprojected to WGS84 looks correct, but the original CRS is gone. A later user may not know the data was reprojected, what algorithm was used, or what the original pixel boundaries were. RFC 7946 (GeoJSON) requires WGS84 lon/lat -- exporting to GeoJSON from any other CRS forces reprojection. The earlier CRS member was removed in that revision.',
   example:'Source:   EPSG:32643 (UTM 43N)\nOutput:   EPSG:4326 (WGS84)\n\nPixel value: 4234 -> 4231 after bilinear resampling\nOriginal CRS: not stored separately\n\n=> reprojection changed both the geometry\n   and the pixel value silently.',
   warn:''},
  {label:'2. Scale/Offset',
   title:'Raw stored value misread as physical measurement',
   desc:'Sentinel-2 L2A products (processing baseline 04.00+) store surface reflectance as a uint16 integer with BOA_ADD_OFFSET = -1000 (i.e., -0.1 in reflectance units). If a conversion reads the raw DN without applying the offset, the result is wrong by 10 percentage points.',
   example:'DN:              4234\nFormula (PB04+): (DN - 1000) / 10000\n                 = (4234 - 1000) / 10000\n\nToggle below to see the effect on NDVI inputs.',
   warn:'',
   toggle:{id:'conv-offset',label:'Apply BOA_ADD_OFFSET',initOn:true,
     fn:function(on){return on
       ? '<span style="color:var(--leaf,#2f6332)">Result: 0.3234 &nbsp; 32.3% NIR reflectance (correct)</span>'
       : '<span style="color:var(--rev,#a3342a)">Result: 0.4234 &nbsp; 42.3% NIR reflectance (+10 pp overestimate)</span>';}}},
  {label:'3. NoData',
   title:'Missing-value pixels enter statistics',
   desc:'DN=0 marks pixels outside the Sentinel-2 scene footprint. With BOA_ADD_OFFSET applied, DN=0 represents -0.1 reflectance -- a physically impossible value. If nodata is not masked before computing statistics, those pixels drag the mean down.',
   example:'Nodata: DN = 0\nWith offset: (0 - 1000) / 10000 = -0.1 reflectance\n\nScene has ~15% nodata pixels.\nToggle masking below to see the mean shift.',
   warn:'',
   toggle:{id:'conv-nodata',label:'Mask nodata before computing mean',initOn:true,
     fn:function(on){return on
       ? '<span style="color:var(--leaf,#2f6332)">Mean NIR (valid pixels): 0.4521 &nbsp; correct</span>'
       : '<span style="color:var(--rev,#a3342a)">Mean NIR (with nodata): 0.3843 &nbsp; dragged down by -0.1 nodata pixels (-0.07)</span>';}}},
  {label:'4. Time semantics',
   title:'How values represent time is lost',
   desc:'A NetCDF variable with cell_methods="time: mean" is a time-averaged value over an interval defined by the time coordinate bounds -- not a point-in-time measurement. When flattened to a table, that distinction may become a plain date string with no information about what the interval was.',
   example:'NetCDF:\n  temperature:cell_methods = "time: mean"\n  time bounds: [2026-11-01 00:00, 2026-11-02 00:00]\n\nFlattened to table:\n  observation_date | temperature_k\n  2026-11-01       | 302.5\n\nThe date column does not encode whether\n302.5 K is a snapshot or a 24-h mean.',
   warn:'Joining a 24-hour average with an instantaneous observation on the same date column is semantically wrong even if the query runs without error.'},
  {label:'5. Band identity',
   title:'Which measurement the value represents',
   desc:'A band in a multispectral raster carries a name, wavelength range and physical interpretation. When extracted to a table, that context may survive only as a string column -- or be lost entirely if the pipeline uses a generic column name.',
   example:'Source: Band B08 NIR\n  wavelength: 842 nm\n  standard_name: surface_bidirectional_reflectance\n\nTable column options:\n  "B08"      (best case -- still needs lookup)\n  "band_8"   (generic -- ambiguous across sensors)\n  "value"    (worst case -- completely unlabeled)',
   warn:'Without the original band definition, a downstream model cannot distinguish NIR from Red from SWIR.'}
];
var steps='';
risks.forEach(function(r,i){steps+='<button class="conv-step" role="tab" aria-selected="'+(i===0?'true':'false')+'" onclick="convShow('+i+',this)">'+r.label+'</button>';});
document.getElementById('conv-steps').innerHTML=steps;
function convShow(i,btn){
  document.querySelectorAll('.conv-step').forEach(function(b){b.setAttribute('aria-selected','false');});
  btn.setAttribute('aria-selected','true');
  var r=risks[i];
  var toggleHTML='';
  if(r.toggle){
    var t=r.toggle;
    var checked=t.initOn?'checked':'';
    toggleHTML='<label class="conv-toggle-row"><input type="checkbox" id="'+t.id+'" '+checked+' onchange="convToggle('+i+')"> '+t.label+'</label>'+
               '<div class="conv-result" id="'+t.id+'-result"></div>';
  }
  var warnHTML=r.warn?'<div class="conv-warn">'+r.warn+'</div>':'';
  document.getElementById('conv-card').innerHTML=
    '<div class="conv-card">'+
      '<div>'+
        '<p class="conv-lbl">What can get lost</p>'+
        '<p class="conv-title">'+r.title+'</p>'+
        '<p class="conv-desc">'+r.desc+'</p>'+
        warnHTML+
        toggleHTML+
      '</div>'+
      '<div>'+
        '<p class="conv-lbl">Example</p>'+
        '<pre class="conv-example">'+r.example+'</pre>'+
      '</div>'+
    '</div>';
  if(r.toggle){convToggle(i);}
}
function convToggle(i){
  var r=risks[i];
  if(!r.toggle){return;}
  var t=r.toggle;
  var el=document.getElementById(t.id);
  if(!el){return;}
  var result=document.getElementById(t.id+'-result');
  if(result){result.innerHTML=t.fn(el.checked);}
}
window.convShow=convShow;
window.convToggle=convToggle;
convShow(0,document.querySelector('.conv-step'));
})();
</script>
</div>

**A successful conversion is not proof of scientific equivalence.**

---

## What This Means for Building a Platform

If you're designing a system that combines observations across formats, a few principles hold regardless of stack.

**Preserve original representations where possible.** A COG from a satellite provider doesn't need to be re-encoded into the platform's storage just because the platform exists. A NetCDF dataset shouldn't be flattened because a downstream tool prefers tables. The original representation is part of the evidence.

**Separate discovery from storage.** STAC gives you a catalog layer that works across format types. You can describe what exists and how to access it without assuming all providers use the same underlying format.

**Match format to workload.** For raster assets accessed remotely: COG. For scientific multidimensional arrays with CF semantics: NetCDF. For cloud-parallel array processing: Zarr. For analytical queries on large feature sets: GeoParquet. For feature exchange and web mapping: GeoJSON. These don't compete — they own different requirements.

**Track transformation history.** When a dataset is reprojected, resampled, aggregated or converted, that history matters. Which source asset? Which software? Which CRS and resolution? Were nodata values masked? A derived dataset without this record becomes disconnected from the original observation.

**Keep technical compatibility separate from scientific equivalence.** Two datasets can share a CRS, grid dimensions and units and still not represent equivalent observations. See: [Beyond Matching Field Names](/writing/beyond-matching-field-names/) for why this matters in environmental data.

---

## Final Thoughts

When I started looking at geospatial formats, I expected to find several interchangeable options for the same job. What I found was a set of technologies solving different problems at different layers.

| Format | Particularly useful for |
|---|---|
| GeoTIFF | Georeferenced raster storage and exchange |
| COG | Remote HTTP access to large rasters |
| NetCDF + CF | Scientific multidimensional data with CF semantics |
| Zarr | Cloud-parallel N-dimensional array processing |
| GeoJSON | Feature exchange and web mapping |
| GeoParquet 1.1 | Analytical queries on large vector datasets |
| STAC | Discovery and metadata across any storage format |

The mistake would be to look at this list as a competition, or to pick one format and convert everything into it.

Each format preserves something the others don't. Each conversion carries a risk — that something is reinterpreted, dropped, or silently changed. Build systems where conversion decisions are explicit, the original representation is kept alongside derived products, and "the file opened without errors" is never treated as proof that the data still means what it used to.

---

## References

1. [OGC GeoTIFF Standard 1.1](https://www.ogc.org/standards/geotiff/)
2. [OGC Cloud Optimized GeoTIFF Standard 1.0](https://www.ogc.org/standards/ogc-cloud-optimized-geotiff/)
3. [GDAL COG Driver](https://gdal.org/en/stable/drivers/raster/cog.html)
4. [CF Conventions](https://cfconventions.org/conventions.html)
5. [Zarr v3 Core Specification](https://zarr-specs.readthedocs.io/en/latest/v3/core/)
6. [Zarr Sharding Specification](https://zarr-specs.readthedocs.io/en/latest/v3/codecs/sharding-indexed/)
7. [GeoParquet 1.1 Specification](https://geoparquet.org/releases/v1.1.0/)
8. [GeoParquet releases](https://github.com/opengeospatial/geoparquet/releases)
9. [OGC STAC 1.1.0 Community Standard](https://docs.ogc.org/cs/25-004/25-004.html)
10. [OGC STAC API 1.0.0](https://docs.ogc.org/cs/25-005/25-005.html)
11. [OGC GeoZarr SWG](https://www.ogc.org/standards-working-gr/geozarr-swg-geozarr-swg/)
12. [RFC 7946 — GeoJSON](https://datatracker.ietf.org/doc/html/rfc7946)
13. [ESA Forum: Radiometric Offset in Sentinel-2 PB04.00](https://forum.step.esa.int/t/info-introduction-of-additional-radiometric-offset-in-pb04-00-products/35431)
