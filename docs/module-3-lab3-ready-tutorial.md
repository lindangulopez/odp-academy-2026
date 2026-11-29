# Tutorial: getting ready for Lab 3

**Linda Angulo Lopez, 29 November 2026.** ODP Academy, *Working with Ocean Data on ODP*, Module 3: Code, before *Lab 3: Our places together*.

Lab 3 brings each person's Lab 2 place into code, measures it, and adds it as one row to a shared group table. The notebook does the measuring. Before it can run, three things must be in place on ODP: (i) my own dataset, with my place as its only row, (ii) the group dataset, empty, that everyone can write to, and (iii) both in the group's collection. This tutorial is how I set them up for Group 21, including the three mistakes I made on the way.

## 1. The group dataset (one person per group)

If your group page has no "Group dataset" link under Lab 3, say in the group chat that you will make it, so there are not two. Then, in **My Data → Add New Dataset**:

| Field | What I wrote |
| --- | --- |
| Name | Group 21 - all places |
| Description | Shared Lab 3 dataset for WIO Intro 2026, Group 21 (ODP Academy, "Our places together"). One row per group member: the place each of us drew in Lab 2, with how much of it is coral reef, seagrass and protected area, added from the Lab 3 notebook. |
| Tags | ODP Academy, WIO Intro 2026, Group 21, Lab 3, our places, marine protected areas |

Upload no files: the dataset stays empty, and each person's notebook adds its own row and makes the table.

Then **Manage Access**: the group as **Editor**, so everyone can add their row, and *WIO Intro 2026 - All* as **Viewer**, so the course can see it. Check the page afterwards: Editors must list the group. Mine listed it under Viewers, and a Viewer gets "403 Forbidden" when the notebook writes.

Leave **Publish Status** at *Unpublished*. A group dataset does not need the public catalog. I clicked *Request To Publish*, and while a dataset is *In Review* its access settings are locked: I could no longer add the group as Editor, and had to ask HUB Ocean to do it.

As Provider I gave the group, not myself: *WIO Intro 2026 - Group 21*, kind *org*, with no email.

## 2. My own dataset: look before you change it

The notebook reads my place from the table of my own dataset, so that table must hold one row: my Lab 2 place. Mine is *Wild Coast seafloor and protected areas (Group 21 - Linda)*. Before changing anything, I looked at what it held, in a Workspace:

```python
from odp.client import Client

cli = Client()
MY_ID = "363b2cc8-dcac-4ef8-aed0-44464d365eee"

t = cli.dataset(MY_ID).table
print(t.stats().num_rows, "rows", t.schema().names)
```

It said 21 rows, with the columns `site_name`, `designation`, `note`, `geometry`: the protected areas in Tanzania. They came from part 5 of the course notebook *Reading and writing ODP data (Python)*, which writes the Tanzania result into a practice dataset. My dataset's UUID was in that cell, so the course table went into my real dataset.

Three UUIDs look alike: my own dataset, my practice dataset and the group dataset. Twice I pasted the wrong one. A check at the top of a cell catches it before anything is written:

```python
GROUP_ID = "c67bd440-2888-40c1-95a6-41ab4a95d954"   # Group 21 - all places
assert MY_ID != GROUP_ID, "That is the shared group dataset, not my own"
```

## 3. Replace the table with my place

My place is a GeoJSON file with one polygon and two fields, `name` and `why`. Upload it to the dataset, then ingest it as the table:

```python
import urllib.request

MY_PLACE = "https://raw.githubusercontent.com/lindangulopez/odp-academy-2026/main/outputs/lab2/my_place.geojson"

ds = cli.dataset(MY_ID)
fid = ds.files.upload("my_place.geojson", urllib.request.urlopen(MY_PLACE).read())

try:
    ds.table.stats()
    has_table = True
except Exception:
    has_table = False

if has_table:
    ds.files.ingest(fid, opt="drop")   # remove the old table, make a new one from the file
else:
    ds.files.ingest(fid)               # no table yet: make one from the file
```

Use `drop`, not `truncate`. Truncate empties the table but keeps its columns, and my place has different ones, so ODP refuses it. Drop removes the table and builds a new one from the file.

Then check:

```python
rows = cli.dataset(MY_ID).table.select().all().dataframe()
assert len(rows) == 1
print("Ready for Lab 3:", rows.loc[0, "name"])
```

`Ready for Lab 3: Port St Johns canyons`. On the dataset page: *Number of rows: 1, Number of columns: 3*.

The same can be done by hand: **Upload files**, then **Ingest file to table**. The notebook version shows what is there before it is replaced, and checks the result.

The whole notebook: [`lab3_prepare_my_place.ipynb`](https://github.com/lindangulopez/odp-academy-2026/blob/main/notebooks/lab3_prepare_my_place.ipynb).

## 4. Both datasets in the group's collection

The group's collection, *WIO Intro 2026 - Group 21 - our places*, gathers everyone's datasets. A dataset is added from its own page, not from the collection: under **Collection**, click **⊕**, and paste the **collection's ID**. It is the UUID on the collection's page, not a dataset's.

Group 21's collection now holds Angela's and Pawani's datasets, the group dataset, and mine.

## 5. Metadata worth filling in

My dataset is shared by link and in review for the public catalog, so its page is the first thing a reader sees.

**Citation.** The *Text* box takes the full citation, the *Doi* box only the DOI, without `https://doi.org/`. The layers of my Module 2 exercise are on Zenodo, so the citation points there:

> Angulo Lopez, L. (2026). Wild Coast seafloor and protected areas: derived layers, Eastern Cape, South Africa (ODP Academy 2026) [Data set]. Zenodo. [doi:10.5281/zenodo.24659418](https://doi.org/10.5281/zenodo.24659418). Derived from: ProtectedSeas Navigator V2 (CC BY 4.0); Seafloor Geomorphic Features Map, GRID-Arendal (CC BY 4.0), Harris et al. (2014), Marine Geology 352: 4-24.

A DOI can be had the same evening: on Zenodo, *New upload*, resource type *Dataset*, **Reserve DOI**, upload the files, publish.

**Licence.** The dataset on ODP is under the Open Data Commons Open Database License ([ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)); the files on Zenodo are under CC BY 4.0, as their sources.

**Provider.** Name, a one-line description and a website. The Email field is shown to everyone who can open the dataset: leave it empty if the dataset is shared by link.

## When it goes wrong

| What you see | Why | What to do |
| --- | --- | --- |
| Your own table has rows that are not your place | A practice cell wrote to the wrong UUID | Look first, then ingest your place with `drop` |
| `403 Forbidden` with `table_id=PASTE-...` in the URL | The UUID is still the placeholder text | Paste the real UUID between the quotes |
| `403 Forbidden` when the group writes | The group is Viewer, not Editor | Manage Access → group as Editor |
| Manage Access will not save | The dataset is *In Review* for publishing | Ask HUB Ocean in Slack or Discussions |
| The ingest is refused | `truncate` keeps the old columns | Use `drop` |
| *Add to Collection* asks for an ID | It wants the collection's UUID | Copy it from the collection's page |
| The file is listed twice under *Uploaded files* | The cell ran twice | Harmless; only the table counts |

## What this shows

Writing to ODP from code is quick, and so are mistakes: one wrong UUID put 21 Tanzanian protected areas into a dataset about South Africa, under review for the public catalog. Two habits would have stopped it: look at a table before changing it, and make every cell that writes refuse any UUID but the one it is meant for.

Which of your datasets would you least want a practice cell to write to?
