---
title: Raster Data Editor
description: "Style raster data such as elevation and satellite imagery with sliders, then export the settings as code"
slug: "raster-style-editor"
weight: 4
categories: "data-visualization-map"
address: https://raster-style-editor.dataviz.jp/
image: "images/cover_raster-style-editor.png"
---

{{< external-link-card
    url="https://raster-style-editor.dataviz.jp/"
    title="Raster Data Editor"
    image="images/cover_raster-style-editor.png"
    site="dataviz.jp"
    description="Style raster data such as elevation and satellite imagery with sliders, then export the settings as code"
>}}
{{< /external-link-card >}}

## What is this tool?

This tool lets you decide how GIS raster data such as elevation, population density, and satellite imagery should look by moving sliders. The settings you choose can be exported as working MapLibre GL JS or OpenLayers code, or as a map style for kepler.gl.

## Features

- Elevation...Adjust hypsometric tints, hillshading, and 3D terrain using GSI elevation tiles. Compare the same settings across places with different terrain, such as Mt. Fuji and Aso.
- Single band...Using population density (2020 Census of Japan, about 1 km mesh), look at the value distribution and choose the color range, scale (linear, square root, log), color scheme, and classification (equal interval, quantile, natural breaks, geometric).
- Satellite imagery...Using Sentinel-2 imagery around Mt. Fuji, choose band combinations, brightness range and gamma, and two-band indices such as NDVI with a color scheme.
- Your own data...Open your own GeoTIFF in the single-band and imagery pages. Files are read only in your browser and are not uploaded.
- Export...Copy a MapLibre layer definition, an OpenLayers style, a complete working page, or a style for kepler.gl.

## How to use

- 1. Choose a subject (elevation, single band, or satellite imagery) from the tabs at the top.
- 2. Pick a place or sample and move the sliders to set the look.
- 3. Choose a format under the export section and copy the code.

## Data format

- Single band: GeoTIFF (the first band is used)
- Satellite imagery: multi-band GeoTIFF
- To export for kepler.gl, publish a Web Mercator (EPSG:3857) Cloud Optimized GeoTIFF over https with CORS enabled.
