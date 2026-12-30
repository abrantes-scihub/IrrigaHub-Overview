# IrrigaHub

**How might a field’s water supply change over the next seven days?**

IrrigaHub brings satellite imagery, weather forecasts and a soil water model together so growers and researchers can explore that question for a field they select. The prototype supports English and Brazilian Portuguese.

[Field map](#map-the-field) · [Irrigation scenarios](#compare-irrigation-scenarios) · [Field analysis](#inspect-changes-in-the-crop) · [Lia-Agro](#ask-lia-agro)

![A field in Petrolina with a movable divider between satellite imagery and a vegetation map. The outline covers 2.93 hectares.](screenshots/field-map.png)

*Petrolina, Pernambuco, Brazil · Archived demonstration · IrrigaHub v1.4.2*

## Map the field

Start with a place name, coordinates or a device location shared with permission. Draw a boundary over satellite imagery or import an existing outline. The comparison above shows 2 m CBERS-4A imagery on the left and a 10 m Sentinel-2 vegetation index (NDVI) on the right. The two images were acquired on different dates.

In this example, the red cells near the eastern edge give a grower somewhere to inspect. A low vegetation index alone cannot tell us whether the crop needs water.

## Compare irrigation scenarios

Choose a crop, soil and irrigation system. IrrigaHub uses recent weather and a seven-day forecast to simulate available soil water with and without irrigation. The dashboard translates a simulated depth into water volume and system running time.

![The irrigation dashboard compares soil water with and without irrigation and shows estimated water demand, rainfall and system capacity.](screenshots/dashboard.png)

## Inspect changes in the crop

The field analysis view pairs two kinds of evidence. The chart shows a range of possible root-zone water levels from 128 simulations. The map shows a satellite index sensitive to canopy moisture (NDMI). A field observation can help check the model when the two tell different stories.

![Field analysis with a root-zone water estimate and uncertainty band beside a dated Sentinel-2 canopy moisture map.](screenshots/field-analysis.png)

## Ask Lia-Agro

Lia-Agro answers questions in English or Brazilian Portuguese. Here it compares two satellite observations, identifies areas worth inspecting and explains what the water model projects. The prototype also supports local testing of a WhatsApp conversation.

![Lia-Agro explains recent satellite changes in the Petrolina example and suggests what to check in the field.](screenshots/lia-agro.png)

## About this demonstration

These screenshots use archived weather and satellite observations with an illustrative boundary and crop settings. The irrigation amounts are simulations. The prototype has not been validated for operational irrigation decisions.

This public repository contains a visual overview. The application source and development history are private.

### Data credits

Weather from [Open-Meteo](https://open-meteo.com/) and color-adjusted CBERS-4A imagery from [INPE / Brazil Data Cube](https://data.inpe.br/bdc/stac/v1/collections/CB4A-WPM-PCA-FUSED-1), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Contains modified Copernicus Sentinel data (2026), accessed through [Earth Search](https://earth-search.aws.element84.com/v1).
