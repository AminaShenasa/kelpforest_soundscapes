# Beyond the Visual: Detecting Ecosystem Transitions through Soundscapes
Shenasa AS (In Prep) Beyond the Visual: Detecting Ecosystem Transitions through Soundscapes

Dryad: https://doi.org/10.5061/dryad.6hdr7srgh

In this study, I tested whether soundscapes can serve as reliable indicators of kelp forest condition in Sitka Sound, Alaska, by conducting paired acoustic and ecological surveys at giant kelp (Macrocystis pyrifera) forests and urchin barren habitats. This study focuses on (1) whether acoustics can enable such binary prediction, and (2) also track the continuum of ecological states along a habitat gradient. To gain mechanistic understanding of site-specific soundscape differences, I screened the soundscapes using experimentally derived acoustic signatures of sea urchin activity to: (3) determine if differences in habitat soundscapes (indicators of habitat state) were at least partially driven by sea urchin activity, and (4) assess whether acoustics could predict sea urchin abundance and activity, which could provide an “early warning” signal of transition between ecological states.

---

All data analyses are conducted in the qmd **all-data-modeling.qmd**

---


This dataset consists of 48 files corresponding to different components of this study: acoustic data, ecological data, and environmental data collected in Sitka Sound, Alaska. 

**Acoustic data** are present as wav files (raw acoustics) and as csv files (processed acoustic indices/sound pressure levels). Data were captured with HydroMoth 1.0.1, full-spectrum acoustic recorders and consist of 2 experiments: (1) soundscapes of Macrocystis forest and urchin barren habitats, and (2) acoustics of red sea urchins grazing on 3 substrate types (crustose coralline algae, kelp, and bare rock). Data from (1) includes  acoustic indices and sound pressure levels (SPLs) from 3 Macrocystis forests and 3 urchin barrens over a synced 5 day survey period. Data from (2) includes acoustic indices and raw acoustic data from isolated red sea urchins grazing on three different substrate types from an array of HydroMoths (0-15 meters away from the caged urchins. 

**Ecological data** are present as csv files. Data were captured at each Macrocystis forest and urchin barren site using subtidal surveys (algae and invertebrate swaths). At each site, two 30-meter transects were deployed within the patch, aimed to be representative of site-level variability, with the HydroMoth in between the two transects. Algae surveys sampled for Macrocystis stipes and density, and understory algae density and cover, including brown algae, red algae, and other algal types. Invertebrate swath surveys included counts and diameters of Mesocentrotus franciscanus, Strongylocentrotus droebachiensis (diameters were only noted in urchin barren sites), and the pinto abalone, Haliotis kamtschatkana, as well as counts of various sea stars, anemones, sea cucumbers, crustaceans, molluscs, and tunicates.  Each survey sampled a swath extending 1m on either side of the 30-m transect line, capturing data over 60 m2 per transect, and 120 m2 per site. Each transect was split into 10-m segments. Additionally, data to compute a red sea urchin biomass equation were collected using 100 red sea urchins. Measurements of volume (ml), total body weight (g), test width (mm), and gonad weight (g), were taken from each urchin. To determine biomass, test width and total body weight were fit with an exponential 3P regression model. 

**Environmental data** are present as txt files. Tidal (MLLW, ft.) and sea temperature (2.2 m below MLLW, °F) data were obtained from the National Oceanic and Atmospheric Administration (NOAA, 2026). Tidal measurements were collected on the one minute interval, sea temperature measurements were collected on a 6 minute interval.
