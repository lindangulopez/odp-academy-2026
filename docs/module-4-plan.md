# Module 4: Plan

**Opened Thursday 3 December 2026. Done 4 December: the course is complete.** Next, a deeper dive over the holidays.

Marine spatial planning in SeaSketch, with data from ODP.

- [x] Welcome to Plan: the 6-minute introduction to SeaSketch
- [x] Lab 4: Our proposals, posted in "Group 21 Proposals"
- [x] Final Remarks
- [ ] Optional: build your own project, as a [sardine run project](#next-a-sardine-run-project)
    - [x] Create your own project: [Sardine Run Coast](https://www.seasketch.org/sardine-run-coast/app), 4 December
    - [x] Add data layers: five of my own with metadata, two from the SeaSketch data library, 4 December
    - [x] Add a sketch class: *Sardine Run Zone*, with skip logic, clipped to South Africa's EEZ, 4 December
    - [x] Reports: the Size card works. A test zone off the KwaZulu-Natal South Coast is 12,456 km², 1.2% of South Africa's EEZ, of which 3,756 km² in the territorial sea and none in the high seas. Overlap cards are next, see [what got in the way](#what-got-in-the-way)
- [ ] Closing webinar, Thursday 10 December, 12:00 EAT (10:00 Paris)

## Lab 4: Pondoland to Durban, the sardine run coast

![My Lab 4 sketch in SeaSketch, from the Pondoland MPA past Durban and far out to sea](img/module4/lab4_sardine_run_coast.jpg)
<small>My sketch (yellow), with the course places (orange), ecologically significant areas (purple) and seamounts (red). Data: Convention on Biological Diversity; Yesson et al. (2011); InterRidge; WIO Intro 2026 participants, via ODP (CC BY 4.0); basemap © Mapbox, © OpenStreetMap contributors.</small>

The lab: sketch one area you would propose for protection in the course's SeaSketch project, give it a name and a line on why, and share it in your group's forum topic.

- **Name:** Pondoland to Durban: the sardine run coast
- **Why here?** This coast has South Africa's narrowest shelf, with canyons cutting close to shore, and the sardine run passes along it every winter. I'd protect it as one connected area, from the Pondoland MPA to Durban and out to the deep sea, with controlled zones that keep local fishers' access.
- **Size:** about 552,000 km², nearest port Durban.
- **Map view:** [SeaSketch bookmark](https://www.seasketch.org/wiomsa-hubocean-2026/bookmarks/9450ace4-3dec-4cf4-9095-35b0c0551d93)

I meant to draw a box of about 50 by 50 km over the two canyons off Port St Johns, my [Lab 2 place](module-2-gis.md#lab-2-port-st-johns-canyons). SeaSketch has no grid and no coordinate input, and drawn zoomed out the area grew to about the size of France. I kept it, because the scale raises the question I want to discuss: protect a whole system, which needs national MPAs and the High Seas Treaty (BBNJ) to work together, or its pieces, starting with the canyons at Pondoland's edge? Part of the area probably lies beyond South Africa's 200-nautical-mile zone.

What I am not claiming: the seafloor data I used is global, at about 1 km resolution, so it flags the canyons but says nothing about what lives in them.

For anyone doing Lab 4: zoom in before you draw, and check the size under *View Attributes* before you post.

## How I will position the Wild Coast study

My [Lab 2](module-2-gis.md#lab-2-port-st-johns-canyons) ended on a planning question: two shelf-incising canyons lie just outside the Pondoland Marine Protected Area, off Port St Johns. Module 4 is where that question meets planning. This is how I want to frame it in the [Zenodo article](learning-path.md#after-the-course-a-zenodo-article) I write over the holidays.

**An open-data screening note.** The study shows what freely available global data on ODP can, and cannot, tell us about a real conservation question on the Wild Coast, and it ends on a proposal others can test. What is new is the open, reproducible route from a global file to a specific question at the edge of an MPA. It does not discover the canyons, and it does not by itself justify a new boundary.

**Why this framing.** The seafloor map I used is global, at about 1 km resolution. South Africa's own marine mapping is far more detailed, notably the National Biodiversity Assessment (2018) and the work behind the 2019 MPA expansion. It very likely knows these canyons, and the Pondoland boundary may have been drawn where it is for a reason, such as fishing access near Port St Johns. So the strong claim is a question: *open global data flag two near-shore canyons just outside Pondoland; was that boundary a deliberate choice, and does the evidence support extending it?*

### Three angles, in order

| Angle | Core of the article | For whom | Risk |
| --- | --- | --- | --- |
| **1. Conservation screening (lead)** | Canyons against the MPA edge; evidence on coral habitat, fishing effort and species records; the proposal as a testable question | WIOMSA and ODP community, South African marine planners | Overclaiming if the evidence is thin |
| **2. Open, reproducible workflow (methods)** | The same result from a notebook, QGIS and ArcGIS Online, all archived with a DOI and a SWHID; the pitfalls I met on ODP | Open science and research data | Turning into a tool paper |
| **3. Justice lens (discussion only)** | Who uses this coast, who decides its boundaries, the disputes over offshore exploration | My wider network | Needs community voices and sources; not the core without them |

The AI-assisted GIS gets one short paragraph in the methods, with an AI-use statement. The question, not the tool, is the story.

### Before I write

1. **What already exists.** The National Biodiversity Assessment 2018 marine report, any Ecologically or Biologically Significant Area (EBSA) over Pondoland, the 2019 regulations for the Pondoland zones, and any published work on the canyons off Port St Johns or the Mzimvubu. If someone has asked this question before, I cite them and build on it.
2. **Other protection.** Whether the canyons are already covered by measures outside the MPA, such as fishing restrictions: ProtectedSeas lists more than MPAs.
3. **Who to ask.** One email to someone at SANBI, the national environment department or a Wild Coast organisation before I publish a boundary proposal.

### Working titles

- *Canyons at the edge of protection: an open-data screening of the Wild Coast seafloor, South Africa*
- *No seamounts, but canyons: what open global data say about the Wild Coast and the Pondoland MPA*

## Next: a sardine run project

<img src="../img/module4/sardine-run-coast-logo.png" alt="Sardine Run Coast logo: a shoal of sardines moving north-east along a narrow shelf" width="128" align="right">

**The project is live: [Sardine Run Coast](https://www.seasketch.org/sardine-run-coast/app).**

Two things I learned setting it up: (i) the map extent is easier to draw after zooming out in the small settings map; (ii) Mapbox's `satellite-v9` style failed with an error about missing `seasketch:interactivity_settings`, so I uploaded a style of my own with Sentinel-2 cloudless 2024 imagery from EOX (CC BY-NC-SA 4.0) and an empty `metadata` block.

### What is in it, 4 December

- **Layers.** Five of my own, uploaded as GeoJSON with source, licence and limits in their metadata: canyons, shelf, seamounts, coast points with shelf width, and the 23 Wild Coast MPA zones. Two from the SeaSketch data library: Ecologically or Biologically Significant Areas (CBD) and sardine observations (iNaturalist).
- **Geography.** South Africa's EEZ and territorial sea, from MarineRegions. Sketches are clipped to them, so land and the high seas are cut off.
- **Sketch class, *Sardine Run Zone*.** Fields for why here, protection level (restricted, controlled or seasonal), which months (only for seasonal zones), what fishing stays allowed (only when the zone is not restricted), anchoring, tourism, what it protects, who should be consulted, and the sketcher's knowledge of the place.
- **First finding.** An EBSA covers the shelf edge from Port Shepstone to below Port St Johns, including the two canyons the Pondoland MPA leaves out.

### What got in the way

- **Colour by protection level.** The style reads the field with a Mapbox `case` expression, and test sketches stay grey: the style is not finding the stored answer yet. Next: label the field's raw value on the map to see whether SeaSketch stores the option's label or its value.
- **Report.** The Size card works; the overlap cards are still to build. The cards I want: size, and overlap with the Wild Coast MPAs, canyons, EBSAs and shelf, so that each proposal shows how much canyon or EBSA lies outside existing protection.
- **The iNaturalist layer** calls *Sardinops sagax* "Pacific Sardine", a confusing name on this coast, and shows observation effort, not where sardines are. The OBIS records are still to come.
- **My own error.** The shelf layer's `area_km2` holds the area of the global polygon before clipping. To fix in the notebook.

The four optional lessons of Module 4 show how to build a SeaSketch project of one's own: (i) create the project, (ii) add data layers, (iii) add a sketch class, (iv) set up reports. I will use them to ask what my Lab 4 area leaves open: **where along this coast do the sardines, and the animals that follow them, actually occur, and how much of that is protected?**

The sardine run is the winter movement of sardine (*Sardinops sagax*) up South Africa's east coast, from the Eastern Cape into KwaZulu-Natal, usually between June and July. It follows a band of cooler water close inshore, which is possible here because the shelf is so narrow. Dolphins, sharks, gannets and beach-seine netters follow it.

What I am not claiming: this is a screening exercise with open data, not a stock assessment. The KwaZulu-Natal Sharks Board and the fisheries department monitor the run; their reports come first.

### Plan, by period

**Before the webinar (5 to 9 December): the project and its layers.**

- Create a SeaSketch project, *Sardine run coast*, with South Africa's EEZ as its planning area. Done on 4 December: [Sardine Run Coast](https://www.seasketch.org/sardine-run-coast/app), public, with an About page and eight interface languages, Zulu among them. Sketches beyond the EEZ are cut off, which settles the high-seas question for this project.
- Layers: (i) my Lab 4 sketch, exported as GeoJSON; (ii) my Lab 2 place and the Group 21 places; (iii) ProtectedSeas, filtered to South Africa; (iv) the canyons and shelf from my [Zenodo dataset](https://doi.org/10.5281/zenodo.24659418); (v) OBIS records of sardine and of three followers, common dolphin (*Delphinus delphis*), Cape gannet (*Morus capensis*) and bronze whaler shark (*Carcharhinus brachyurus*), fetched with the [Lab 3 notebook](module-3-lab3-ready-tutorial.md) adapted to these species and written to ODP.
- Each layer's source and licence in its description.
- Deliverables: the project link (done), five layers published (done, plus two from the library), the OBIS sardine dataset on ODP (to do).

**Before the course closes (10 to 18 December): sketch class and report.**

- A sketch class, *Sardine run zone*, with fields for: protection level (controlled or restricted); allowed fishing, with beach-seine netting as its own choice; season (all year, or June to August only); and, with skip logic, the communities consulted.
- A report that measures, for any sketch: area, overlap with existing MPAs, canyons and shelf inside it, and the number of sardine and follower records.
- Test it on my Lab 4 sketch and on a smaller canyon box off Port St Johns, and compare the two.
- Deliverables: a working report, a screenshot, and the project link posted in "Group 21 Proposals".

**Over the holidays (19 December to January): the analysis.**

- A notebook that adds sea surface temperature for June and July (Copernicus Marine, if it is on ODP or readable from it) and plots the sardine records by month and by distance along the coast, against shelf width from Module 2.
- A short section on sardines in the [Zenodo article](learning-path.md#after-the-course-a-zenodo-article), or a separate dataset with its own DOI, and the code archived in Software Heritage with a SWHID.
- Deliverables: the notebook, the dataset DOI, the SWHID.

### Risks, and what I will do about them

- **OBIS records are sparse and follow survey effort**, as Lab 3 showed for my place. Measure: report records as presence only, with the number of source datasets, and map where people have looked, not only what they found.
- **The run is seasonal and varies from year to year.** Measure: group records by month and year, and never read one year as typical.
- **Licences differ**, some OBIS sources are CC BY-NC 4.0. Measure: publish under the strictest licence among the sources, as in Lab 3.
- **Time.** This runs alongside my work. Measure: the first two periods fit the course dates; the analysis is optional and can wait.

### Success, as outcomes

A public SeaSketch project with five documented layers, a sketch class and a working report; one OBIS dataset on ODP; one notebook with a DOI and a SWHID. Results, not intentions.

### Principles

Open data and open code, cited and archived. Local knowledge before global layers: one email to the Sharks Board or a Wild Coast organisation before any boundary is published as more than a course exercise.

Who should decide where a marine protected area ends: the map, or the people who live from that sea?
