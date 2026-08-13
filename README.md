# queimadasR: Wildfire Data Analysis with Applications in Environmental Health

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![R Version](https://img.shields.io/badge/R-%3E%3D4.0-blue.svg)](https://www.r-project.org/)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.18879882-blue.svg)](https://doi.org/10.5281/zenodo.18879882)
[![queimadasR](https://img.shields.io/badge/queimadasR-v0.2.0-brightgreen.svg)](https://github.com/wtassinari/queimadasR)

## 📖 Description

This repository contains the scripts and supporting data for the article **"queimadasR: package for downloading and analyzing wildfire data from the National Institute for Space Research (INPE) with applications in Environmental Health"**.

The project demonstrates how to integrate INPE wildfire hotspot data with DATASUS health data, analyzing the relationship between wildfires and hospital admissions for respiratory and circulatory causes in selected states of Brazil's Northern Region (2020–2025).

## 🎯 Objectives

The article and scripts presented here aim to:

- **Present the `queimadasR` package**: An R tool for the automated download of wildfire data from the National Institute for Space Research (INPE).
- **Integrate data from multiple sources**: Combine wildfire, health, and climate data for comprehensive analyses.
- **Demonstrate applications in Environmental Health**: Illustrate how wildfire data can be related to public health impacts.
- **Provide reproducible code**: Make documented, reusable scripts available to the scientific community.

## 📊 Main Figures

### Figure 1: Monthly Time Series (2020–2025)

Monthly time series of wildfire hotspots and hospital admissions for respiratory and circulatory causes in selected states of Brazil's Northern Region (2020–2025).

**Characteristics:**
- Red bars: Wildfire hotspots (left y-axis).
- Blue line: Respiratory hospitalizations (right y-axis).
- Green line: Circulatory hospitalizations (right y-axis).

### Figure 2: Monthly Distribution (2020–2025)

Monthly distribution of mean precipitation and mean FRP on the dates when wildfire hotspots occurred in selected states of Brazil's Northern Region, 2022–2024.

**Characteristics:**

- Green line: Mean precipitation (left y-axis).
- Red line: Mean FRP — Fire Radiative Power (right y-axis).

### Prerequisites

- **R** version 4.0 or later.
- **RStudio** (recommended but not required).
- Internet connection (for data download).

### Package Installation

Run the following command in R to install all required packages:

```r
# Install CRAN packages
install.packages(c(
  "dplyr", "tidyr", "lubridate", "stringr", "purrr",
  "ggplot2", "gridExtra", "scales", "tibble"
))

# Install GitHub packages
if (!require("remotes")) install.packages("remotes")
remotes::install_github("wtassinari/queimadasR", force = TRUE)
remotes::install_github("rfsaldanha/microdatasus")
```

### Running the Script

1. **Clone the repository:**
   ```bash
   git clone https://github.com/wtassinari/paper_queimadasR.git
   cd paper_queimadasR
   ```

2. **Open the script in RStudio:**
   ```r
   # In the R console
   source("script_figuras_queimadasR.R")
   ```

3. **Wait for completion:**
   - Data downloads may take 15–30 minutes.
   - Charts will be saved automatically as PNG files.
   - Processed data will be saved as CSV files.

## 💻 Complete Script

The script below reproduces the analyses and charts presented in the article. It is fully documented and commented to facilitate understanding and modification.

```r
## ============================================================
## SCRIPT: Reproducing Figures from the queimadasR Article
## ============================================================
##
## Title: queimadasR: package for downloading and analyzing
##        wildfire data from the National Institute for Space
##        Research (INPE) with applications in Environmental Health
##
## Description: Reproduces the figures in the article using data on
##              wildfire hotspots (INPE, via the queimadasR package)
##              and hospital admissions (DATASUS/SIH, via the
##              microdatasus package) for states in Brazil's
##              Northern Region, 2020–2025.
##
## Repository: https://github.com/wtassinari/paper_queimadasR
##
## NOTE: Adjust `siglas_norte` in Section 1 if you want to work
##       with a subset of states different from the one used here.
## ============================================================


## ============================================================
## 0. INITIAL SETUP
## ============================================================

rm(list = ls())

library(queimadasR)      # Download INPE wildfire data
library(microdatasus)    # Access DATASUS data
library(dplyr)           # Data manipulation
library(tidyr)           # Data transformation
library(lubridate)       # Date manipulation
library(stringr)         # String manipulation
library(purrr)           # Functional programming (map_df, map2_df)
library(ggplot2)         # Data visualization
library(scales)          # Scales for ggplot2
library(tibble)          # Tibbles for structured data


## ============================================================
## 1. STATES IN THE NORTHERN REGION
## ============================================================
## Abbreviation -> full-name dictionary, required because
## queimadasR uses full state names and microdatasus uses
## abbreviations.

uf_dict <- tribble(
  ~sigla, ~nome_completo,
  "AC",   "ACRE",
  "AP",   "AMAPÁ",
  "RO",   "RONDÔNIA"
)

siglas_norte <- uf_dict$sigla
nomes_norte  <- uf_dict$nome_completo


## ============================================================
## STEP 1 — Wildfire data acquisition (queimadasR)
## ============================================================

focos <- download_fire_spots(
  start_date_str     = "01/01/2020",
  end_date_str       = "31/12/2025",
  target_states      = nomes_norte,
  target_satellites  = c("AQUA_M-T"),   # INPE reference satellite
  timeout            = 1800,             # recommended >= 1200s
  deduplicate_final  = TRUE
)

## Create temporal aggregation variables
focos <- focos %>%
  mutate(
    ano    = format(as.Date(data_pas), "%Y"),
    mes    = format(as.Date(data_pas), "%m"),
    anomes = format(as.Date(data_pas), "%Y-%m"),
    estado = toupper(estado)   # ensure uppercase (already supplied this way, but for safety)
  )


## ============================================================
## STEP 2 — Monthly aggregation of environmental indicators
## ============================================================

indicadores_amb <- focos %>%
  group_by(estado, anomes, ano, mes) %>%
  summarise(
    n_focos            = n(),
    frp_medio          = mean(frp, na.rm = TRUE),
    frp_total          = sum(frp, na.rm = TRUE),
    precipitacao_media = mean(precipitacao, na.rm = TRUE),
    dias_sem_chuva_med = mean(numero_dias_sem_chuva, na.rm = TRUE),
    risco_fogo_medio   = mean(risco_fogo, na.rm = TRUE),
    .groups = "drop"
  )


## ============================================================
## 3. HOSPITAL ADMISSIONS DATA ACQUISITION (DATASUS/SIH)
## ============================================================
## ICD-10:
##   J00-J99 -> Diseases of the respiratory system
##   I00-I99 -> Diseases of the circulatory system
## Period: 2020–2025

sih_norte <- fetch_datasus(
  year_start         = 2020,
  month_start        = 1,
  year_end           = 2025,
  month_end          = 12,
  uf                 = siglas_norte,
  information_system = "SIH-RD"
)

## Pre-processing SIH variables
sih_norte <- process_sih(sih_norte)

## Ensure DT_INTER is character before conversion
## (process_sih may change the column type)
sih_norte <- sih_norte %>%
  mutate(DT_INTER = as.character(DT_INTER))

## Filtering by ICD-10 chapters
sih_resp <- sih_norte %>%
  filter(grepl("^J", DIAG_PRINC, ignore.case = FALSE))   # Respiratory (J00–J99)

sih_circ <- sih_norte %>%
  filter(grepl("^I", DIAG_PRINC, ignore.case = FALSE))   # Circulatory (I00–I99)

## Combine the two causes into a single data frame, marking the type,
## to maintain compatibility with Step 4 (monthly aggregation)
internacoes <- bind_rows(
  sih_resp %>% mutate(tipo = "Respiratory"),
  sih_circ %>% mutate(tipo = "Circulatory")
)

## ============================================================
## 4. DATA PROCESSING AND AGGREGATION
## ============================================================

# Hotspots aggregated by month (all states combined)
focos_mes <- focos %>%
  mutate(anomes = format(as.Date(data_pas), "%Y-%m")) %>%
  group_by(anomes) %>%
  summarise(n_focos = n(), .groups = "drop") %>%
  mutate(data = as.Date(paste0(anomes, "-01"))) %>%
  arrange(data)

# Hospital admissions aggregated by month and type of cause
internacoes_mes <- internacoes %>%
  # The DT_INTER column is already in "YYYY-MM-DD" format,
  # so use as.Date() directly or lubridate's ymd()
  mutate(data_internacao = as.Date(DT_INTER)) %>%
  # Remove records in which the date is NA to prevent errors in subsequent steps
  drop_na(data_internacao) %>%
  # Group by year, month, and type
  group_by(
    ano = year(data_internacao),
    mes = month(data_internacao),
    tipo
  ) %>%
  # Count the number of hospital admissions
  summarise(n_internacoes = n(), .groups = "drop") %>%
  
  # Recreate the date using the first day of the month
  mutate(
    # Using lubridate's make_date (safer and cleaner than paste0 + as.Date)
    data = make_date(year = ano, month = mes, day = 1)
  ) %>%
  arrange(data)

# Wide format: one column for each type of cause
internacoes_longo <- internacoes_mes %>%
  pivot_wider(
    names_from  = tipo,
    values_from = n_internacoes,
    values_fill = 0
  )

# Combine wildfire hotspots and hospital admissions into a single monthly data frame
dados_combinados <- focos_mes %>%
  left_join(internacoes_longo, by = "data") %>%
  replace_na(list(Respiratory = 0, Circulatory = 0)) %>%
  arrange(data)

## ============================================================
## FIGURE 1: Monthly time series — wildfire hotspots vs.
## hospital admissions due to respiratory and circulatory causes
## (Northern Region, 2020–2025)
## ============================================================
dados_figura1 <- dados_combinados %>%
  filter(data >= as.Date("2020-01-01"), data <= as.Date("2025-12-31"))

# Set the desired maximum for each axis
limite_focos       <- 50000
limite_internacoes <- 6000  # adjust according to the actual maximum number of hospital admissions

# Conversion factor between the two scales
fator <- limite_focos / limite_internacoes

fig1 <- ggplot(dados_figura1, aes(x = data)) +
  
  # Wildfire hotspot bars (primary scale, untransformed)
  geom_col(aes(y = n_focos), fill = "#E74C3C", alpha = 0.7, width = 20) +
  
  # Hospital admission lines — multiplied by the factor to scale up to the primary-axis scale
  geom_line(aes(y = Respiratory * fator, color = "Respiratory hospitalizations"),
            linewidth = 1, na.rm = TRUE) +
  geom_line(aes(y = Circulatory * fator, color = "Circulatory hospitalizations"),
            linewidth = 1, na.rm = TRUE) +
  
  scale_y_continuous(
    name = "Wildfire hotspots",
    limits = c(0, limite_focos),
    labels = label_comma(big.mark = ".", decimal.mark = ","),
    sec.axis = sec_axis(
      ~. / fator,
      name = "Hospital admissions due to respiratory and circulatory causes",
      labels = label_comma(big.mark = ".", decimal.mark = ",")
    )
  ) +
  
  scale_color_manual(
    name = "",
    values = c(
      "Respiratory hospitalizations" = "#3498DB",
      "Circulatory hospitalizations" = "#2ECC71"
    )
  ) +
  
  scale_x_date(date_breaks = "3 months", date_labels = "%b/%Y", expand = c(0, 0)) +
  
  labs(
    x = "Date",
    y = "Wildfire hotspots"
  ) +
  
  theme_minimal() +
  theme(
    axis.text.x         = element_text(angle = 45, hjust = 1, size = 9),
    axis.text.y          = element_text(size = 9),
    plot.title           = element_text(size = 11, face = "bold", hjust = 0),
    panel.grid.major.y   = element_line(color = "gray90"),
    panel.grid.minor     = element_blank(),
    panel.background     = element_rect(fill = "white", color = NA),
    plot.background       = element_rect(fill = "white", color = NA),
    legend.position       = "bottom",
    legend.title          = element_blank()
  )

print(fig1)

ggsave("figura1_serie_historica_mensal.png", fig1, width = 12, height = 7, dpi = 300, bg = "white")

## ============================================================
## FIGURE 2: Monthly distribution — mean precipitation, days without
## rain (mean), and mean FRP on the dates when hotspots occurred
## (Northern Region, 2020–2025)
## ============================================================
#

library(dplyr)
library(ggplot2)
library(scales)

# ------------------------------------------------------------
# 1. Cleanup: replace -999 with NA in numero_dias_sem_chuva
# ------------------------------------------------------------
focos <- focos %>%
  mutate(numero_dias_sem_chuva = na_if(numero_dias_sem_chuva, -999))

# ------------------------------------------------------------
# 2. Monthly aggregation
# ------------------------------------------------------------
meses_ordem <- c("Jan", "Feb", "Mar", "Apr", "May", "Jun",
                 "Jul", "Aug", "Sep", "Oct", "Nov", "Dec")

dados_figura2 <- focos %>%
  filter(ano %in% c("2020", "2021", "2022", "2023", "2024", "2025")) %>%
  mutate(mes_num = as.numeric(mes)) %>%   # ensure 'mes' is already 1–12
  group_by(mes_num) %>%
  summarise(
    precipitacao_media   = mean(precipitacao, na.rm = TRUE),
    frp_media            = mean(frp, na.rm = TRUE),
    dias_sem_chuva_media = mean(numero_dias_sem_chuva, na.rm = TRUE),
    .groups = "drop"
  ) %>%
  arrange(mes_num) %>%
  mutate(mes_nome = factor(meses_ordem[mes_num], levels = meses_ordem))

# ------------------------------------------------------------
# 3. Scale factors — now everything is based on FRP (base = bar)
# ------------------------------------------------------------
fator_precip <- max(dados_figura2$frp_media, na.rm = TRUE) /
  max(dados_figura2$precipitacao_media, na.rm = TRUE)

fator_dias <- max(dados_figura2$frp_media, na.rm = TRUE) /
  max(dados_figura2$dias_sem_chuva_media, na.rm = TRUE)

# ------------------------------------------------------------
# 4. Plot
# ------------------------------------------------------------
fig2 <- ggplot(dados_figura2, aes(x = mes_nome)) +
  
  # Mean FRP bar (red)
  geom_col(aes(y = frp_media),
           fill = "#E74C3C", alpha = 0.7, width = 0.6) +
  
  # Mean precipitation line
  geom_line(aes(y = precipitacao_media * fator_precip, color = "Mean precipitation"),
            linewidth = 1.2, group = 1) +
  geom_point(aes(y = precipitacao_media * fator_precip, color = "Mean precipitation"), size = 3) +
  
  # Days without rain line (mean)
  geom_line(aes(y = dias_sem_chuva_media * fator_dias, color = "Days without rain (mean)"),
            linewidth = 1.2, group = 1) +
  geom_point(aes(y = dias_sem_chuva_media * fator_dias, color = "Days without rain (mean)"), size = 3) +
  
  # Y scale with secondary axis (reference: precipitation, on the right)
  scale_y_continuous(
    name = "Mean FRP (W/m²)",
    labels = label_comma(big.mark = ".", decimal.mark = ","),
    sec.axis = sec_axis(~. / fator_precip,
                        name = "Mean precipitation (mm)",
                        labels = label_comma(big.mark = ".", decimal.mark = ","))
  ) +
  
  # Line colors
  scale_color_manual(
    name = "",
    values = c(
      "Mean precipitation"     = "#5DADE2",
      "Days without rain (mean)" = "#23c423"
    )
  ) +
  
  # Labels
  labs(
    x = "Month",
    y = NULL
  ) +
  
  # Theme
  theme_minimal() +
  theme(
    axis.text.x        = element_text(size = 10),
    axis.text.y        = element_text(size = 9),
    plot.title          = element_text(size = 11, face = "bold", hjust = 0),
    panel.grid.major.y  = element_line(color = "gray90"),
    panel.grid.minor    = element_blank(),
    legend.position     = "bottom",
    legend.title        = element_blank()
  )

print(fig2)

ggsave("figura2_distribuicao_mensal.png", fig2, width = 12, height = 7, dpi = 300, bg = "white")
```

## ⚠️ Important Notes

### Execution Time
- Downloading INPE data may take **15–30 minutes**.
- Downloading DATASUS data may take **10–20 minutes**.
- Estimated total time: **30–50 minutes**.

### Data Limitations
- INPE may delay the availability of recent data.
- DATASUS data are subject to periodic updates.
- Some periods may have incomplete or unavailable data.

### Connection Requirements
- A stable internet connection is essential.
- The `timeout = 1800` parameter (30 minutes) may need to be increased on slow connections.

## 📚 References

### queimadasR Package

The `queimadasR` package provides direct access to data from the BDQueimadas system, including:

- 🔥 Fire hotspots.
- 🌡️ Fire risk index.
- 🌧️ Associated meteorological variables.
- 🌎 Spatial information (state, municipality, biome).
- ⚡ FRP (Fire Radiative Power).

The data are official and public, provided by the National Institute for Space Research through the Wildfires Program.

**Citation for the `queimadasR` package:**

**ABNT format:**
TASSINARI, Wagner S.; PACIFICO, Roni dos Santos Jorge; FERREIRA, Manuela dos Santos; OLIVEIRA, Liliane de Fátima Antônio; HOKERBERG, Yara Hahr Marques; SANTOS, Heloísa Ferreira Pinto; SAUCHA, Camylla Veloso Valença; OLIVEIRA, Raquel de Vasconcellos Carvalhaes. **queimadasR**: Pacote para download e análise de dados de queimadas do INPE. Version 0.2.0. 2026. Available at: https://github.com/wtassinari/queimadasR

**BibTeX format:**
```bibtex
@software{queimadasR2026,
  title = {queimadasR: Pacote para download e análise de dados de queimadas do INPE},
  author = {Tassinari, Wagner S. and Pacifico, Roni dos Santos Jorge and 
            Ferreira, Manuela dos Santos and Oliveira, Liliane de Fátima Antônio and 
            Hokerberg, Yara Hahr Marques and Santos, Heloísa Ferreira Pinto and 
            Saucha, Camylla Veloso Valença and Oliveira, Raquel de Vasconcellos Carvalhaes},
  organization = {Universidade Federal Rural do Rio de Janeiro e Instituto Nacional de Infectologia/FIOCRUZ},
  year = {2026},
  version = {0.2.0},
  doi = {10.5281/zenodo.18879882},
  url = {https://doi.org/10.5281/zenodo.18879882}
}
```

**More information:** [INPE BDQueimadas Portal](https://terrabrasilis.dpi.inpe.br/queimadas/bdqueimadas/)


