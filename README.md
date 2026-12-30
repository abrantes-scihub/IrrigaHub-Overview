![IrrigaHub — Irrigation decisions for small farms. Satellite observations, water balance and AI forecasts.](visuals/irrigahub.png)

# IrrigaHub

**Would you start the pump today if your rain gauge showed 8 mm?** In the [Campinas simulation](#whatsapp-simulation), that one reading moves the first irrigation to tomorrow.

IrrigaHub is a research prototype for small-scale irrigation. A grower can map a field, compare seven days with and without irrigation, and ask Lia-Agro how a field observation changes the plan. The browser interface and assistant support English and Brazilian Portuguese.

For a grower with a rain gauge and a phone, a forecast in millimeters still leaves two practical questions. **How long should the pump run? Where should I check the crop first?** IrrigaHub connects those questions to satellite observations, a soil water balance and AI forecasts.

[Field walkthrough](#field-walkthrough) · [WhatsApp simulation](#whatsapp-simulation) · [System design](#system-design) · [AI benchmarks](#ai-benchmarks) · [Irrigation strategies](#irrigation-strategies) · [Research roadmap](#research-roadmap)

> **Prototype v1.4.2** · The demonstrations use archived weather and satellite observations with illustrative field boundaries, crop settings and equipment. The application can retrieve current forecasts for selected locations. The amounts shown here are simulations and require field validation before operational use.

## Field walkthrough

Follow a **2.93-hectare plot in Petrolina, Pernambuco, Brazil**, from a satellite image to a field visit. The example uses lettuce on loam and a sprinkler system applying 8 mm per hour.

### 1. Decide where to look

Find a location by name, coordinates or a device location shared with permission. Draw a boundary or import one. IrrigaHub uses it to calculate the area and select satellite observations inside the plot.

![The divider moves across the Petrolina plot, comparing CBERS-4A imagery with Sentinel-2 crop greenness.](visuals/field-swipe.gif)

[Open the full Field Map screenshot](screenshots/field-map.png) · The left layer shows 2 m CBERS-4A imagery from November 29, 2026. The right layer shows a 10 m Sentinel-2 vegetation index (NDVI) from December 28.

**Where would you look first?** The red patches along the eastern edge have lower greenness values. Harvest, shade and water stress could all contribute. The map narrows the area to inspect before anyone changes the irrigation schedule.

### 2. Check whether the pump can keep up

Select **Use field**, then enter the crop, soil and equipment settings. IrrigaHub uses recent weather and the forecast to estimate how much water will remain available to the crop.

![Irrigation dashboard showing a proposed first application of 18 mm and seven-day projections with and without irrigation.](screenshots/dashboard.png)

**Read the purple line against the dashed threshold.** The proposed schedule takes several days to reach it. Without irrigation, the green line stays below it all week. For this field the first simulated application translates into quantities a grower can check against available water and pump time.

| First application | Water volume | Pump time |
| --- | --- | --- |
| 18 mm gross depth | **527.14 m³** over the mapped area | 18 mm ÷ 8 mm/h = **2 h 15 min** |

### 3. Compare the model with the crop

The left panel estimates available water in the root zone. The right panel shows a satellite index sensitive to moisture in the crop canopy (NDMI). The two panels describe different parts of the soil–plant system.

![Field analysis showing an ensemble estimate of root-zone water and a Sentinel-2 canopy moisture map with a recurring low-value zone.](screenshots/field-analysis.png)

**What could a field-wide summary miss?** The median change in NDMI was positive across 77 matched cells. Yet all 17 low-value cells had also been flagged on the previous date. A grower could compare a soil reading at the eastern edge with one in the interior to investigate the difference.

<details>
<summary><strong>Explore the digital twin, its uncertainty and the limits of satellite resolution</strong></summary>

The digital twin runs 128 versions of a daily water balance. The simulations vary initial storage, rainfall and crop demand. The shaded band spans the 10th to 90th percentiles. It describes how much the simulations differ under these assumptions.

![The no-irrigation scenario starts near 1.6% available water on December 29 and projects a mean near 18% on January 6.](visuals/root-zone.png)

The plot above starts from the December 29 estimate and assumes no irrigation from December 30. It includes January 6, one day beyond the dashboard plan. A grower can enter a root-zone reading and its uncertainty to update the estimate using an ensemble square-root filter.

**Scale matters.** A separate check of the [FAO WaPOR actual evapotranspiration product](https://developers.google.com/earth-engine/datasets/catalog/FAO_WAPOR_3_L1_AETI_D) found that this plot crossed four grid cells of roughly 10.47 ha each. At most 9.75% of any one cell fell inside the boundary. WaPOR therefore provides regional context here. The prototype also checks Sentinel-1 radar coverage and displays valid backscatter observations where available. Radar intensity alone cannot determine root-zone moisture.

</details>

### 4. Ask Lia-Agro what changed

Choose **Satellite changes** to bring crop greenness and the seven-day water outlook into one conversation.

![Lia-Agro compares two satellite dates, reports recurring low-greenness cells and explains what to verify in the field.](screenshots/lia-agro.png)

Lia-Agro reports that **22 of 24 low-greenness cells** had also been flagged previously. These are 10 m NDVI cells. The moisture comparison above uses 20 m NDMI cells, which explains the different counts. Lia-Agro suggests what to inspect and when to check the soil. The water balance and scheduling algorithm determine the irrigation amount.

## WhatsApp simulation

**Can a single observation change the decision?** Switch to a separate historical experiment in Campinas, São Paulo. On September 6, 2025, the model starts with a half-hectare lettuce plot and a prior rain reading of zero. The grower reports 8 mm and confirms the correction.

![A simulated mobile conversation with Lia-Agro. After the grower confirms 8 mm of rainfall, the updated chart shifts irrigation away from the first day and reduces the seven-day total.](visuals/rainfall-replay.gif)

| Campinas replay | Before confirmation | After confirmation |
| --- | ---: | ---: |
| Prior rain reading | 0 mm | 8 mm |
| First day's application | 14 mm | 0 mm |
| First day's pump time | 1 h 45 min | 0 min |
| Seven-day irrigation depth | 46 mm | 36 mm |

**The first application moves to the following day.** The weekly plan changes by 10 mm, equivalent to 50 m³ on this plot. That difference is between two simulated schedules. Actual water savings would require checking metered use and crop outcomes.

<details>
<summary><strong>Read the exchange and see how the assistant handles a correction</strong></summary>

> **Grower** — Should I run the sprinklers?
>
> **Lia-Agro** — Apply 14 mm (70 m³) over 1 h 45 min.
>
> **Grower** — It rained 8 mm
>
> **Lia-Agro** — Replace the prior reading with 8 mm? Reply YES or NO.
>
> **Grower** — YES
>
> **Lia-Agro** — I replaced the previous rainfall reading with 8 mm and recalculated the plan. Skip irrigation today. Check again tomorrow.

The animation pairs messages from the local simulator with the planner's calculated schedules. The phone layout is an illustration. The prototype includes a WhatsApp webhook adapter. This demonstration sent no messages through Meta. The standalone replay accepts a confirmed rainfall correction, while queries about linked monitored fields are read-only.

</details>

## System design

![Three paths connect weather and field settings to irrigation planning, satellite imagery to scouting, and climate archives to research benchmarks. Lia-Agro explains the selected context.](visuals/system.png)

The field dashboard uses weather for the selected location. The Research Lab replays historical dates so researchers can compare forecasting models and irrigation rules under the same assumptions.

- **Soil and crop.** A daily water balance inspired by [FAO-56](https://www.fao.org/4/X0490E/x0490e0e.htm) uses field capacity, wilting point and rooting depth to estimate storage. Rain and effective irrigation replenish it. Crop water use and drainage reduce it.
- **Monitoring.** While the local server runs, it can check weather hourly and look for new Sentinel-2 observations every 12 hours. Cloud cover and acquisition dates limit what a refresh can reveal.
- **Conversation.** Lia-Agro retrieves irrigation references, explains calculations and asks for confirmation before the replay changes a rain reading. The operator hosts optional AI models. Growers can use a browser without installing a model.

## AI benchmarks

### Which model best predicts atmospheric water demand?

The Campinas experiment compares four approaches to forecasting reference evapotranspiration (ET₀), a measure of how strongly the weather drives water loss from a reference surface. Each model predicts one to seven days ahead. Lower mean absolute error (MAE) means the predictions were closer to the historical reference.

![Forecast errors by lead time. Chronos-2 has the lowest mean absolute error at all seven leads, with the largest separation from persistence at day seven.](visuals/forecast-error.png)

| Forecaster | Day 1 MAE | Day 7 MAE |
| --- | ---: | ---: |
| Persistence, repeating the latest value | 0.772 | 1.183 |
| Ridge regression | 0.786 | 0.886 |
| Boosted trees correcting persistence | 0.720 | 0.889 |
| [Chronos-2](https://huggingface.co/amazon/chronos-2), a pretrained time-series model | **0.692** | **0.870** |

*Errors in mm/day, with 365 target dates per lead in 2025.*

Chronos-2 had **26.5% lower day-seven MAE than persistence** in this replay. Its advantage over ridge regression was much smaller at 0.016 mm/day. Does that difference matter for a grower's pump schedule?

<details>
<summary><strong>Review the time split, model inputs and evaluation limits</strong></summary>

The dataset comprises 2,922 daily records for a grid cell near Campinas, from [ECMWF ERA5](https://doi.org/10.24381/cds.adbb2d47) via [Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api).

| Period | Role |
| --- | --- |
| 2018–2023 | Train the local models and construct a library of historical weather sequences |
| 2024 | Calibrate forecast intervals separately for each model and lead time |
| 2025 | Evaluate frozen models on later dates, with 365 outcomes at each of seven leads |

The local regression and tree models use weather history from the preceding week and calendar features. The frozen Chronos-2 model uses 365 days of ET₀ history. Input histories differ, and overlap with pretraining data cannot be ruled out. For next-day predictions, hybrid boosting had a lower root mean squared error than Chronos-2 (0.962 versus 0.981 mm/day).

The replay assumes finalized weather through the previous day was already available. Reanalysis has delays and revisions. Consecutive forecast windows overlap. Evaluating operational skill requires archiving forecasts as issued and testing across additional locations and seasons.

</details>

### Can Lia-Agro find the right reference?

For questions about irrigation science, Lia-Agro retrieves passages from a curated library so growers can check the source. The research experiment tested whether low-rank adaptation (LoRA) of the multilingual E5 search model improves the ranking of the top five candidate passages. In a small bilingual test, the expected reference ranked first for **32 of 40 questions** with E5 and **33 of 40** with adaptation. Four questions improved and three regressed.

The test paired 20 constructed questions in English with their Brazilian Portuguese translations. An exploratory 95% paired bootstrap interval for the change ranged from −10 to +15 percentage points. The evidence was too weak to adopt the adapter by default. A future test should include independent grower questions and assess the correctness of complete answers.

## Irrigation strategies

**How much extra water and pumping would it take to keep soil water above a chosen threshold?** The Campinas experiment compared five strategies over 336 simulated days. The three planning strategies used the same hybrid forecaster.

| Strategy | Gross depth applied | Pump starts | Days below threshold |
| --- | ---: | ---: | ---: |
| Fixed 6 mm per day | 2,016 mm | 336 | 23 |
| Refill at the threshold | 1,134 mm | 63 | 65 |
| Plan for one central weather scenario | 1,208 mm | 74 | 16 |
| Plan across 11 historical weather scenarios | 1,276 mm | 90 | 6 |
| Give more weight to adverse scenarios | 1,252 mm | 107 | 5 |

The 11-scenario plan had **10 fewer days below the threshold** than the central plan. It also used **68 mm more water and 16 additional pump starts**. For a small farm, the choice depends on water availability, energy costs, labor and the consequences of crop stress.

<details>
<summary><strong>How the planner works and what happens when only the forecaster changes</strong></summary>

The planner searches seven-day schedules, considers pump capacity and irrigation efficiency, and penalizes water applied, starts, drainage and depletion beyond the threshold. It keeps a limited set of promising schedules at each step. This approximate search cannot guarantee a global optimum.

The simulation covers twelve 28-day windows in 2025. Each starts with 72% available water. The planner applies the first day's decision, updates storage using historical weather and repeats the next morning. The model assumes perfect feedback about simulated storage and a fixed mid-season crop. The same water balance helps plan and evaluate the schedules.

Holding the 11-scenario planner fixed and changing the forecaster produced the following results over the same 336 simulated days.

| Forecaster | Gross depth applied | Pump starts | Days below threshold |
| --- | ---: | ---: | ---: |
| Persistence | 1,310 mm | 93 | 2 |
| Ridge regression | 1,296 mm | 92 | 6 |
| Hybrid boosting | 1,276 mm | 90 | 6 |
| Chronos-2 | 1,280 mm | 94 | 2 |

Chronos-2 and persistence both produced two days below the threshold. Chronos-2 used 30 mm less water and started the pump once more. Days below a modeled threshold cannot establish crop damage or yield benefits.

</details>

### Can soil sensors improve the estimate?

A separate June 2025 test used profiles from [NOAA's Stillwater station in Oklahoma](https://www.ncei.noaa.gov/pub/data/uscrn/products/hourly02/2025/CRNH0203-2025-OK_Stillwater_5_WNW.txt). The final ten days were reserved for evaluation. Adding earlier probe readings reduced mean absolute error in volumetric water content from 4.25 to 3.93 percentage points.

**All ten withheld observations fell below the model's uncertainty band.** The estimates were too wet. This result motivates testing how soil assumptions, sensor depths and observation errors affect the estimated range across multiple Brazilian farms.

## Research roadmap

![Proposed work progresses from recording field events through crop model comparisons and independent forecast tests to controlled field trials.](visuals/roadmap.png)

The next experiments would test whether satellite observations of canopy development improve forecasts beyond a crop calendar, whether learned corrections can preserve the water balance, and whether growers can verify a recommendation using a short text or voice exchange.

| Research direction | Comparison to test |
| --- | --- |
| Crop water demand | Satellite-informed crop coefficients versus a calendar baseline, with [AquaCrop](https://www.fao.org/aquacrop) for seasonal scenarios |
| Satellite evapotranspiration | [geeSEBAL](https://github.com/gee-hydro/geeSEBAL) and local weather estimates against independent measurements on suitably sized fields |
| Geospatial AI | Frozen [Prithvi](https://huggingface.co/ibm-nasa-geospatial/Prithvi-EO-2.0-300M) and [Clay](https://github.com/Clay-foundation/model) features versus simple vegetation indices |
| Physics-informed learning | Bounded adjustments to canopy development with an explicit daily water balance and independent soil profiles |
| Farmer interaction | Compare text and voice in Brazilian Portuguese for comprehension, error correction and time to complete a task |

The proposed field trials would measure applied water, energy, yield and ease of use. No field-level water savings, yield gains or live WhatsApp deployment are claimed.

---

### Data and access

This public repository contains a visual tour and research results. Application source, model files and development history remain private.

Weather from [Open-Meteo](https://open-meteo.com/) and transformed [ERA5 reanalysis](https://doi.org/10.24381/cds.adbb2d47). Color-adjusted CBERS-4A imagery from [INPE / Brazil Data Cube](https://data.inpe.br/bdc/stac/v1/collections/CB4A-WPM-PCA-FUSED-1). These data are used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Contains modified Copernicus Sentinel data (2026), accessed through [Earth Search](https://earth-search.aws.element84.com/v1).
