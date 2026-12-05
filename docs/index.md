---
hide:
  - navigation
  - toc
---

# ODP Academy, Working with Ocean Data on ODP

<div class="story" markdown="1">

<header class="cover bleed">
  <img src="img/south-coast-sea.jpg" alt="Rocky shore and the Indian Ocean on the KwaZulu-Natal South Coast">
  <div class="cover-text">
    <p class="kicker">ODP Academy · November to December 2026</p>
    <h2>Working with Ocean Data, from the coast I grew up on</h2>
    <p class="dek">My progress in HUB Ocean's course on the Ocean Data Platform, and what one question about the Wild Coast seafloor led to.</p>
    <p class="byline">Linda Angulo Lopez · updated 4 December 2026</p>
    <span class="scroll-cue">Scroll to read ↓</span>
  </div>
  <span class="credit">Photo: the Indian Ocean at Margate, KwaZulu-Natal South Coast, by <a href="https://www.flickr.com/photos/65695019@N07/54280264565">Bernard Dupont</a> (CC BY-SA 2.0), via Flickr.</span>
</header>

<div class="read lead" markdown="1">

I am following [*Working with Ocean Data on ODP*](https://www.hubocean.earth/odp-academy-wiomsa-training), a free online course from [HUB Ocean](https://www.hubocean.earth/), [WIOMSA](https://www.wiomsa.org/) (the Western Indian Ocean Marine Science Association) and [SeaSketch](https://www.seasketch.org/). It runs from 12 November to 18 December 2026, 2 to 4 hours a week, with a new module every Thursday. The lessons are on ODP Academy; the data is on the [Ocean Data Platform](https://app.hubocean.earth/) (ODP).

This site shows where I am, module by module. It is a log, so it will change.

</div>

<div class="read" markdown="1">

<span class="section-label">Where I start from</span>

## A botanist from the Wild Coast

I grew up on the Wild Coast in South Africa, on the Indian Ocean, and trained as a botanist. I am a Full Stack GIS Developer, with more than 25 years of work across Europe and Africa in environmental governance, landscape ecology and research infrastructures. Since September 2025 I have been a Partnerships Specialist at Software Heritage. More about me on [my personal site](https://lindangulopez.github.io/personal_knowledge_base/).

QGIS and Python are daily tools for me; ocean data is newer.

</div>

<div class="read" markdown="1">

<span class="section-label">Module 2 exercise</span>

## The Wild Coast seafloor

For a Module 2 lesson I downloaded ODP's global seamount layer, and found no seamount anywhere near the coast I grew up on. So I asked: **what does the Wild Coast's seafloor have instead, and how does it compare with the rest of South Africa's coast?**

</div>

<section class="sidecar" markdown="1">
  <figure class="side-media">
    <img src="img/wild-coast/map_overview.png" alt="South Africa's shelf, canyons and seamounts, with the Wild Coast highlighted">
    <figcaption>South Africa's shelf, canyons and seamounts, with the Wild Coast highlighted. Data: Seafloor Geomorphic Features Map, GRID-Arendal (CC BY 4.0), via ODP.</figcaption>
  </figure>
  <div class="side-text" markdown="1">
<div class="step" markdown="1">

### Four reaches, 302 points

I split South Africa's mainland coast into four reaches (West, South, Wild Coast, KwaZulu-Natal) and placed a point every 10 km along it. At each point I measured the distance to the nearest seamount and the width of the shelf, and I counted the canyons within 100 km of the coast.

</div>
<div class="step" markdown="1">

### Four open layers

The seamounts, canyons, shelf and slope come from the Seafloor Geomorphic Features Map on ODP, read through its OGC API Features with no key. The code is a [notebook](https://github.com/lindangulopez/odp-academy-2026/blob/main/notebooks/wild_coast_seafloor.ipynb); the method and its limits are on the [exercise page](module-2-wild-coast.md).

</div>
<div class="step" markdown="1">

### Five layers, one DOI

The layers I derived are a dataset on Zenodo, [doi:10.5281/zenodo.24659418](https://doi.org/10.5281/zenodo.24659418), CC BY 4.0, as their sources: (i) my Lab 2 place, (ii) the 23 protected-area zones of the Wild Coast, (iii) the seamount, canyons and shelf clipped to it. The same dataset is on ODP, in my course group's collection, with the DOI in its citation.

</div>
  </div>
</section>

<div class="numbers">
  <div class="num"><strong>~190 km</strong><span>to the nearest seamount from the Wild Coast</span></div>
  <div class="num"><strong>14 km</strong><span>median shelf width, against 76 km on the South coast</span></div>
  <div class="num"><strong>3.2</strong><span>canyons per 100 km of coast, the most in South Africa</span></div>
  <div class="num"><strong>6.4 km</strong><span>from shore to the closest canyon, the closest in the country</span></div>
</div>

<section class="sidecar flip" markdown="1">
  <figure class="side-media">
    <img src="img/wild-coast/map_wild_coast.png" alt="The Wild Coast close up: a narrow shelf with canyons just offshore">
    <figcaption>The Wild Coast close up: a narrow shelf, with canyons just offshore.</figcaption>
  </figure>
  <div class="side-text" markdown="1">
<div class="step" markdown="1">

### Canyons, not seamounts

The hypothesis holds. The Wild Coast's shelf is a narrow strip; only KwaZulu-Natal is as narrow. Two shelf-incising canyons come within 8 km of shore. Its deep-sea features are canyons cutting towards the coast, not seamounts.

</div>
<div class="step" markdown="1">

### What it cannot say

A narrow shelf brings the Agulhas Current and deep water close to the coast, and canyons can channel deep water and nutrients towards the shelf. Whether that shapes the Wild Coast's marine life, for example around the Pondoland Marine Protected Area, is a question this geomorphology alone cannot answer.

</div>
  </div>
</section>

<section class="sidecar" markdown="1">
  <figure class="side-media">
    <img src="img/lab2/qgis_exo2_view.png" alt="QGIS view of the Lab 2 project: the Port St Johns canyons just south of the Pondoland MPA, with the Hluleka and Dwesa-Cwebe MPAs">
    <figcaption>The two shelf-incising canyons off Port St Johns (orange) inside my place (yellow), just south of the Pondoland Marine Protected Area (green). Data: GSFM canyons, GRID-Arendal (CC BY 4.0); ProtectedSeas Navigator V2 (CC BY 4.0), via ODP; basemap © OpenStreetMap contributors.</figcaption>
  </figure>
  <div class="side-text" markdown="1">
<div class="step" markdown="1">

### Lab 2: Map my place

For the course's Lab 2, I drew my place where the exercise pointed: **Port St Johns canyons**, about 50 km across. Why: two submarine canyons cut the narrow shelf within 8 km of the shore here, near the coast where I grew up.

</div>
<div class="step" markdown="1">

### Just outside the MPA

The two canyons that come closest to the Wild Coast's shore lie just south of the Pondoland Marine Protected Area. Only 7% of one is inside it, and none of the other. Details on the [Module 2 page](module-2-gis.md#lab-2-port-st-johns-canyons).

</div>
  </div>
</section>

<div class="read" markdown="1">

<span class="section-label">Module 3, GeoAI</span>

## What lives in my place?

The seafloor said canyons, not seamounts, but nothing about what lives there. In Module 3 I asked an AI coding agent to bring the first ecological data into ODP for my place.

</div>

<section class="sidecar flip" markdown="1">
  <figure class="side-media">
    <img src="img/module3/obis_records_port_st_johns.png" alt="OBIS records inside my place, the Port St Johns canyons: dense in the inshore north-west corner, sparse offshore">
    <figcaption>OBIS species records inside my place, the Port St Johns canyons (red), from the notebook run in my ODP Workspace. Data: OBIS (obis.org), 29 November 2026.</figcaption>
  </figure>
  <div class="side-text" markdown="1">
<div class="step" markdown="1">

### An AI helper, with rules

The course gives a helper file for AI assistants: how ODP works, and what the AI must never do, such as ask for my API key. With it, Claude Code wrote a [notebook](https://github.com/lindangulopez/odp-academy-2026/blob/main/notebooks/lab3_ai_helper_obis_species.ipynb) that reads my place from ODP, fetches the OBIS species records inside it, and writes them back to a new ODP dataset with full metadata. I ran it and checked each step.

</div>
<div class="step" markdown="1">

### 4,071 records, one source left out

OBIS holds 4,172 records inside my place, from 37 source datasets, 1900 to 2026: mostly line-fish, such as groupers, sea breams and tiger sharks, then molluscs and algae. One source, a museum fish collection, is marked Restricted, so its 101 records stay out. The other 4,071, of 762 taxa, are on ODP under the strictest licence among them, CC BY-NC 4.0.

</div>
<div class="step" markdown="1">

### Where people have looked

The records crowd the inshore corner near Port St Johns and thin out over the canyons. That says more about where people have surveyed than about what lives offshore. How it was done: [Lab 3, step by step](module-3-lab3-ready-tutorial.md).

</div>
  </div>
</section>

<div class="read" markdown="1">

<span class="section-label">Module 4, Plan</span>

## From two canyons to the sardine run coast

Module 4 asked for one area we would propose for protection, sketched in the course's SeaSketch project and shared with our group. I started from my Lab 2 place and ended with a much larger question.

</div>

<section class="sidecar" markdown="1">
  <figure class="side-media">
    <img src="img/module4/lab4_sardine_run_coast.jpg" alt="My Lab 4 sketch in SeaSketch: a large proposed area from the Pondoland MPA past Durban and far out to sea, over ecologically significant areas and seamounts">
    <figcaption>My Lab 4 sketch, <em>Pondoland to Durban: the sardine run coast</em> (yellow), with the course places (orange), ecologically significant areas (purple) and seamounts (red). Data: Convention on Biological Diversity; Yesson et al. (2011); InterRidge; WIO Intro 2026 participants, via ODP (CC BY 4.0); basemap © Mapbox, © OpenStreetMap contributors.</figcaption>
  </figure>
  <div class="side-text" markdown="1">
<div class="step" markdown="1">

### Lab 4: Our proposals

My sketch runs from the Pondoland Marine Protected Area past Durban and out to the deep sea. Why: this coast has South Africa's narrowest shelf, with canyons cutting close to shore, and the sardine run passes along it every winter. I would protect it as one connected area, with controlled zones that keep local fishers' access.

</div>
<div class="step" markdown="1">

### About the size of France

Drawn zoomed out, with no grid or coordinate input, the sketch came to about 552,000 km². Part of it probably lies beyond South Africa's 200-nautical-mile zone, in the high seas, where no single country can declare an MPA. I kept it, because the scale is the question: protect the whole system, or its pieces?

</div>
<div class="step" markdown="1">

### Next: the sardines

The global seafloor data flags the canyons but says nothing about the fish. So I built a SeaSketch project of my own, [Sardine Run Coast](https://www.seasketch.org/sardine-run-coast/app), live since 4 December. Next come the data layers: species records and sea temperature from ODP. The plan is on the [Module 4 page](module-4-plan.md#next-a-sardine-run-project).

</div>
  </div>
</section>

<section class="sidecar flip" markdown="1">
  <figure class="side-media">
    <a href="https://www.seasketch.org/sardine-run-coast/app" title="Open the Sardine Run Coast project in SeaSketch"><img src="img/module4/sardine_run_coast_overlays.jpg" alt="The Sardine Run Coast project in SeaSketch, Port Shepstone to Coffee Bay: the shelf, canyons, coast points, Wild Coast MPAs, an ecologically significant area over the canyons, and sardine observations. Click to open the project."></a>
    <figcaption>My <a href="https://www.seasketch.org/sardine-run-coast/app">Sardine Run Coast</a> project, from Port Shepstone to Coffee Bay; click the map to open it. Shelf and canyons (blue), coast points every 10 km (purple dots), Wild Coast MPAs (green), ecologically significant areas (mauve), sardine observations (orange squares). Data: GSFM, GRID-Arendal; ProtectedSeas Navigator V2; both CC BY 4.0, via ODP; Convention on Biological Diversity; iNaturalist; basemap © Mapbox, © OpenStreetMap contributors.</figcaption>
  </figure>
  <div class="side-text" markdown="1">
<div class="step" markdown="1">

### Sardine Run Coast

My own SeaSketch project, live since 4 December. Five layers come from my course work: the shelf, canyons, seamounts, coast points with shelf width, and the Wild Coast MPAs. Two more come from the SeaSketch data library: ecologically significant areas and sardine observations. A sketch class, *Sardine Run Zone*, lets anyone propose a restricted, controlled or seasonal zone, clipped to South Africa's waters.

</div>
<div class="step" markdown="1">

### Significant, but not protected

On the map, an Ecologically or Biologically Significant Area runs along the shelf edge from Port Shepstone to below Port St Johns, and it covers the two canyons that the Pondoland MPA leaves out. The Convention on Biological Diversity already flags the area my Lab 2 question pointed to.

</div>
<div class="step" markdown="1">

### Few sardines on record

The sardine layer, from iNaturalist, shows only a few grid cells, near Scottburgh and on the northern Pondoland coast. As the layer itself warns, that shows where people have observed, not where sardines are. Next: the OBIS records, for the sardine and the animals that follow it.

</div>
  </div>
</section>

<section class="sidecar" markdown="1">
  <figure class="side-media">
    <a href="https://www.seasketch.org/sardine-run-coast/app" title="Open the Sardine Run Coast project in SeaSketch"><img src="img/module4/sardine_run_zone_report.jpg" alt="The southern end of a test Sardine Run Zone in SeaSketch, from Port St Johns past Coffee Bay towards KuGompo City, with its size report: 24,874 km², 2.3% of South Africa's EEZ, none in the high seas. Click to open the project."></a>
    <figcaption>A test <em>Sardine Run Zone</em> (grey), its southern end past Coffee Bay, with the size report SeaSketch gives for each zone: 24,874 km², 2.3% of South Africa's EEZ, none in the high seas; click the map to open the project. Data: GSFM, GRID-Arendal; ProtectedSeas Navigator V2; both CC BY 4.0, via ODP; Convention on Biological Diversity; Marine Regions; basemap © Mapbox, © OpenStreetMap contributors.</figcaption>
  </figure>
  <div class="side-text" markdown="1">
<div class="step" markdown="1">

### Draw your own zone

You can use the [app](https://www.seasketch.org/sardine-run-coast/app) to draw your own sardine run zone and say how it should be protected. SeaSketch clips it to South Africa's waters and reports its size straight away.

</div>
<div class="step" markdown="1">

### What the form asks

When you draw a zone, the form asks how strongly it should be protected, which fishing should continue (shore and subsistence fishing, beach-seine netting for sardines, line fishing), whether the rules should apply all year or only during the run, and why you chose that spot.

</div>
<div class="step" markdown="1">

### Join the project

Over the holidays I will add OBIS records of sardine and the animals that follow it. Draw a zone and join the discussion in the [app](https://www.seasketch.org/sardine-run-coast/app), or help with the data on [GitHub](https://github.com/lindangulopez/odp-academy-2026/issues).

</div>
  </div>
</section>

<div class="read" markdown="1">

## Let's talk

I am at my best where ecology, data and people meet: a partnership to build, a data system to put right, a landscape to model with the people who live in it. Does your team have one of those? Let's meet.

<div class="actions" markdown="1">
[Connect on LinkedIn](https://www.linkedin.com/in/lindangulopez/){ .md-button .md-button--primary }
[GitHub](https://github.com/lindangulopez){ .md-button }
[ORCID](https://orcid.org/0009-0009-5689-7148){ .md-button }
[Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Angulo%20Lopez%2C%20Linda%22){ .md-button }
</div>

</div>

<div class="read" markdown="1">

<span class="section-label">The course at a glance</span>

## Five steps to the certificate

**Course completed on 4 December 2026.** There is a certificate for each module, and one for the whole course if all four modules are done by **Friday 18 December**. The dates and the closing webinar are on [Learning path](learning-path.md).

</div>

<div class="cards" markdown="1">
<div class="card done" markdown="1">
<span class="when">Tue 3 Nov</span>

#### [Welcome and Sign-up](welcome.md)

ODP account, the three areas of ODP, QGIS or ArcGIS installed.

<span class="badge">Done, 4 of 4 lessons</span>
</div>
<div class="card done" markdown="1">
<span class="when">Fri 13 Nov</span>

#### [1. Explore](module-1-explore.md)

Finding and looking at ocean data in the ODP Catalog.

<span class="badge">Done</span>
</div>
<div class="card done" markdown="1">
<span class="when">Thu 19 Nov</span>

#### [2. GIS](module-2-gis.md)

ODP data in QGIS or ArcGIS, Lab 2: Map my place.

<span class="badge">Done, certificate 22 Nov</span>
</div>
<div class="card done" markdown="1">
<span class="when">Thu 26 Nov</span>

#### [3. Code](module-3-code.md)

Notebooks in an ODP Workspace, Python and R, Lab 3: Our places together.

<span class="badge">Done, certificate 29 Nov</span>
</div>
<div class="card done" markdown="1">
<span class="when">Thu 3 Dec</span>

#### [4. Plan](module-4-plan.md)

Marine spatial planning in SeaSketch, Lab 4: Our proposals.

<span class="badge">Done, course completed 4 Dec</span>
</div>
</div>

</div>
