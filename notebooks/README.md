# Notebooks

## `lab3_prepare_my_place_2026-12-08.ipynb`

Lab 3, 8 December 2026: puts my Lab 2 place in my own dataset (`363b2cc8-dcac-4ef8-aed0-44464d365eee`) as one row, then measures how much of it is coral reef, seagrass and protected area, and adds it as one row to Group 21's shared dataset, *Group 21 - all places* (`b3f9ca56-12e3-4000-a2dc-907c66b7f17c`). Run it in an ODP Workspace: step 1, then steps 4 and 5. The 29 November version, `lab3_prepare_my_place.ipynb`, only prepares my own dataset.

## `module3_open_workspace.ipynb`

Module 3, *Open your Workspace*: checks a Small ODP Workspace, signs in without a key, opens my Module 2 dataset (`363b2cc8-dcac-4ef8-aed0-44464d365eee`), maps its five layers and saves them as `wild_coast_module3.gpkg` for QGIS.

### Run it in an ODP Workspace

Upload the notebook to any folder in the Workspace (I use `2026_11_test`), open it and run the cells in order. The layers are read from `layers/` next to the notebook if that folder exists, otherwise from this repository on GitHub. Do not `pip install odp-sdk` or `pyarrow` in a Workspace. The upload to ODP (last cell) is off by default.

## `wild_coast_seafloor.ipynb`

The Module 2 exercise: what the Wild Coast's seafloor has instead of seamounts, compared with South Africa's other coasts. Helper functions are in `wild_coast_analysis.py`.

### Run it

```bash
conda activate coa        # GeoPandas 1.1, matplotlib, Jupyter
cd notebooks
jupyter lab wild_coast_seafloor.ipynb
```

The first run downloads the data into `../data/` (about 160 MB, not committed): four GSFM layers from the Ocean Data Platform (open data, no key) and two Natural Earth layers. The results go to `../outputs/`.

### Data and licences

- Seafloor Geomorphic Features Map (GSFM): Seamounts, Canyons, Shelf and Slope, GRID-Arendal, CC BY 4.0, via the [Ocean Data Platform](https://app.hubocean.earth/). Harris, P.T., Macmillan-Lawler, M., Rupp, J., Baker, E.K. (2014), Geomorphology of the oceans, Marine Geology 352: 4-24, doi:10.1016/j.margeo.2014.01.011.
- [Natural Earth](https://www.naturalearthdata.com/) 1:10m coastline and countries, public domain.

The derived files in `../outputs/` keep the GSFM's CC BY 4.0 licence.
