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
## ============================================================
## FIGURE 3: Point pattern of wildfire foci — Acre, Amapá and
## Rondônia (2020–2025)
## ============================================================
##
## One panel per state and per year. Each dot is one fire hotspot
## detected by the AQUA_M-T sensor; thin grey lines are municipal
## boundaries (IBGE, 2020); the thick dark line is the state border.
##
## This script is written to be read from top to bottom. There are
## no loops and no user-defined functions: the three states are
## built one at a time (Acre, then Amapá, then Rondônia) and are
## only stacked at the very end. If you need to change a single
## state, you change a single block.
##
## ------------------------------------------------------------
## WHAT THIS SCRIPT NEEDS (built by the previous blocks)
## ------------------------------------------------------------
##   hotspots      data frame of hotspots, one row per detection,
##                 with columns: latitude, longitude, ano, rotulo
##                 (from queimadasR::download_fire_spots())
##   states        sf object, state polygons, with column rotulo
##                 (from geobr::read_state())
##   municipalities sf object, municipality polygons, with column
##                 rotulo (from geobr::read_municipality())
##   yearly_table  data frame with columns: rotulo, ano, n_focos
##                 (one row per state-year, used for panel labels)
##
##   Packages: sf, dplyr, ggplot2, patchwork
## ------------------------------------------------------------
## WHAT THIS SCRIPT PRODUCES
## ------------------------------------------------------------
##   figuras/figura2_mapas_focos_AC_AP_RO.png   (300 dpi, for review)
##   figuras/figura2_mapas_focos_AC_AP_RO.pdf   (vector, for submission)
## ============================================================

library(sf)        # spatial objects (st_as_sf, st_bbox)
library(dplyr)     # data manipulation (filter, mutate)
library(ggplot2)   # the plots
library(patchwork) # stacking the three panels

dir.create("figuras", showWarnings = FALSE)


## ============================================================
## PART 1 — Turn the hotspots into a spatial object
## ============================================================
## The hotspot table has longitude and latitude as two ordinary
## columns. st_as_sf() converts them into a single geometry column,
## so that the points can be drawn with geom_sf() and clipped like
## any other sf object. The CRS is 4326 (WGS 84, decimal degrees),
## the same system used by the geobr meshes, so no reprojection is
## needed anywhere in this script.

hotspots_sf <- hotspots %>%
  filter(!is.na(latitude), !is.na(longitude)) %>%
  st_as_sf(coords = c("longitude", "latitude"), crs = 4326, remove = FALSE)

## Panel labels: year plus the number of foci in that year.
## The asterisk marks 2025, whose BDQueimadas files are still under
## partial consolidation (about one third of the usual volume) and
## therefore are not comparable with the previous years.
##
## Note on number formatting: big.mark = "." and decimal.mark = ","
## follow the Brazilian convention (9.193). For an English-only
## version, swap them: big.mark = "," and decimal.mark = ".".

year_labels <- yearly_table %>%
  mutate(
    ano = as.integer(ano),
    year_lab = paste0(
      ano, ifelse(ano == 2025, "*", ""),
      "\n(n = ", format(n_focos, big.mark = ".", decimal.mark = ",",
                        trim = TRUE), ")"
    )
  )

## The panels are drawn in the order of the factor levels, so the
## levels must be set explicitly. Otherwise ggplot2 would sort the
## labels alphabetically ("2020 (n = 9.193)", "2021 (n = 8.828)"...)
## and the years would come out in the wrong order.

year_labels <- year_labels[order(year_labels$rotulo, year_labels$ano), ]
year_labels$year_lab <- factor(year_labels$year_lab,
                               levels = unique(year_labels$year_lab))

## Attach the label to each hotspot, by state and year. From here on,
## every point already knows which panel it belongs to, and
## facet_wrap() can do the splitting on its own.

hotspots_sf <- merge(hotspots_sf, year_labels[, c("rotulo", "ano", "year_lab")],
                     by = c("rotulo", "ano"), all.x = TRUE)

## Three slices of hotspots — one per state. This is the step that
## replaces the loop: instead of iterating over a list of states,
## each state gets its own named object.

hotspots_ac <- hotspots_sf[hotspots_sf$rotulo == "Acre (AC)", ]
hotspots_ap <- hotspots_sf[hotspots_sf$rotulo == "Amapá (AP)", ]
hotspots_ro <- hotspots_sf[hotspots_sf$rotulo == "Rondônia (RO)", ]

## Three slices of state polygons, and three of municipalities.
## Same pattern: one object per state, written out.

state_ac <- states[states$rotulo == "Acre (AC)", ]
state_ap <- states[states$rotulo == "Amapá (AP)", ]
state_ro <- states[states$rotulo == "Rondônia (RO)", ]

muni_ac <- municipalities[municipalities$rotulo == "Acre (AC)", ]
muni_ap <- municipalities[municipalities$rotulo == "Amapá (AP)", ]
muni_ro <- municipalities[municipalities$rotulo == "Rondônia (RO)", ]

## Two objects reused by the three panels: the theme and the colour
## scale. They are ggplot2 objects, not functions — they exist only
## so that the three panels look identical without repeating the
## same twenty lines three times.

map_theme <- theme_minimal(base_size = 9) +
  theme(
    panel.background  = element_rect(fill = "white", color = NA),
    plot.background   = element_rect(fill = "white", color = NA),
    panel.border      = element_rect(fill = NA, color = "grey85", linewidth = 0.3),
    panel.grid        = element_blank(),
    axis.text         = element_blank(),   # maps do not need axes
    axis.ticks        = element_blank(),
    axis.title.y      = element_text(angle = 90, face = "bold", size = 9.5,
                                     margin = margin(r = 8)),
    strip.text        = element_text(size = 7.8, lineheight = 0.95,
                                     margin = margin(b = 3)),
    strip.background  = element_blank(),
    panel.spacing     = unit(3, "pt"),
    plot.margin       = margin(5, 3, 2, 2),
    legend.position   = "bottom",
    legend.text       = element_text(size = 9),
    legend.key        = element_blank(),
    legend.margin     = margin(t = 2, b = 2),
    legend.spacing.x  = unit(4, "pt")
  )

## The colour scale is defined once, by name ("Fire foci",
## "Municipal boundary"). Each layer then declares its own name
## inside aes(color = ...), and ggplot2 builds a single legend from
## the two. override.aes() fixes how each key looks: a dot for the
## foci, a line for the boundaries — otherwise both would appear as
## points in the legend.

color_scale <- scale_color_manual(
  name = NULL,
  values = c("Fire foci" = "#C0392B", "Municipal boundary" = "grey70"),
  guide = guide_legend(override.aes = list(
    size = c(2.4, NA), linetype = c(0, 1), linewidth = c(NA, 0.4),
    alpha = c(1, 1)
  ))
)

## Margin, in degrees, added around each state. Defined once here
## and reused by the three states, so that all panels have the same
## amount of breathing space.

margin_deg <- 0.10


## ============================================================
## PART 2 — Acre
## ============================================================
## Four steps, all explicit.

## (a) Panel limits. The bounding box of the state, expanded by the
##     margin. The same box is used for the six years of this row:
##     that is what keeps the scale identical from panel to panel.
##     Without it, ggplot2 would fit each year separately and a
##     sparse year would be drawn at a larger scale than a dense one.

bbox_ac <- st_bbox(state_ac)
xlim_ac <- c(bbox_ac["xmin"] - margin_deg, bbox_ac["xmax"] + margin_deg)
ylim_ac <- c(bbox_ac["ymin"] - margin_deg, bbox_ac["ymax"] + margin_deg)

## (b) Scale bar of 100 km. One degree of longitude is worth
##     111.32 km at the equator and less as you move away from it,
##     so the bar length has to be computed for the mean latitude of
##     the state — it cannot be a fixed number of degrees.
##     The bar starts a little inside the lower-left corner.

lat_ac      <- mean(ylim_ac)
dlon_ac     <- 100 / (111.32 * cos(lat_ac * pi / 180))
scale_bar_ac <- data.frame(
  x = xlim_ac[1] + 0.04 * diff(xlim_ac),
  y = ylim_ac[1] + 0.05 * diff(ylim_ac)
)
scale_bar_ac$xend <- scale_bar_ac$x + dlon_ac

## (c) Row height. The ratio between height and width of the box
##     tells how tall this row must be so that the state is not
##     distorted. Used later in plot_layout(heights = ...).

height_ac <- diff(ylim_ac) / diff(xlim_ac)

## (d) The panel. The order of the layers is the drawing order:
##     state fill, then municipal boundaries, then the foci, then
##     the state outline (on top of the points, so the border stays
##     sharp), and finally the scale bar.
##     facet_wrap(~ year_lab, nrow = 1) puts the six years side by
##     side; coord_sf() fixes the box and keeps the 1:1 aspect.

panel_ac <- ggplot() +
  geom_sf(data = state_ac, fill = "grey97", color = NA) +
  geom_sf(data = muni_ac, aes(color = "Municipal boundary"),
          fill = NA, linewidth = 0.18, key_glyph = draw_key_path) +
  geom_sf(data = hotspots_ac, aes(color = "Fire foci"),
          size = 0.30, alpha = 0.40, stroke = 0) +
  geom_sf(data = state_ac, fill = NA, color = "grey20", linewidth = 0.45) +
  geom_segment(data = scale_bar_ac, aes(x = x, xend = xend, y = y, yend = y),
               linewidth = 0.5, color = "grey15") +
  geom_text(data = scale_bar_ac, aes(x = (x + xend) / 2, y = y, label = "100 km"),
            vjust = -0.7, size = 2.2, color = "grey15") +
  color_scale +
  facet_wrap(~ year_lab, nrow = 1) +
  coord_sf(xlim = xlim_ac, ylim = ylim_ac, expand = FALSE, clip = "off") +
  labs(x = NULL, y = "Acre (AC)") +
  map_theme


## ============================================================
## PART 3 — Amapá
## ============================================================
## Exactly the same four steps, now with the Amapá objects. Nothing
## is shared with the Acre block except the theme, the colour scale
## and the margin — which is the point: you can run only this block,
## change it, and the other two states stay untouched.

bbox_ap <- st_bbox(state_ap)
xlim_ap <- c(bbox_ap["xmin"] - margin_deg, bbox_ap["xmax"] + margin_deg)
ylim_ap <- c(bbox_ap["ymin"] - margin_deg, bbox_ap["ymax"] + margin_deg)

lat_ap       <- mean(ylim_ap)
dlon_ap      <- 100 / (111.32 * cos(lat_ap * pi / 180))
scale_bar_ap <- data.frame(
  x = xlim_ap[1] + 0.04 * diff(xlim_ap),
  y = ylim_ap[1] + 0.05 * diff(ylim_ap)
)
scale_bar_ap$xend <- scale_bar_ap$x + dlon_ap

height_ap <- diff(ylim_ap) / diff(xlim_ap)

panel_ap <- ggplot() +
  geom_sf(data = state_ap, fill = "grey97", color = NA) +
  geom_sf(data = muni_ap, aes(color = "Municipal boundary"),
          fill = NA, linewidth = 0.18, key_glyph = draw_key_path) +
  geom_sf(data = hotspots_ap, aes(color = "Fire foci"),
          size = 0.30, alpha = 0.40, stroke = 0) +
  geom_sf(data = state_ap, fill = NA, color = "grey20", linewidth = 0.45) +
  geom_segment(data = scale_bar_ap, aes(x = x, xend = xend, y = y, yend = y),
               linewidth = 0.5, color = "grey15") +
  geom_text(data = scale_bar_ap, aes(x = (x + xend) / 2, y = y, label = "100 km"),
            vjust = -0.7, size = 2.2, color = "grey15") +
  color_scale +
  facet_wrap(~ year_lab, nrow = 1) +
  coord_sf(xlim = xlim_ap, ylim = ylim_ap, expand = FALSE, clip = "off") +
  labs(x = NULL, y = "Amapá (AP)") +
  map_theme


## ============================================================
## PART 4 — Rondônia
## ============================================================
## Same four steps again, now with the Rondônia objects.

bbox_ro <- st_bbox(state_ro)
xlim_ro <- c(bbox_ro["xmin"] - margin_deg, bbox_ro["xmax"] + margin_deg)
ylim_ro <- c(bbox_ro["ymin"] - margin_deg, bbox_ro["ymax"] + margin_deg)

lat_ro       <- mean(ylim_ro)
dlon_ro      <- 100 / (111.32 * cos(lat_ro * pi / 180))
scale_bar_ro <- data.frame(
  x = xlim_ro[1] + 0.04 * diff(xlim_ro),
  y = ylim_ro[1] + 0.05 * diff(ylim_ro)
)
scale_bar_ro$xend <- scale_bar_ro$x + dlon_ro

height_ro <- diff(ylim_ro) / diff(xlim_ro)

panel_ro <- ggplot() +
  geom_sf(data = state_ro, fill = "grey97", color = NA) +
  geom_sf(data = muni_ro, aes(color = "Municipal boundary"),
          fill = NA, linewidth = 0.18, key_glyph = draw_key_path) +
  geom_sf(data = hotspots_ro, aes(color = "Fire foci"),
          size = 0.30, alpha = 0.40, stroke = 0) +
  geom_sf(data = state_ro, fill = NA, color = "grey20", linewidth = 0.45) +
  geom_segment(data = scale_bar_ro, aes(x = x, xend = xend, y = y, yend = y),
               linewidth = 0.5, color = "grey15") +
  geom_text(data = scale_bar_ro, aes(x = (x + xend) / 2, y = y, label = "100 km"),
            vjust = -0.7, size = 2.2, color = "grey15") +
  color_scale +
  facet_wrap(~ year_lab, nrow = 1) +
  coord_sf(xlim = xlim_ro, ylim = ylim_ro, expand = FALSE, clip = "off") +
  labs(x = NULL, y = "Rondônia (RO)") +
  map_theme


## ============================================================
## PART 5 — Stack the three panels
## ============================================================
## The slash operator comes from patchwork: (A / B / C) stacks the
## three plots vertically. Two settings matter here:
##
##   guides = "collect"   the legend is collected once, at the
##                        bottom of the whole figure, instead of
##                        being repeated under each state
##   heights = c(...)     each row gets a height proportional to the
##                        shape of its state, so that the three maps
##                        keep the same scale and no white space is
##                        left over
##
## plot_annotation() adds the note about 2025, so the caveat travels
## with the image in any reproduction.

map_figure <- (panel_ac / panel_ap / panel_ro) +
  plot_layout(
    guides  = "collect",
    heights = c(height_ac, height_ap, height_ro)
  ) +
  plot_annotation(
    caption = paste0("* 2025: preliminary data - partial consolidation in ",
                     "BDQueimadas (INPE); not directly comparable with ",
                     "previous years."),
    theme = theme(
      plot.caption    = element_text(size = 7.5, color = "grey30", hjust = 0),
      legend.position = "bottom"
    )
  )


## ============================================================
## PART 6 — Save
## ============================================================
## The width is fixed (six panels per row). The height is derived
## from it: the usable width is divided by six to get the width of
## one panel, multiplied by the sum of the row proportions, plus a
## fixed allowance for the labels above and the legend below.
## Change the width and the height follows — no trial and error.

map_width <- 12.5
map_height <- (map_width - 0.55) / 6 *
  (height_ac + height_ap + height_ro) + 1.15

map_file <- file.path("figuras", "figura2_mapas_focos_AC_AP_RO.png")

ggsave(map_file, map_figure,
       width = map_width, height = map_height, dpi = 300, bg = "white")
message("Figure saved: ", map_file)

## The same figure again, now as vector PDF, which is what journals
## usually ask for. Only the extension changes.

ggsave(sub("\\.png$", ".pdf", map_file), map_figure,
       width = map_width, height = map_height, bg = "white")
message("Figure saved: ", sub("\\.png$", ".pdf", map_file))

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


