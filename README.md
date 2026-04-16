# Network Data Analysis Coursework

KCL Network Data Analysis — Coursework 2026

This repository contains the code notebooks and generated figures for the Network
Data Analysis coursework. The written report is submitted separately as a PDF on
KEATS and includes the link to this repository on the cover page.

## Repository Structure

- `part1/` — Wikidata editor social network analysis
  - `network_small.ipynb` — small Wikidata editor network: Tasks A, B, C
  - `network_medium.ipynb` — medium Wikidata editor network: Tasks A, B, C
  - `network_large.ipynb` — large Wikidata editor network: Tasks A, B, C
  - `comparison.ipynb` — cross-network comparison and discussion
  - `*.png` — generated figures used by the notebooks/report
- `part2/` — Leeds road network spatial analysis
  - `task_a_road_network.ipynb` — road network construction, metrics, planarity
  - `task_b_accidents.ipynb` — accident distribution, K-function, Moran's I, intersection proximity
  - `task_c_voronoi.ipynb` — network Voronoi zones and marathon route search
  - `*.png` — generated figures used by the notebooks/report
- `docs/superpowers/` — planning/design notes used during development

## Data

The raw data files are not committed to the repository. The local `data/`
directory is ignored by git because it contains coursework datasets and larger
source files.

To rerun the notebooks, place the data files at the following paths:

```text
data/part1/small_network.csv
data/part1/medium_network.csv
data/part1/large_network.csv
data/part2/leeds_accidents.csv
```

Part 1 uses three selected CSV files from the coursework `datasets.zip`: one
small, one medium, and one large network. Part 2 uses the Leeds road traffic
accident data from data.gov.uk, merged locally into `leeds_accidents.csv`.
OpenStreetMap road network data is downloaded through `osmnx` when the Part 2
notebooks are run.

## Environment

The notebooks were run with Python 3 and the following main packages:

```text
pandas
networkx
numpy
matplotlib
geopandas
osmnx
spaghetti
pointpats
libpysal
esda
pyproj
shapely
jupyter
```

## Running Order

The notebooks are self-contained, but the recommended order is:

1. `part1/network_small.ipynb`
2. `part1/network_medium.ipynb`
3. `part1/network_large.ipynb`
4. `part1/comparison.ipynb`
5. `part2/task_a_road_network.ipynb`
6. `part2/task_b_accidents.ipynb`
7. `part2/task_c_voronoi.ipynb`

All notebooks have been executed with outputs saved.
