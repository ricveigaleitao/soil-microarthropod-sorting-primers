# Faster sorting, broader detection? Glycerol-assisted clean-up and COI primer choice for soil microarthropods

R code and data for two paired methodological comparisons of soil microarthropod assessment:

- **Sorting comparison:** glycerol-assisted post-extraction clean-up versus classic stereomicroscope sorting (45 paired samples).
- **Primer comparison:** BF3/BR2 versus III_B_F/Fol-degen-rev (Degen) COI primers for metabarcoding bulk microarthropods (nine paired samples).

The manuscript is currently under review in *Pedobiologia* (Short Communication). The archived version of this repository is available on Zenodo: https://doi.org/10.5281/zenodo.25244895.

## Contents

| File | Description |
|---|---|
| `mesofauna_final_script_v7.Rmd` | Complete analysis (R Markdown) |
| `mesofauna_final_script_v7.html` | Rendered report with code, output and figures |
| `microarthropods_sorting_methods.txt` | Sorting comparison: counts per group, sample and sorting method (45 samples) |
| `effort_quantification_data.xlsx` | Sorting comparison: processing-capacity estimates |
| `otutable_curated.tsv` | Primer comparison: curated OTU table (reads per OTU and sample) |
| `curated_OTUs_identification_result_MatchesOnly.xlsx` | Primer comparison: BOLD taxonomic assignments per OTU |
| `JBFL_Microarthropods_Sampling.txt` | Primer comparison: morphological counts from the Botanical Garden samples, used for the morphology-informed taxonomic filter |
| `Reproducibility information/sessionInfo.txt` | R version and package versions used |
| `CITATION.cff` | Citation information |
| `LICENSE.md` | MIT licence for the code |

Of the 54 soil samples collected for the Sorting comparison, nine were excluded because of technical problems during processing; the table contains the remaining 45.

Raw sequence reads from the Primer comparison are deposited in the NCBI Sequence Read Archive under BioProject PRJNA1583233.

## How to run

1. Open R in this folder (or open the folder as an RStudio project).
2. Install the required packages:

   ```r
   install.packages(c(
     "tidyverse", "vegan", "emmeans", "glmmTMB", "DHARMa", "performance",
     "lme4", "lmerTest", "iNEXT", "readxl", "knitr", "ggVennDiagram",
     "ComplexUpset", "scales", "patchwork", "rmarkdown"
   ))
   ```

3. Render the analysis:

   ```r
   rmarkdown::render("mesofauna_final_script_v7.Rmd")
   ```

Running the script creates two folders that are not included in this repository: `results/` (all figures, tables and model diagnostics) and `figures/` (figures generated while rendering the report). Random seeds are fixed, so the results are reproducible. The analysis was run in R 4.4.3, and newer R or package versions may give slightly different confidence intervals; see `Reproducibility information/sessionInfo.txt` for exact package versions.

## Supplementary material

Section 3 of the script assembles the supplementary items with their final numbers and saves them in:

- `results/supplementary figures/`: Figures S2–S9 (Figure S1, the glycerol protocol steps and photographs, was prepared outside R)
- `results/supplementary tables/`: Tables S1a–S8b (CSV)

Each folder includes a manifest listing the source of every file.

Code is released under the MIT licence (see LICENSE.md). Data files (.txt, .tsv, .xlsx) are released under CC BY 4.0.
