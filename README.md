# IrrigaHub

**Where should I check the crop, and how much water would it take to irrigate the field?**

IrrigaHub helps growers explore both questions before starting the pump. It combines satellite images, a seven-day weather forecast and a model of the water available to roots. Growers can compare irrigation plans and ask Lia-Agro to explain the results in English or Brazilian Portuguese.

Follow one **2.93-hectare field in Petrolina, Brazil**, through four screens. This archived demonstration uses real weather and satellite data with an illustrative field boundary and crop settings. The irrigation figures are simulations.

[1. Map the field](#1-map-the-field) · [2. Compare plans](#2-compare-irrigation-plans) · [3. Check the evidence](#3-check-the-evidence) · [4. Ask Lia-Agro](#4-ask-lia-agro)

## 1. Map the field

Find a location, then draw the field boundary or import an existing one. Slide the divider to compare a satellite image of the farm with a map of crop greenness. IrrigaHub uses the outline to calculate the area and identify which satellite observations fall inside it.

![Field Map showing a 2.93-hectare outline over CBERS-4A imagery on the left and Sentinel-2 crop greenness on the right.](screenshots/field-map.png)

**Where would you look first?** The red patches along the eastern edge have lower greenness values (NDVI). They give the grower a place to start a field visit. Several things could explain the pattern, including shade, harvest or water stress.

## 2. Compare irrigation plans

Select **Use field** and enter the crop, soil and irrigation system settings. For this example, the grower selects lettuce on loam. The dashboard uses recent weather and the forecast to project how much water would remain available to the crop over the next week.

![Seven-day chart comparing available soil water with irrigation in purple and without irrigation in green. The first simulated application is 18 mm.](screenshots/dashboard.png)

**Can the system keep up?** The green line stays below the orange threshold all week without irrigation. The purple line shows the proposed schedule taking several days to reach it. For this field, the first simulated application of **18 mm** translates to **527 m³ of water and 2 hours 15 minutes of running time**. A grower can compare those figures with the water and pumping time available.

## 3. Check the evidence

Open **Field analysis** to see how uncertain the soil water estimate is and whether the same parts of the field keep standing out in satellite images.

![A chart of 128 root-zone water simulations beside a Sentinel-2 canopy moisture map with a recurring low-value area along the eastern edge.](screenshots/field-analysis.png)

**Does the whole field tell the same story?** The chart on the left estimates water around the roots. Its shaded band shows the middle 80% of 128 simulations. The map on the right shows an index sensitive to moisture in the crop canopy (NDMI).

The median change in that index was positive across the field, yet **all 17 cells flagged for low values had also been flagged previously**. A grower could compare a soil reading at the eastern edge with one in the interior to investigate that difference.

## 4. Ask Lia-Agro

Choose **Satellite changes** to ask what changed between observations. Lia-Agro brings the crop greenness map from step 1 and the seven-day water forecast from step 2 into one conversation. The prototype also supports local testing of this workflow through a WhatsApp simulator.

![Lia-Agro explains the decline in crop greenness, counts repeatedly flagged cells and suggests checks before irrigation.](screenshots/lia-agro.png)

**What would you check before starting the pump?** Lia-Agro reports that 22 of the 24 satellite cells flagged for low greenness were also flagged on the previous date. It suggests checking for harvest, shade or stress and verifying water near the roots. The satellite observations help direct the visit. The water model supplies the simulated irrigation amount.

## From a field visit to a better estimate

A grower can bring a root-zone water reading back into IrrigaHub to update the estimate. Over a season, growers and researchers could compare forecasts with later field measurements to learn when the model is reliable and where it needs adjustment.

IrrigaHub v1.4.2 is a research prototype. Field validation is still needed before using it for operational irrigation decisions. The application source and development history are private.

### Data credits

Weather from [Open-Meteo](https://open-meteo.com/) and color-adjusted CBERS-4A imagery from [INPE / Brazil Data Cube](https://data.inpe.br/bdc/stac/v1/collections/CB4A-WPM-PCA-FUSED-1), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Contains modified Copernicus Sentinel data (2026), accessed through [Earth Search](https://earth-search.aws.element84.com/v1).
