---
title: ラスター・データ・エディタ
description: 標高や衛星画像などのラスターデータの見た目を、つまみで決めてコードとして持ち出す
slug: "raster-style-editor"
weight: 4
categories: "data-visualization-map"
address: https://raster-style-editor.dataviz.jp/
image: "images/cover_raster-style-editor.png"
---

{{< external-link-card
    url="https://raster-style-editor.dataviz.jp/"
    title="ラスター・データ・エディタ"
    image="images/cover_raster-style-editor.png"
    site="dataviz.jp"
    description="標高や衛星画像などのラスターデータの見た目を、つまみで決めてコードとして持ち出す"
>}}
{{< /external-link-card >}}

## どんなツールか？

標高、人口密度、衛星画像といった GIS のラスターデータの見た目を、つまみを動かしながら決めていくツールです。決めた設定は、そのまま動く MapLibre GL JS や OpenLayers のコードとして持ち出せます。kepler.gl の地図スタイルとしても書き出せます。

## 機能

- 標高...国土地理院の標高タイルを使い、段彩・陰影・立体（3D の地形）を調整する。富士山や阿蘇など、地形の性格が違う場所で同じ設定を見比べられる。
- 単バンド...人口密度（2020年国勢調査、約1kmメッシュ）を題材に、値の分布を見ながら、色を割り当てる範囲、目盛りの取り方（線形・平方根・対数）、配色、階級の区切り方（等間隔・分位数・自然分類・等比）を決める。
- 衛星画像...Sentinel-2（富士山周辺）を題材に、バンドの組み合わせ、明るさの範囲とガンマ、NDVI などの2バンドの指数と配色を決める。
- 手元のデータ...単バンドと衛星画像では、手元の GeoTIFF を開ける。ファイルはブラウザの中だけで読み、どこにも送らない。
- 書き出し...MapLibre のレイヤー定義、OpenLayers のスタイル定義、そのまま動くページ全体、kepler.gl 用のスタイルを選んでコピーできる。

## 使い方

- 1. 上のタブで題材（標高・単バンド・衛星画像）を選ぶ。
- 2. 場所やサンプルを選び、つまみを動かして見た目を決める。
- 3. 「コードとして持ち出す」で形式を選び、コードをコピーする。

## データ形式

- 単バンド：GeoTIFF（1番目のバンドを使う）
- 衛星画像：複数バンドの GeoTIFF
- kepler.gl 用に書き出す場合は、Web メルカトル（EPSG:3857）の Cloud Optimized GeoTIFF を https で、ほかのサイトから読める設定（CORS）で公開しておく必要がある。
