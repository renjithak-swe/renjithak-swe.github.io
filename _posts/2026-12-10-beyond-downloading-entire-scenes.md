---
title: "Beyond Downloading Entire Scenes: Rethinking Raster Access in Earth Observation"
description: My worker downloaded 483 MB of Sentinel-2 imagery to use a 274 × 224 pixel window. Fixing it was about more than speed. It also touched the security boundary and what I could verify about my inputs.
tags: [geospatial, earth-observation, data-engineering, cloud-native-geo]
---

Imagine you're checking how green one corner of east Bengaluru is, about 6 km², from a satellite image.

The area you care about is **274 × 224 pixels**. To get it, your program downloads two complete band files: **483 MB**. Then it does a bit of arithmetic and writes an output of about **220 KB**.

That's what my code was doing.

You might say: the files are cloud-optimised, so just read the window. Done, right?

Not quite. Reading less is the easy part. **How do you read less without giving up the guarantees you already had?**

Let's break it down!

## Contents
{:.no_toc}

* TOC
{:toc}

## The Library With a Security Desk – A Tiny Thought Experiment

Picture a library where every item that comes in passes a security desk. The desk checks where it came from, how big it is, and who sent it.

You need two pages from a huge atlas held at another library.

- **Photocopy the whole atlas.** It's slow and wasteful, but it comes through the front desk.
- **Hire a specialist courier** who knows exactly how to fetch two pages. Very fast! But the courier uses a side door, so your desk never sees the delivery.
- **Teach the front desk to ask for pages.** A bit slower than the courier, and you have to build it. But everything still passes the same checks.

There's one more catch. If the atlas is reprinted between your two requests, page 1 and page 2 could come from different editions. So you also need to say: *"only if it's still the same edition."*

That's the whole story. The atlas is a satellite band, the courier is GDAL's own networking, and the desk is my application's network guard.

## The Problem – 483 MB for a Small Window

I found this while building **Blind Spot Observatory (BSO)**, an experimental observatory that explores what different environmental sensing systems can and cannot tell us about a place.

One of its first scientific operations is **NDVI**, a vegetation score calculated from the red and near-infrared bands. (I looked at how two satellites disagree about it in [Beyond Correlation](/writing/beyond-correlation-cross-sensor-disagreement/).)

```text
NDVI = (NIR − Red) / (NIR + Red)
```

| Input | Size |
|---|---:|
| B04 (red) | 238.6 MB |
| B08 (near-infrared) | 244.5 MB |
| **Total downloaded** | **483.1 MB** |
| NDVI output | about 220 KB |

Recorded runs of the same job ranged from **225 to 1,417 seconds**. The link was a development network that dropped to about 0.35 MB/s at times. The maths wasn't the slow part. The download was.

Coming from data engineering, this felt familiar. With Parquet, we use column and partition pruning so we don't scan data a query never needs. Here the pruning is spatial.

The source files were already **Cloud Optimized GeoTIFFs (COGs)**. A COG is tiled and indexed so a reader can ask for just the byte ranges it needs over HTTP [1]. (There's more on that in [the formats article](/writing/geospatial-data-formats/#cog-reading-only-what-you-need).)

**The format supported efficient access. My application simply wasn't using it.** It downloaded cloud-optimised files and treated them as ordinary local files.

One detail matters later: a window read still fetches every **whole tile** that touches the window, much like reading whole Parquet row groups.

## Step 1 – Let GDAL Do It

GDAL already solves this with `/vsicurl/`, which reads a remote file as if it were local [2, 3].

```python
with rasterio.open(f"/vsicurl/{asset_url}") as src:
    pixels = src.read(1, window=window)
```

It worked well. Across both bands it read **at most 1.34 MB** and finished in **4.2 seconds**. That was one run. Three earlier runs of the same window took between **4 and 23 seconds**, so please don't treat 4.2 as the typical figure.

Still, it was the fastest method I measured, and in a different system it would probably be my first choice.

## Step 2 – Who Opens the Connection?

BSO fetches assets from external catalogues. I may trust a catalogue, but a URL it returns still crosses a trust boundary.

The worker already had controls against **Server-Side Request Forgery (SSRF)**, where an application is tricked into fetching something it should never reach [4]. They are: an allowlist of hosts, a check of the IP address at connection time, a check on every redirect and a limit on bytes.

With `/vsicurl/`, GDAL does its own DNS lookups, connections and redirects. None of that passes through my guard. Switch between the three paths:

<div class="ra ra-path" role="group" aria-label="Which component opens the network connection on each access path">
<style>
.ra{background:var(--sheet,#fbfbf7);border:1px solid var(--sheet-line,#d9ddd3);border-radius:4px;padding:1.25rem;margin:1.5rem 0;font:400 .85rem/1.45 var(--font-body,system-ui),sans-serif;color:var(--sheet-ink,#1d231f)}
.ra *{box-sizing:border-box}
.ra input{position:absolute;opacity:0;width:1px;height:1px}
.ra label{display:inline-block;margin:0 .25rem .4rem 0;padding:.35rem .75rem;border:1px solid var(--sheet-line,#d9ddd3);border-radius:3px;background:#fff;font-weight:600;font-size:.8rem;cursor:pointer}
.ra input:checked+label{background:var(--leaf,#2f6332);border-color:var(--leaf,#2f6332);color:#fff}
.ra input:focus-visible+label{outline:2px solid var(--stamp,#2a5a93);outline-offset:2px}
.ra .ra-view{display:none;margin-top:.7rem}
.ra input:nth-of-type(1):checked~.ra-view:nth-of-type(1),.ra input:nth-of-type(2):checked~.ra-view:nth-of-type(2),.ra input:nth-of-type(3):checked~.ra-view:nth-of-type(3){display:block}
.ra-flow{display:flex;align-items:center;flex-wrap:nowrap;gap:.35rem}
.ra-box{background:#fff;border:1px solid var(--sheet-line,#d9ddd3);border-radius:3px;padding:.45rem .55rem;font-weight:600}
.ra-guard{background:var(--slip,#e4eedd);border:1.5px solid var(--leaf,#2f6332)}
.ra-skip{border:1.5px dashed var(--rev,#a3342a);color:var(--rev,#a3342a)}
.ra-wire{flex:1 1 1rem;min-width:1rem;height:6px;border-radius:3px;background:repeating-linear-gradient(90deg,var(--stamp,#2a5a93) 0 8px,transparent 8px 16px);background-size:16px 100%;animation:ra-flow .7s linear 3}
.ra p{margin:.75rem 0 0}
@keyframes ra-flow{to{background-position:16px 0}}
@media(max-width:600px){.ra-flow{flex-direction:column;align-items:stretch}.ra-wire{flex:0 0 1.5rem;width:6px;min-width:0;align-self:center;background:repeating-linear-gradient(180deg,var(--stamp,#2a5a93) 0 8px,transparent 8px 16px);background-size:100% 16px;animation-name:ra-down}}
@keyframes ra-down{to{background-position:0 16px}}
@media(prefers-reduced-motion:reduce){.ra-wire,.ra *{animation:none!important}}
</style>
<input type="radio" name="ra-path" id="ra-p1"><label for="ra-p1">Whole file</label>
<input type="radio" name="ra-path" id="ra-p2"><label for="ra-p2">/vsicurl/</label>
<input type="radio" name="ra-path" id="ra-p3" checked><label for="ra-p3">Guarded range reader</label>
<div class="ra-view">
<div class="ra-flow"><span class="ra-box">Worker</span><span class="ra-wire"></span><span class="ra-box ra-guard">Network guard ✓</span><span class="ra-wire"></span><span class="ra-box">Remote COG</span></div>
<p><strong>Guarded, but wasteful.</strong> Every byte passes the guard, and every byte of the file is fetched.</p>
</div>
<div class="ra-view">
<div class="ra-flow"><span class="ra-box">Rasterio / GDAL</span><span class="ra-wire"></span><span class="ra-box ra-skip">Guard not in the path</span><span class="ra-wire"></span><span class="ra-box">Remote COG</span></div>
<p><strong>Efficient, but outside my guard.</strong> GDAL opens the connection itself, so the host, DNS, redirect and byte checks never run.</p>
</div>
<div class="ra-view">
<div class="ra-flow"><span class="ra-box">Rasterio / GDAL</span><span class="ra-wire"></span><span class="ra-box">Range reader</span><span class="ra-wire"></span><span class="ra-box ra-guard">Network guard ✓</span><span class="ra-wire"></span><span class="ra-box">Remote COG</span></div>
<p><strong>Efficient and guarded.</strong> GDAL asks for bytes, my reader fetches them through the guard, and GDAL never opens a socket.</p>
</div>
</div>

This doesn't make `/vsicurl/` insecure. It means its network path has to be secured and verified separately, and for me that meant rebuilding the same host, redirect and DNS controls at GDAL's level.

**You might be thinking: "Why not put an egress proxy in front of it?"**

Fair point! GDAL supports `GDAL_HTTP_PROXY` [5], and tools like Stripe's [Smokescreen](https://github.com/stripe/smokescreen) control outbound destinations [6]. With network rules that block any other route, GDAL could keep all its optimisations. I considered this but didn't build or test it. My expectation is that a standard HTTPS `CONNECT` proxy would control *where* traffic goes, while per-job byte limits and version checks would still need extra work. It also adds a service to run. For several services reading external data, I'd look at it again.

## Step 3 – Give GDAL a Window, Not a Socket

Rasterio has an `opener` argument that lets you hand GDAL a Python file-like object [7]. That separates two jobs:

- **GDAL understands the raster.** It reads the metadata, finds the compressed tiles and decodes pixels.
- **My application owns the network.** It decides where to connect, how much to fetch and which version of the file it's reading.

I didn't need to write a GeoTIFF parser. I needed to give GDAL a seekable view of a remote file.

```python
reader = RangeReader(url, allowed_hosts, max_bytes=max_bytes)
try:
    with rasterio.open(url, driver="GTiff", opener=opener_for(reader, url)) as src:
        pixels = src.read(1, window=window)
finally:
    reader.dispose()
```

The opener itself is small, and deliberately strict:

```python
def opener_for(reader, name):
    def _open(fp, mode="rb"):
        # GDAL also probes for sidecar files (.ovr, .aux.xml, .msk).
        if fp != name or "w" in mode or "+" in mode:
            raise FileNotFoundError(fp)
        return reader
    return _open
```

The reader applies the same rules as the whole-file download. It uses a synchronous version of the same IP-checking client, because GDAL calls `read()` synchronously. Redirects are checked hop by hop when the file is first opened.

**Here's the tricky part:** a geospatial file isn't always self-contained. A GDAL Virtual Raster (VRT) can point to other datasets. So this path allows only the GeoTIFF driver, and only one file name. It's a narrow, read-only reader, not a general remote filesystem.

## Step 4 – Measure It

All the numbers below use the same item (`S2C_T43PGQ_20261123T052047_L2A` from Earth Search [8]), the same 274 × 224 window, rasterio 1.5.2 and GDAL 3.12.2, measured on 9 December 2026.

| Method (both bands) | Transferred | Band-read time | Through my guard? |
|---|---:|---:|---|
| Whole-file download | 483.1 MB | Not isolated (whole job: 225–1,417 s) | Yes |
| GDAL `/vsicurl/` | ≤ 1.34 MB (upper bound) | 4.2 s (earlier runs: 4–23 s) | No |
| **Guarded range reader** | **3.54 MB (counted)** | **17.2 s** | **Yes** |

Peak memory was about 96 MB with GDAL and 99 MB with my reader, so memory didn't separate them.

The new path transferred about **99.3% less** than the whole files. In the real worker, the NDVI job then finished in **25 seconds**.

### Why did it read more than GDAL?

The reader used about 2.6 times GDAL's upper bound. My explanation is that GDAL's own networking merges and trims byte ranges more tightly [2], while my reader fetches fixed-size blocks around whatever GDAL asks for.

The time difference is less clear. Each request cost about 0.25 s on this link, and the reader made 4 requests per band, so latency is only about 2 s in total. At 0.35 MB/s, moving 3.54 MB alone would take about 10 s. So the extra bytes are my best guess, **not a measured breakdown**. I didn't record throughput, connection reuse or per-request timings for both methods, and GDAL's own times varied from 4 to 23 s.

### Smaller blocks aren't automatically better

How much should the reader fetch at a time? I tried a few settings on B04. Compare them:

<div class="ra ra-blocks" role="group" aria-label="Measured time to read the B04 window with different block settings">
<style>
.ra-bar{display:grid;grid-template-columns:11rem 1fr 3.5rem;align-items:center;gap:.5rem;margin:.35rem 0;font-variant-numeric:tabular-nums}
.ra-bar i{display:block;height:.9rem;border-radius:2px;background:var(--stamp,#2a5a93);width:var(--w);animation:ra-grow .6s cubic-bezier(.16,1,.3,1)}
.ra-bar.ra-best i{background:var(--leaf,#2f6332)}
.ra-bar.ra-best{font-weight:700}
.ra-gets{display:flex;gap:3px}
.ra-gets span{flex:1;background:var(--slip,#e4eedd);border:1px solid var(--slip-edge,#a7bf9e);border-radius:3px;text-align:center;padding:.4rem .1rem;font-weight:600}
.ra-gets.ra-one{gap:0}
.ra-gets.ra-one span{border-radius:0}
.ra-req{display:flex;gap:3px;margin-top:4px}
.ra-req b{flex:1;height:5px;border-radius:3px;background:var(--stamp,#2a5a93);transform-origin:left;animation:ra-send .5s cubic-bezier(.16,1,.3,1) backwards}
.ra-req b:nth-child(2){animation-delay:.4s}
.ra-req b:nth-child(3){animation-delay:.8s}
.ra-req b:nth-child(4){animation-delay:1.2s}
@keyframes ra-grow{from{width:0}}
@keyframes ra-send{from{transform:scaleX(0)}}
@media(max-width:600px){.ra-bar{grid-template-columns:1fr 3.5rem}.ra-bar span:first-child{grid-column:1/-1;margin-bottom:-.3rem}}
</style>
<input type="radio" name="ra-blk" id="ra-b1" checked><label for="ra-b1">Measured times</label>
<input type="radio" name="ra-blk" id="ra-b2"><label for="ra-b2">One request per block</label>
<input type="radio" name="ra-blk" id="ra-b3"><label for="ra-b3">Coalesced</label>
<div class="ra-view">
<div class="ra-bar"><span>256 KiB blocks</span><span><i style="--w:47%"></i></span><span>15.9 s</span></div>
<div class="ra-bar"><span>64 KiB blocks</span><span><i style="--w:33%"></i></span><span>11.2 s</span></div>
<div class="ra-bar"><span>16 KiB blocks</span><span><i style="--w:100%"></i></span><span>33.9 s</span></div>
<div class="ra-bar ra-best"><span>64 KiB, coalesced</span><span><i style="--w:26%"></i></span><span>8.7 s</span></div>
<p>B04 only, one link, one day. Shorter is faster.</p>
</div>
<div class="ra-view">
<div class="ra-gets"><span>A</span><span>B</span><span>C</span><span>D</span></div>
<div class="ra-req"><b></b><b></b><b></b><b></b></div>
<p><strong>Four missing blocks, four round trips.</strong> Illustration, not a trace.</p>
</div>
<div class="ra-view">
<div class="ra-gets ra-one"><span>A</span><span>B</span><span>C</span><span>D</span></div>
<div class="ra-req"><b></b></div>
<p><strong>Four missing blocks side by side, one round trip.</strong> Illustration, not a trace.</p>
</div>
</div>

The smallest blocks were the slowest, because every extra request pays the latency again.

**Pro Tip:** GDAL typically asks for one whole compressed tile in a single `read()`. When the blocks missing for that read sit side by side, fetch them in one request.

I adopted **64 KiB blocks, coalesced, with a 16 MiB cache**. For B04 that was about 1.77 MB in 8.7 s, which is the single-band half of the 3.54 MB and 17.2 s above, not a further improvement. These HTTP blocks aren't the same thing as the GeoTIFF's internal tiles, and a worker sitting next to the data could well prefer other settings.

## Step 5 – Are We Still Reading the Same Pixels?

A faster path is no use if it changes the input. So I compared SHA-256 hashes of the decoded windows.

| Window | Compared | Result |
|---|---|---|
| B04 (red) | Guarded reader vs `/vsicurl/` | Same hash |
| B08 (near-infrared) | Guarded reader vs `/vsicurl/` | Same hash |
| SCL (scene classification) | Guarded reader vs whole-file download | Same hash |

There's also a test on a synthetic 2048 × 2048 tiled GeoTIFF: the reader's window is identical to the whole-file result, using under a third of the bytes.

These checks cover the input windows. I couldn't compare the old and new NDVI **output files** byte for byte, because the old path had left no product-level checksum to compare with.

Later, I added replay. Re-running an NDVI job against the same pinned source versions reproduced it with a **maximum absolute difference of 0.0 over 60,082 pixels**. If a source version is gone, the job says the original input is unavailable instead of quietly reading the new one.

## Step 6 – What If the File Changes Halfway?

When you download a file in one request, you get one version. With range requests, you might read the header from one version and the tiles from another.

So the reader remembers the file's **ETag** (the server's version tag) from its first response, and sends it with every request after that:

```http
Range: bytes=65536-131071
If-Match: "original-etag"
```

If the file has changed, the server should answer `412 Precondition Failed` [9, 10], and the job fails rather than mixing versions. My tests check this against a simulated server.

**You might be thinking: "Isn't `If-Range` made for range requests?"**

It is, but it fails in the wrong direction for this job. Toggle it:

<div class="ra ra-cond" role="group" aria-label="What happens to a changed file with If-Match and with If-Range">
<input type="radio" name="ra-cnd" id="ra-c1" checked><label for="ra-c1">If-Match</label>
<input type="radio" name="ra-cnd" id="ra-c2"><label for="ra-c2">If-Range</label>
<div class="ra-view">
<div class="ra-flow"><span class="ra-box">"Range, if still v1"</span><span class="ra-wire"></span><span class="ra-box">File is now v2</span><span class="ra-wire"></span><span class="ra-box ra-guard">412 – stop</span></div>
<p><strong>Nothing mixed, nothing extra downloaded.</strong></p>
</div>
<div class="ra-view">
<div class="ra-flow"><span class="ra-box">"Range, if still v1"</span><span class="ra-wire"></span><span class="ra-box">File is now v2</span><span class="ra-wire"></span><span class="ra-box ra-skip">200 – whole new file</span></div>
<p><strong>That could be about 240 MB.</strong> Exactly the transfer I was trying to avoid.</p>
</div>
</div>

Conditional requests don't replace other checks. The reader also refuses anything that isn't `206 Partial Content`, refuses a response larger than it asked for, stops at the byte limit and fails if there's no ETag.

### An ETag is not a checksum

With whole downloads, I could hash the full source file. Now I only ever see a small part of it.

These Earth Search files have multipart-style S3 ETags, which are **not** a digest of the file's contents [11]. They help me detect a change. They don't prove what's inside.

So the processing manifest records what the system actually knows:

| Recorded for each input | Why |
|---|---|
| Original URL and the URL actually read | Where it came from |
| ETag, size, last-modified | Which version was served |
| Bytes read and request count | What it cost |
| `digest: null` and a note saying why | No content hash is claimed |
| Output SHA-256 (for the product) | The result can be checked |

In the end-to-end check, the stored NDVI file was 220,386 bytes and its SHA-256 matched the manifest.

**Reading less data shouldn't mean claiming more certainty.**

## What This Shows – and What It Doesn't

**It shows** that for this job:

- Reading a window instead of whole files removed most of the transfer.
- GDAL can read through an application's own network guard.
- The window pixels matched across the methods compared.

**It doesn't show:**

- **That these timings hold elsewhere.** It's one item, one area and a variable development network.
- **How much faster GDAL's own path is.** Its times varied a lot, and its byte count is only an upper bound.
- **Anything about scale.** I didn't test many jobs, long time series or overlapping areas.
- **That NDVI is scientifically validated.** Equal input pixels say nothing about whether the method suits your question.
- **Permanent reproducibility.** An ETag can't keep a provider from replacing or removing a file.

## So, What Would I Choose?

| If you… | Expect | Do this |
|---|---|---|
| Need a small window from a COG | Whole downloads waste most of the transfer | Read the window over HTTP |
| Have no special network rules | GDAL already does this well | Use `/vsicurl/` |
| Control outbound traffic in your app | `/vsicurl/` goes around it | Use an opener, or enforce at a proxy and the network |
| Read a file in several requests | Versions can mix | Send `If-Match` |
| Fetch only part of a file | No whole-file hash | Record what you know, and say what you don't |

I stopped here on purpose. A staged copy of whole bands keeps the full first download. A shared cache raises new questions about invalidation and who may reuse whose data. At 25 seconds per job, I had no measured need for either. With large time series or many services, I'd measure again.

## Try It Yourself

BSO's reader isn't published yet, but you can try the `/vsicurl/` version on the same public file. You need Python with `rasterio`.

```python
import hashlib
import rasterio
from rasterio.warp import transform_bounds
from rasterio.windows import from_bounds

url = ("/vsicurl/https://e84-earth-search-sentinel-data.s3.us-west-2.amazonaws.com/"
       "sentinel-2-c1-l2a/43/P/GQ/2026/11/S2C_T43PGQ_20261123T052047_L2A/B04.tif")
aoi = (77.655, 12.925, 77.68, 12.945)  # east Bengaluru: west, south, east, north

with rasterio.open(url) as src:
    bounds = transform_bounds("EPSG:4326", src.crs, *aoi)
    window = from_bounds(*bounds, transform=src.transform).round_offsets().round_lengths()
    pixels = src.read(1, window=window)

print(pixels.shape, hashlib.sha256(pixels.tobytes()).hexdigest()[:16])
```

When I measured it, this printed `(224, 274) 53cb8a057b80c684`.

## Wrapping It All Up

I thought I had a slow computation. I had a data-access problem.

The fastest path already existed.

The question was whether I could use it without weakening something I'd promised elsewhere.

Whether it's Parquet columns or raster tiles, the goal is the same: don't read what you don't need.

**But how you read data decides which security checks apply and what you can later prove about your inputs. So changing it is an architecture decision, not just a speed-up.**

## References

1. [OGC Cloud Optimized GeoTIFF Standard](https://docs.ogc.org/is/21-026/21-026.html)
2. [GDAL – Virtual File Systems](https://gdal.org/en/stable/user/virtual_file_systems.html)
3. [Rasterio – Windowed Reading and Writing](https://rasterio.readthedocs.io/en/stable/topics/windowed-rw.html)
4. [OWASP – Server-Side Request Forgery Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
5. [GDAL – Configuration Options](https://gdal.org/en/stable/user/configoptions.html)
6. [Stripe – Smokescreen](https://github.com/stripe/smokescreen)
7. [Rasterio – Dataset Opening API](https://rasterio.readthedocs.io/en/stable/api/rasterio.html)
8. [AWS Registry of Open Data – Sentinel-2 Cloud Optimized GeoTIFFs](https://registry.opendata.aws/sentinel-2-l2a-cogs/)
9. [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
10. [Amazon S3 – GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html)
11. [Amazon S3 – Checking Object Integrity](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity-upload.html)

*This article records an investigation from building Blind Spot Observatory. Library behaviour and standards change, so check the current documentation before relying on them.*
