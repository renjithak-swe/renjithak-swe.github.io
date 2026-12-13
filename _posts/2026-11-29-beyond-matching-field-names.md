---
title: "Beyond Matching Field Names: Semantic Interoperability in Environmental Data"
description: Three sensors report temperature. Same units. Same region. But are they measuring the same thing? A look at QUDT, SOSA/SSN, SKOS, NASA GCMD, CF Conventions and OGC Definitions.
topic: "Interoperability"
theme: "Data trust & interoperability"
tags: [data-engineering, earth-observation, standards, interoperability]
---

Imagine you're building a platform that merges environmental observations from three different sources. Three records arrive, all describing temperature:

```json
{ "temperature": 25, "unit": "°C" }
```

```json
{ "air_temp": 298.15, "unit": "K" }
```

```json
{ "land_surface_temperature": 32, "unit": "°C" }
```

Simple enough. You normalise the field names, convert everything to Celsius and load them into a common table.

That should work, right?

Not quite. The first value might be a general temperature reading. The second explicitly says *air* temperature. The third describes land surface temperature—a different physical phenomenon, with a different measurement context and a different reference.

Same unit. Same dimension. **Different meanings.** No amount of field renaming fixes that.

A field called `temperature` in one dataset might not mean the same thing as `temperature` in another. And two fields with completely different names might represent exactly the same underlying concept.

This is the gap that **semantic interoperability** is designed to close—not just mapping field names, but preserving and interpreting the *meaning* of observations across different systems.

In this study I look at six existing standards that each address a different part of this problem: **QUDT**, **SOSA/SSN**, **SKOS**, **NASA GCMD**, **CF Conventions** and **OGC Definitions**. The goal is not to propose another universal model. It is to understand what already exists, where these foundations complement each other, and what still needs to be handled by an implementation.

Let's break it down!

---

## Contents
{:.no_toc}

* TOC
{:toc}

## Two Sensors on a Weather Mast – A Quick Thought Experiment

Think of two temperature sensors mounted on the same weather mast.

One measures air temperature in a ventilated housing, 2 metres above the ground. The other measures the surface temperature of the metal pole itself, sitting in full sun.

At noon: the air sensor reads **25 °C**. The pole sensor reads **42 °C**.

Both give you a valid, accurate number. Neither is wrong. And if you wrote a data quality check, both values would pass—they're not null, they're in a plausible range, and they're in the right unit.

But combine them into the same analysis and you've made a mistake that no pipeline check will catch.

The issue isn't the data format. It's the missing context: **which temperature was this, measured where, by what procedure, relative to what reference?**

That's exactly what the standards in this study are designed to describe. And it shows up constantly in real environmental data.

---

## Structural, Syntactic, Semantic – What's the Actual Difference?

Before getting into the standards, it's worth separating three levels that people often lump together.

**Structural interoperability** asks: can two systems understand how the data is organised? These two records describe the same thing differently:

```json
{ "station_id": "RIVER_001", "observed_at": "2026-11-28T10:00:00Z", "water_level": 2.4 }
{ "site": "RIVER_001", "timestamp": "2026-11-28T10:00:00Z", "level": 2.4 }
```

A field mapping can resolve this. It's a structural problem.

**Syntactic interoperability** asks: can the systems exchange and parse the data at all? One might send JSON, another XML, another NetCDF, another GeoTIFF. Standards and formats address how data is encoded and transmitted.

**Semantic interoperability** asks: do the systems understand what the data *represents*?

Consider these two values, both in metres:

- River water level: 2.4 m above a vertical datum.
- Water depth: 2.4 m from the local ground surface.

Same unit. Same number. But the first is the elevation of a water surface relative to a reference. The second is the depth of water at a point. They are not interchangeable.

Solving one level does not automatically solve the others. That's the gap the rest of this article is about.

---

## What Tools Already Exist?

| Standard | What it describes | The problem it addresses |
|---|---|---|
| QUDT | Quantities, units, dimensions and quantity kinds | What does a value measure, and are its units compatible? |
| SOSA/SSN | Sensors, observations, procedures, features and results | How was an observation made, and what was observed? |
| SKOS | Concepts, vocabularies and mappings | How are concepts related across different vocabulary systems? |
| NASA GCMD | Earth-science keywords and their hierarchy | How can Earth-science datasets be described and discovered? |
| CF Conventions | Scientific variables, standard names, coordinates | How should climate and forecast data variables be named consistently? |
| OGC Definitions | Identifiers and definitions for geospatial concepts | How can a concept be referenced reliably through a persistent URI? |

These standards are not competing for the same problem. They operate at different levels and can be used together.

<picture>
  <source media="(max-width: 600px)" srcset="/assets/img/semantic-interop/fig01-standards-map-narrow.svg">
  <img src="/assets/img/semantic-interop/fig01-standards-map.svg" alt="Six cards arranged in a grid: QUDT (quantities and units), SOSA/SSN (sensors and observations), SKOS (concept mappings), NASA GCMD (Earth-science keywords), CF Conventions (standard names and coordinates), and OGC Definitions (persistent geospatial URIs)." width="760" loading="lazy">
</picture>

---

## QUDT: What Does This Number Actually Measure?

**QUDT** stands for Quantities, Units, Dimensions and Types [1]. It provides machine-readable models for measurable quantities, units of measurement, dimensions and quantity kinds.

Suppose two providers send temperature values using different unit strings:

```json
{ "value": 25, "unit": "degree_Celsius" }
{ "value": 298.15, "unit": "K" }
```

QUDT provides shared identifiers and definitions so a system can determine whether units are compatible, and how to convert between them—rather than treating `"degree_Celsius"` and `"K"` as arbitrary strings.

Here's what that actually enables: instead of maintaining a custom conversion table for every provider, your ingestion pipeline can use a shared vocabulary and a library that understands it. One practical example is [QUDTLib for Java](https://github.com/qudtlib/qudtlib-java), which builds unit conversion on top of the QUDT ontology [2].

**An important distinction though:** QUDT provides the semantic definitions; it is not itself a conversion engine. Software consumes those definitions and performs the conversions.

**But QUDT does not solve the entire problem.** Go back to our air temperature (25 °C) and land surface temperature (32 °C). Their units are compatible—you can put both in Kelvin. But doing that doesn't make them equivalent observations. They describe different observable properties and measurement contexts.

QUDT answers: *what quantity or unit is represented, and are the units compatible?*

It doesn't answer whether two observations describe the same feature, used the same procedure, or were collected under comparable conditions. That information needs to come from somewhere else.

---

## SOSA/SSN: How Did This Observation Come to Exist?

Here's the tricky part: a single numeric value tells you almost nothing about its own provenance.

A river gauge reports a water level of 2.4 metres. What does that record tell you? It gives you a value and a unit. But several questions remain:

- Which river section or location was measured?
- What sensor produced the measurement?
- What property was observed?
- What procedure was used?
- When did the observation apply?

This is where the W3C **Semantic Sensor Network Ontology (SSN)** and its lightweight core **SOSA** become useful [3].

SOSA provides concepts for describing observations, sensors, procedures, observable properties, features of interest and results. An observation is an activity that uses a procedure to estimate a value of a property associated with a feature of interest.

<picture>
  <source media="(max-width: 600px)" srcset="/assets/img/semantic-interop/fig02-sosa-model-narrow.svg">
  <img src="/assets/img/semantic-interop/fig02-sosa-model.svg" alt="Diagram showing a central Observation node connected by lines to five nodes: Feature of Interest, Observable Property, Sensor, Procedure, and Result." width="760" loading="lazy">
</picture>

For a river gauge, these concepts might represent:

| SOSA concept | Example |
|---|---|
| Observation | A particular water-level measurement event |
| Feature of Interest | A river section or monitoring location |
| Observable Property | Water level |
| Sensor | The installed river gauge |
| Procedure | The automated measurement procedure |
| Result | The measured value: 2.4 metres |

The important point: the observation is connected to these entities through separate relationships. The observable property is not simply a property of the sensor, and the result is not the same thing as the procedure.

Imagine three sources for the same river: an automated gauge, a satellite-derived estimate, and a community flood report. All three may describe information about the same river system. But they are not measuring the same property in the same way. SOSA/SSN gives you a vocabulary to describe each one's context—rather than flattening everything into a single numeric field.

You might be thinking: *"Can't I just use the OGC SensorThings API for this?"* You could, but they address different things. SOSA/SSN is an ontology—a semantic model for describing observations. SensorThings API is an API standard for exchanging observation data. Using one does not give you the other. The choice depends on whether you need a semantic model, an API, or both.

---

## SKOS: 'Close Enough' Is Not 'Exactly the Same'

Suppose three organisations describe flood-related observations using different terms:

- Flood extent
- Inundated area
- Surface water extent

Are these equivalent? Maybe. But the labels alone don't tell you. One organisation might use "flood extent" for an area affected by a specific event. Another might use "surface water extent" for any detected surface water, including permanent water bodies. The terms overlap—but their definitions and intended use can differ.

**SKOS (Simple Knowledge Organization System)** is a W3C standard for representing thesauri, taxonomies and controlled vocabularies [4]. Its mapping properties let you describe how concepts from different vocabularies relate:

| SKOS property | Meaning |
|---|---|
| `skos:exactMatch` | Strong cross-vocabulary equivalence |
| `skos:closeMatch` | Sufficiently similar for some retrieval purposes |
| `skos:broadMatch` | The source concept is broader than the target |
| `skos:narrowMatch` | The source concept is narrower than the target |
| `skos:relatedMatch` | Related, but not necessarily equivalent |

For example:

```turtle
:inundatedArea
    skos:closeMatch :floodExtent .
```

This says the concepts are sufficiently similar for some information retrieval applications. It does not say that every dataset using these terms contains scientifically equivalent measurements.

**Pro Tip:** `skos:exactMatch` is transitive, but `skos:closeMatch` is not. Two `closeMatch` relationships cannot be chained to infer another `closeMatch`. Build this into any automated vocabulary-mapping system, or you'll silently treat approximate matches as exact equivalences.

SKOS lets different scientific communities connect their vocabularies without abandoning their existing terminology. But a mapping is a statement about concepts, not proof that two observations or measurement methods are comparable.

---

## NASA GCMD: A Real-World Controlled Vocabulary

**NASA's Global Change Master Directory (GCMD)** maintains Earth-science keywords used to describe datasets and improve their discovery through NASA's Common Metadata Repository (CMR) [5, 6].

The keywords are organised into a hierarchy:

```
EARTH SCIENCE
  └── ATMOSPHERE
       └── CLOUDS
            └── TROPOSPHERIC/LOW LEVEL CLOUDS
                 └── STRATOCUMULUS
```

This is more than a list of labels. The hierarchy gives a dataset a place within a controlled classification system—so a provider can select keywords from an established scheme rather than inventing free-text descriptions each time. CMR validation requires at least one keyword hierarchy provided down to the Term level (the Detailed Variable field is an exception, as it is free-text for parameters the controlled vocabulary doesn't cover yet).

GCMD's Keyword Management System exposes concepts through machine-readable representations, including SKOS [6]. That's a useful example of two standards working together: GCMD provides the vocabulary and hierarchy; SKOS provides the model for representing concepts and their relationships.

GCMD is primarily a discovery and classification vocabulary. It is not a scientific variable ontology, and it does not determine whether two measurements are comparable.

---

## CF Conventions – Why `tas` and `air_temperature` Are Two Different Things

Environmental data is often distributed as NetCDF files, and variable names are not always consistent across providers. One dataset might use `tas`, another `air_temperature`, another a provider-specific abbreviation.

**CF Conventions** address this by defining conventions for describing climate and forecast data, including a `standard_name` attribute [7]:

```text
float tas(time, latitude, longitude);
tas:standard_name = "air_temperature";
tas:units = "K";
tas:long_name = "Near-surface air temperature";
```

Two different things are happening here: `tas` is the variable identifier used inside this specific dataset, while `air_temperature` is the CF standard name that identifies the physical quantity. A provider can use any internal name while still attaching a recognised standard name—so your pipeline looks for the standard name, not the provider's label.

CF also specifies that unit strings should be recognised by UDUNITS.

### Does a shared CF standard name mean two variables are comparable?

Not automatically. CF explicitly allows multiple variables in a dataset to share a standard name. Consider:

- An instantaneous air-temperature observation.
- A daily mean air-temperature value.

Both can use `air_temperature`. But they describe different temporal representations. The `cell_methods` attribute can describe operations like time averaging, and coordinate metadata can describe spatial and vertical context.

**A note on CF and QUDT:** CF uses UDUNITS-compatible unit strings; QUDT provides its own linked-data vocabulary for units. Both address unit semantics, but they are not the same mechanism. A system should not assume a CF unit string automatically maps to a QUDT identifier without an explicit crosswalk. This is a good example of why adopting existing standards still requires deliberate integration work.

---

## OGC Definitions: A Stable Address for a Concept

A text label like `air_temperature` is useful for humans, but labels can vary between systems and change over time. A persistent identifier gives systems a more reliable way to refer to a concept.

The OGC Definitions Service publishes and resolves definitions for concepts used in geospatial standards [8]. The central service is at `https://www.opengis.net/def`.

A system can reference a stable URI that resolves to a published definition, covering concepts like coordinate reference systems, units of measure, observed properties and classification concepts.

The governance point: a URI identifies a definition published by a particular organisation. Its value comes from stable identification, published meaning, and the governance behind it. The URI alone does not make a definition universally authoritative.

This is especially useful when different systems need to refer to the same concept without relying on locally invented labels.

---

## Let's Put It All Together

Let's bring these standards back to a concrete platform receiving environmental evidence from two sources.

The first comes from an automated river gauge:

```json
{
  "source": "river_gauge_01",
  "observed_at": "2026-11-28T10:00:00Z",
  "feature": "river_section_01",
  "observed_property": "water_surface_elevation",
  "value": 2.4,
  "unit": "m",
  "reference_datum": "identified_vertical_datum",
  "sensor": "pressure_based_gauge",
  "procedure": "automated_water_level_measurement"
}
```

The second comes from a community field report:

```json
{
  "source": "community_report_01",
  "observed_at": "2026-11-28T10:15:00Z",
  "feature": "river_section_01",
  "observed_property": "flood_presence",
  "value": true,
  "observation_method": "visual_field_report",
  "reported_by": "community_observer"
}
```

*(These are simplified source-level examples to illustrate the problem, not formal SOSA/SSN serialisations. `identified_vertical_datum` is a placeholder; a real implementation should identify the actual datum precisely.)*

Here's what each standard contributes:

| Requirement | Relevant foundation | How it helps |
|---|---|---|
| Represent the measurement unit | QUDT | Identifiers and definitions for units and quantity kinds |
| Describe how the gauge measurement was produced | SOSA/SSN | Represents observation, sensor, procedure, feature and result |
| Describe the community observation | SOSA/SSN | Concepts for observations and their associated properties |
| Map different flood-related terms | SKOS | Relationships between concepts from different vocabularies |
| Classify the environmental dataset | NASA GCMD | Controlled Earth-science keywords for discovery |
| Describe gridded or model-derived variables | CF Conventions | Standard names, units, coordinates and cell methods |
| Reference shared geospatial definitions | OGC Definitions | Persistent, resolvable identifiers |

**Here's the key point:** we do not need to force both records into the same measurement type. The gauge provides a quantitative water-level measurement. The community report provides evidence of flood presence. They are relevant to the same river section and event, but they are not equivalent observations.

A platform should preserve that distinction while still allowing both records to be discovered, inspected and considered together. That is a more useful form of interoperability than converting every incoming record into a common set of fields.

---

## Here's the Part That Often Gets Skipped

Even after aligning units, concepts and observation descriptions, two datasets are not necessarily scientifically comparable.

Consider two satellite-derived land-surface temperature datasets. They might both use Kelvin, refer to land-surface temperature, cover the same region, and use the same observation period. Yet they may differ in:

- Sensor characteristics and spectral response
- Spatial resolution and pixel footprint
- Acquisition time
- Atmospheric correction
- Cloud masking and retrieval algorithm
- Quality filtering and uncertainty estimates

A 30-metre and a 1-kilometre dataset do not represent the same spatial support, even when their grid cells overlap. And an instantaneous observation is not the same as a daily composite.

This leads to three distinct questions:

**1. Dimensional compatibility** — can the values be expressed in compatible units? (25 °C and 298.15 K: yes.)

**2. Semantic compatibility** — do the values refer to the same kind of property? (Air temperature and land surface temperature: related, but not the same observable property.)

**3. Scientific comparability** — were the observations produced under sufficiently compatible conditions, methods, spatial support and temporal support to justify the comparison?

A system that only performs unit conversion and vocabulary mapping may establish semantic compatibility. It has not necessarily established scientific comparability. That last step requires domain-specific rules and evidence about how the data was produced.

---

## What This Means for Building Real Platforms

| Principle | What it means in practice |
|---|---|
| **Use existing definitions first** | If a unit is in QUDT, use it. If a standard name exists in CF, preserve it. If a keyword is in GCMD, reference it. The first step should be adoption, not invention. |
| **Preserve source context during ingestion** | Normalisation should not erase original variable names, units, measurement method, sensor, spatial and temporal support, processing history, quality and uncertainty metadata. If you need that information later, it has to be there. |
| **Make mappings explicit** | When two source concepts are mapped to a common concept, record the mapping, its relationship type, and its provenance—who created it, when, against which definitions. Never silently treat a `closeMatch` as exact equivalence. |
| **Separate discovery from interpretation** | A GCMD keyword helps users find datasets. A CF `standard_name` helps interpret a scientific variable. A SOSA/SSN observation model describes how a result was produced. These are related but should not be collapsed into one generic metadata field. |
| **Treat comparability as an assessment, not a flag** | Do not return a Boolean "compatible: true". Explain what was checked: unit compatibility, concept mapping, observed property, procedure, sensor, spatial support, temporal support, processing, uncertainty. Some comparisons are valid for one purpose and unsuitable for another. |

---

## What These Standards Can't Do on Their Own

The standards provide useful foundations, but they don't automatically:

- Resolve every ambiguous term used by a provider.
- Determine whether two scientific measurements are comparable.
- Explain every processing assumption behind a dataset.
- Validate the quality of an observation.
- Resolve disagreements between sensors, models or researchers.

Two satellite products may disagree because of different sensor characteristics, acquisition times or processing choices. A semantic vocabulary can describe those differences, but it cannot decide which result is correct. That is a separate scientific and evidence-assessment problem.

The 2019 OGC Citizen Science Interoperability Experiment engineering report (OGC 19-083) gives a practical account of what this looks like in the real world [9]. It found that sharing common definitions was essential—but that the work also involves quality information, governance and community agreement, not just formats and vocabularies.

---

## Wrapping It All Up

Semantic interoperability is not one more schema that every environmental data provider should adopt. It is better understood as a set of complementary capabilities.

- **QUDT** describes quantities, units and dimensions.
- **SOSA/SSN** describes observations and the context in which they were produced.
- **SKOS** connects concepts across vocabularies.
- **NASA GCMD** provides a governed Earth-science classification and discovery vocabulary.
- **CF Conventions** provides consistent descriptions for scientific variables and their spatial and temporal context.
- **OGC Definitions** provides persistent, resolvable identifiers for geospatial concepts.

For an environmental data platform, here's the order I would approach integration:

1. **Adopt** existing standards and definitions wherever they fit.
2. **Integrate** through explicit mappings and crosswalks.
3. **Extend** only when a real domain requirement is not covered.
4. **Invent** something new only when the existing foundations genuinely leave a gap.

That order matters. We should not create a new unit vocabulary when QUDT already provides one, or invent another observation model without first understanding SOSA/SSN.

And most importantly: a technically successful data transformation is not the same thing as a scientifically valid comparison.

Two datasets can be structurally compatible and syntactically readable, yet still describe different things.

Two datasets can use the same concepts and units, yet still be unsuitable for direct comparison.

**Dimensional compatibility is not semantic compatibility. Semantic compatibility is not scientific comparability.**

That's the distinction I think environmental data interoperability needs to make explicit.

---

## References

1. [QUDT – Quantities, Units, Dimensions and Types](https://www.qudt.org/)
2. [QUDTLib – Java unit conversion library](https://github.com/qudtlib/qudtlib-java)
3. [W3C Semantic Sensor Network Ontology (SSN/SOSA)](https://www.w3.org/TR/vocab-ssn/)
4. [W3C SKOS Reference](https://www.w3.org/TR/skos-reference/)
5. [NASA GCMD Keyword Management System](https://gcmd.earthdata.nasa.gov/kms/)
6. [NASA CMR Science Keywords](https://wiki.earthdata.nasa.gov/spaces/CMR/pages/107387205/Science+Keywords)
7. [CF Conventions](https://cfconventions.org/)
8. [OGC Definitions Service](https://www.opengis.net/def)
9. [OGC Citizen Science Interoperability Experiment Engineering Report (OGC 19-083)](https://docs.ogc.org/per/19-083.html)
