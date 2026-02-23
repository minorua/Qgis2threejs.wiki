## DEM Provider

### GSI Elevation Tile Provider

This DEM provider fetches elevation data from the web server of the Geospatial Information Authority of Japan and provides it to Qgis2threejs.
The tiled elevation data is based on the widely used map tile system known as "XYZ tile" scheme, and each tile is provided in CSV format.

Currently, only the **DEM10B text format** is supported. It covers the area of Japan at zoom levels from 0 to 14.

Please read and comply with the [Terms of Use on the Geospatial Information Authority of Japan website](http://www.gsi.go.jp/ENGLISH/page_e30286.html).

***

このプラグインは、国土地理院が提供する地理院タイル（標高タイル）を取得し、Qgis2threejsで地形データとして利用できるようにします。

現在利用できるタイルは **（DEM10B テキスト形式）** のみです。

取得されるデータの利用にあたっては、[国土地理院コンテンツ利用規約](http://www.gsi.go.jp/kikakuchousei/kikakuchousei40182.html)
を確認し、これに従ってください。

* 地理院タイル一覧(DEM) - https://maps.gsi.go.jp/development/ichiran.html#dem
* 標高タイルの詳細仕様 - https://maps.gsi.go.jp/development/demtile.html