# A Preliminary Bio-Geotechnical Stability Index for Volcanic Slopes with Elephant Grass in Bali

## Modeled factor of safety and AHP-weighted BGSI under existing conditions

[Open the notebook](FS_and_AHP_Weighted_BGSI.ipynb) · [View the original PNG](figures/FS_BGSI_Existing_Conditions.png) · [Request the study data](#data-availability)

The maps show the same slope under existing conditions. The **left panel** shows the factor of safety (FS) from a static infinite-slope model. The **right panel** shows the Bio-Geotechnical Stability Index (BGSI) calculated with 15 weights from the Analytic Hierarchy Process (AHP).

![Modeled factor of safety on the left and AHP-weighted BGSI on the right. White circles identify T04, V01, V02 and V03.](figures/FS_BGSI_Existing_Conditions.png)

*Original study output.* The model uses a vertical failure depth of 1 m and a pore-water pressure of 0.60 kPa. FS values above 2.0 share the highest display color. BGSI ranges from 0 to 100. The markers identify assessment sites. They do not provide independent validation.

## Data availability

**The data used in this study are available from the corresponding author upon reasonable request, subject to institutional restrictions.** Please contact **I Nengah Sinarta** at [inengahsinarta@warmadewa.ac.id](mailto:inengahsinarta@warmadewa.ac.id) for the terrain, vegetation, laboratory and location files listed below.

This repository includes the notebook, the reported AHP weights and the archived map. The source rasters, laboratory records and coordinate files are distributed separately.

## View the saved output

Open [FS_and_AHP_Weighted_BGSI.ipynb](FS_and_AHP_Weighted_BGSI.ipynb) and scroll to the final cell. The notebook embeds the original PNG. Running all cells with `MODE = "reference"` displays the same image offline, without recalculating the maps.

## Recompute the maps

1. Download the repository and open a terminal in its root directory. Use a Python 3.12 environment and install the packages.

   ```bash
   python -m pip install -r requirements.txt
   python -m jupyter lab
   ```

2. Place the study files in `inputs/`. For a different location, edit `INPUT_DIR` in the first code cell or set the `BGSI_INPUT_DIR` environment variable.
3. Open the notebook and set `MODE = "compute"`. Restart the kernel and run all cells in order.
4. Inspect the final cell. The notebook displays the new map and saves a 300 dpi PNG at `outputs/FS_BGSI_Existing_Conditions.png`. The original image stays in `figures/`.

### Source files

| File in `inputs/` | Contents | How the notebook uses it |
| --- | --- | --- |
| `dtm.tif` | Digital terrain model, elevation in metres | Defines the footprint and supplies the slope angle on a 10 m grid in WGS 84 / UTM zone 50S (EPSG:32750). |
| `ndvi.tif` | Local normalized difference vegetation index (NDVI) | Supplies the primary vegetation cover estimate. Valid NDVI ranges from −1 to 1 after applying the band scale and offset. |
| `ndvi_s2.tif` | Supplemental Sentinel-2 NDVI composite | Used only where the local layer has gaps. The optional Earth Engine procedure below can generate it in memory. |
| `soil.csv` | Laboratory measurements at 1 m | Provides soil strength, wet unit weight and saturation inputs. The notebook selects rows at 1 m if the table includes other depths. |
| `boreholes.kml` | WGS 84 points with borehole names | Locates the soil observations. Names such as `B1` and `BH1` match the same borehole. |
| `sites.csv` | WGS 84 assessment locations | Places T04, V01, V02 and V03 on both panels. |

Use the first band of each georeferenced raster and preserve its NoData metadata. The notebook accepts the original terrain and vegetation filenames as well as `loc.kml`. Provide one file per input. Both FS and BGSI are calculated within the notebook.

### Laboratory and location fields

Use comma-separated UTF-8 files with a header row and decimal points.

| `soil.csv` field | Definition | Unit |
| --- | --- | --- |
| `borehole_id` | Identifier matching the KML placemark name | Text |
| `depth_m` | Sampling depth | m |
| `c_reported_kgf_cm2` | Reported cohesion | kgf/cm² |
| `phi_reported_deg` | Reported friction angle | degrees |
| `water_content_pct` | Gravimetric water content | % |
| `Gs` | Specific gravity of soil solids | Dimensionless |
| `rho_d_g_cm3` | Dry density | g/cm³ |
| `rho_bulk_g_cm3` | Bulk density | g/cm³ |

The columns in `sites.csv` are `site_id`, `longitude` and `latitude`. Coordinates are decimal degrees in WGS 84 (EPSG:4326).

### Filling gaps in local NDVI

For an offline calculation, provide the supplemental composite as `ndvi_s2.tif` if the local NDVI is incomplete. To generate the supplemental values remotely, install `earthengine-api`, authenticate Earth Engine and set `BGSI_EE_PROJECT` to an authorized project ID. This option sends the analysis extent and grid definition to Earth Engine. No laboratory or point files are uploaded.

The study used Sentinel-2 surface reflectance from 1 January through 10 August 2026. The notebook calculates NDVI from bands B8 and B4, retains scene classes 4, 5 and 6 with a Cloud Score+ `cs_cdf` of at least 0.60, and takes the median where at least two observations remain. Local NDVI takes precedence.

## Checking a recomputation

The archived run covered 33,214 grid cells. Its median FS was **1.3720** and its median AHP-weighted BGSI was **48.4993**. These values are reference checks for the original data. The notebook derives both maps from the supplied inputs.

The study uses inverse-distance weighting for soil variables with at least three valid observations. Estimates beyond the sampled area are extrapolations. The AHP calculation retains all 15 global weights. For criteria without a local measurement, the notebook applies the study assumption given in the AHP calculation cell. The physical model uses the corresponding 1 m medians for missing soil parameters and caps cohesion at its median.

## Keeping the study files private

Keep source files in `inputs/` and generated maps in `outputs/`. Both folders are excluded by `.gitignore`. Before sharing a notebook after a local calculation, switch back to `MODE = "reference"`, restart the kernel, run all cells and save.

