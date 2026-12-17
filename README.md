Post-glacial carbon stocks in two restricted Patagonian fjord basins (52°S)

R code for the sediment-thickness simulation, the carbon-stock integration and the sensitivity tests of

Ríos F, Baeza Urrea O, Mutschke E, Lamy F, Arz HW. Post-glacial carbon stocks in two restricted Patagonian fjord basins (52°S) using acoustic profiles and sediment cores. Geo-Marine Letters (in revision). [VERIFICAR: volume, pages and DOI after acceptance]

Archived version: https://doi.org/10.5281/zenodo.21207814 [VERIFICAR: DOI of the version that matches this release]

Contents
File	Content
CARBON_STOCKS.Rmd	Analysis notebook for one basin, selected with the YAML parameter basin ("BC" or "BT")
CARBON_STOCKS_BC.html, CARBON_STOCKS_BT.html	Rendered reports with code, tables and figures

The notebook simulates the basin floor and the basal acoustic horizon by sequential Gaussian simulation (1000 realisations), derives sediment thickness and volume, and integrates the depocentre carbon-density profiles over the simulated thickness under two scenarios for the fill below the core base (A, deepest measured density extended; B, no carbon below the core base). It also computes the lateral sensitivity coefficient k, the Late Glacial silt check, the upper-10-cm stocks, the analytical Monte Carlo test, and all figures and tables of Online Resource 1. A summary table at the end of each report lists the values cited in the manuscript.

Input data

The input files are not part of this repository. Place them in the working directory before knitting.

File	Columns	Source
{basin}_surface.csv	x, y, z (m): basin-floor picks, including shoreline points with z = 0	Corresponding author, on request
{basin}_bottom.csv	x, y, z (m): basal acoustic horizon picks, including shoreline points with z = 0	Corresponding author, on request
{basin}_area.shp (with sidecar files)	Basin outline	Corresponding author, on request
{basin}_core.csv	depth (cm), DBD (g cm⁻³), TC, TOC (wt%); optional OCTe, OCAq (wt%)	PANGAEA: BC https://doi.org/10.1594/PANGAEA.900786, BT https://doi.org/10.1594/PANGAEA.900787
Gravities_BC_BT.csv	cores, depth (cm), DBD (g cm⁻³), TC, TOC (wt%)	PANGAEA (as above)

{basin} is BC (Bahía Caribe) or BT (Bahía Trampa). BT_core.csv is also read in the BC run. Coordinates are WGS 84 / UTM zone 18S (EPSG:32718).

Requirements

R with the packages terra, sf, sp, gstat, ggplot2, scales, patchwork, svglite, knitr, rmarkdown and xfun. The package versions used are listed by sessionInfo() at the end of each report.

Running the analysis

Knit each basin in a new R session, BC first and BT second:

r
xfun::Rscript_call(rmarkdown::render, list("CARBON_STOCKS.Rmd",
  params = list(basin = "BC"), output_file = "CARBON_STOCKS_BC.html"))
xfun::Rscript_call(rmarkdown::render, list("CARBON_STOCKS.Rmd",
  params = list(basin = "BT"), output_file = "CARBON_STOCKS_BT.html"))

The random seeds are fixed (set.seed(123) for the simulation, set.seed(1) for the analytical Monte Carlo test), so repeated runs give the same results.

Outputs
Folder	Content
SI_figures_<basin>/	All report figures (PNG, 600 dpi, and SVG)
ESM_figures_<basin>/, ESM_tables_<basin>/	Online Resource 1 figures and tables for one basin
ESM_combined/	Final Online Resource 1 figures (Figs. S1–S4) and tables (Tables S1–S5) for both basins, written in the second run

## License
MIT License (see LICENSE file).
