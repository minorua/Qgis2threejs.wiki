Object Types for Line Layer
============================

This page has a list of object types for line layer.

[Line](#Line) | [Pipe](#Pipe) | [Cone](#Cone) | [Profile](#Profile)

***
## <a name="Line"/> Line

<table><tr><td width="256">
<img src="images/line/Line.png">
</td><td>

<p><strong>three.js object class:</strong></p>
<p><a href="http://threejs.org/docs/#Reference/Objects/Line">Line</a></p>

<p><strong>Specific settings</strong>:</p>
<p>no specific settings</p>

</td></tr></table>



## <a name="Pipe"/> Pipe

Places a cylinder to each line segment and a sphere to each joint.

<table><tr><td width="256">
<img src="images/line/Pipe.png">
</td><td>

<p><strong>three.js geometry classes:</strong></p>
<p><a href="http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry">CylinderGeometry</a> and
  <a href="http://threejs.org/docs/#Reference/Extras.Geometries/SphereGeometry">SphereGeoemtry</a></p>

<p><strong>Specific settings</strong>:</p>
<ul>
<li><p>Radius</p>
<p>Numerical value.</p></li>
</ul>

</td></tr></table>



## <a name="Cone"/> Cone

Places a cone to each line segment. Top of cone towards forward direction.

<table><tr><td width="256">
<img src="images/line/Cone.png">
</td><td>

<p><strong>three.js geometry class:</strong></p>
<p><a href="http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry">CylinderGeometry</a></p>

<p><strong>Specific settings</strong>:</p>
<ul>
<li><p>Radius</p>
<p>Numerical value.</p></li>
</ul>

</td></tr></table>



## <a name="Profile"/> Profile

Makes a vertical plane between each line segment and zero elevation.

<table><tr><td width="256">
<img src="images/line/Profile.png">
</td><td>

<p><strong>three.js geometry class:</strong></p>
<p><a href="http://threejs.org/docs/#Reference/Extras.Geometries/PlaneGeometry">PlaneGeometry</a></p>

<p><strong>Specific settings</strong>:</p>
<p>no specific settings</p>

</td></tr></table>


一部の画像は[地理院タイル](http://portal.cyberjapan.jp/help/development/ichiran.html) (ort, gazo1, dem), [国土数値情報](http://nlftp.mlit.go.jp/ksj/) (河川データ, 国土交通省)を利用して作成しました.

***
Back to [Export Settings](ExportSettings) | Qgis2threejs plugin version 1.0-dev
