---
title: Distance Cartogram
description: Redraw Japan’s 47 prefectures so that distance from a chosen origin shows travel time or cost
slug: "distance-cartogram"
weight: 1
categories: "data-visualization-map"
address: https://distance-cartogram.dataviz.jp/
image: "images/cover_distance-cartogram.png"
---

{{< external-link-card
    url="https://distance-cartogram.dataviz.jp/"
    title="Distance Cartogram"
    image="images/cover_distance-cartogram.png"
    site="dataviz.jp"
    description="Redraw Japan’s 47 prefectures so that distance from a chosen origin shows travel time or cost"
>}}
{{< /external-link-card >}}

## What is this tool?

Choose one prefecture as the origin, and the tool moves every other prefecture to a distance proportional to the travel time or cost from that origin. Directions stay the same; only the distances change.

With Tokyo as the origin and travel time as the value, places that are quick to reach by Shinkansen or air move closer to Tokyo, and places that need several connections move away. Colors separate places that moved closer than average from those that moved farther, and a line shows how far each place moved from its original position. Concentric rings mark the time from the origin.

The tool covers Japan’s 47 prefectures.

## Features

- Input formats: automatically detects a long table (origin, destination, value) or a matrix with prefectures on both axes
- Prefecture matching: names or codes (`13`, `130001`)
- Public controls: switch the origin, switch between the original map and the cartogram, switch the value column (rail, air, car and so on), play the smoothing, and show or hide place dots, place names, prefecture borders and the original coastline
- Units: read from a bracket in the header, such as "Travel time (min)", and editable
- Annotations: title, source, source URL and legend position
- Export: SVG / PNG / CSV / JSON
- Sharing: publish a public page (`share.html?id=`) and an embed code from a saved project
- Project saving: save and restore data and settings in the cloud

## How to use

1. Upload a CSV or TSV file, or load the sample data
2. In Mapping, check the origin column, the destination column and the unit
3. Below the map, choose the origin and the value column, and compare the original map with the cartogram
4. Adjust smoothing and visible elements below the map, and the title, source and legend in Annotate
5. Export an image, or save the project and share it publicly if needed

## Data format

- File formats: CSV / TSV
- Long table: one row per pair of origin and destination, with origin, destination and value columns. With several value columns, viewers can switch between them
- Matrix table: the first column lists origins, the headers from the second column list destinations, and the cells hold values
- Values are numbers that grow with distance from the origin, such as travel time, cost or route length
- Covers Japan’s 47 prefectures
- Sample: travel time between prefectures (rail, air, car), processed from the 6th Inter-Regional Travel Survey (2015) by the Ministry of Land, Infrastructure, Transport and Tourism of Japan

The map is processed from Global Map Japan by the Geospatial Information Authority of Japan.
