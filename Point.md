Object Types for Point Layer
============================

This page has a list of object types for point layer.

[Sphere](#Sphere) | [Cylinder](#Cylinder) | [Cube](#Cube) | [Cone](#Cone) | [Disk](#Disk) | [Icon](#Icon) | [JSON model](#JSON)

***
## <a name="Sphere"/> Sphere

Sphere with specified radius, color and transparency

<table><tr><td width="256">
<img src="images/point/Sphere.png">
</td><td>

<p><strong>three.js geometry class:</strong></p>
<p><a href="http://threejs.org/docs/#Reference/Extras.Geometries/SphereGeometry">SphereGeoemtry</a></p>

<p><strong>Specific settings</strong>:</p>
<ul>
<li><p>Radius</p>
<p>Numerical value.</p></li>
</ul>

<p><strong>Origin</strong>:</p>
<p>center of sphere</p>

</td></tr></table>



## <a name="Cylinder"/> Cylinder

Cylinder with specified radius, height, color and transparency

<table><tr><td width="256">
<img src="images/point/Cylinder.png">
</td><td>

<p><strong>three.js geometry class:</strong></p>
<p><a href="http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry">CylinderGeometry</a></p>

<p><strong>Specific settings</strong>:</p>
<ul>
<li><p>Radius</p>
<p>Numerical value.</p></li>
<li><p>Height</p>
<p>Numerical value.</p></li>
</ul>

<p><strong>Origin</strong>:</p>
<p>center of bottom (if height > 0)</p>

</td></tr></table>



## <a name="Cube"/> Cube

Cube with specified width, depth, height, color and transparency

<table><tr><td width="256">
<img src="images/point/Cube.png">
</td><td>

<p><strong>three.js geometry class:</strong></p>
<p><a href="http://threejs.org/docs/#Reference/Extras.Geometries/CubeGeometry">CubeGeometry</a></p>

<p><strong>Specific settings</strong>:</p>
<ul>
<li><p>Width</p>
<p>Numerical value.</p></li>
<li><p>Depth</p>
<p>Numerical value.</p></li>
<li><p>Height</p>
<p>Numerical value.</p></li>
</ul>

<p><strong>Origin</strong>:</p>
<p>center of bottom (if height > 0)</p>

</td></tr></table>



## <a name="Cone"/> Cone

Cone with specified radius, height, color and transparency

<table><tr><td width="256">
<img src="images/point/Cone.png">
</td><td>

<p><strong>three.js geometry class:</strong></p>
<p><a href="http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry">CylinderGeometry</a></p>
<p><strong>Specific settings</strong>:</p>

<ul>
<li><p>Radius</p>
<p>Numerical value.</p></li>
<li><p>Height</p>
<p>Numerical value.</p></li>
</ul>

<p><strong>Origin</strong>:</p>
<p>center of bottom (if height > 0)</p>

</td></tr></table>



## <a name="Disk"/> Disk

Disk with specified radius, orientation, color and transparency

<table><tr><td width="256">
<img src="images/point/Disk.png">
</td><td>

<p><strong>three.js geometry class:</strong></p>
<p><a href="http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry">CylinderGeometry</a></p>

<p><strong>Specific settings</strong>:</p>
<ul>
<li><p>Radius</p>
<p>Numerical value.</p></li>
<li><p>Dip</p>
<p>In degrees. See <a href="http://en.wikipedia.org/wiki/Strike_and_dip">http://en.wikipedia.org/wiki/Strike_and_dip</a>.</p></li>
<li><p>Dip direction</p>
<p>In degrees.</p></li>
</ul>

<p><strong>Origin</strong>:</p>
<p>center of disk  </p>

</td></tr></table>



## <a name="Icon"/> Icon

Image which always faces towards the camera

<table><tr><td width="256">
<img src="images/no_image.png">
</td><td>

<p><strong>three.js object class:</strong></p>
<p><a href="http://threejs.org/docs/#Reference/Objects/Sprite">Sprite</a></p>

<p><strong>Specific settings</strong>:</p>
<ul>
<li><p>Image file</p>
<p>File path.</p></li>
<li><p>Scale</p>
<p>Numerical value.</p></li>
</ul>

<p><strong>Origin</strong>:</p>
<p>center of image</p>

</td></tr></table>



## <a name="JSON"/> JSON model

<table><tr><td width="256">
<img src="images/no_image.png">
</td><td>

<p><strong>Specific settings</strong>:</p>
<ul>
<li><p>JSON file</p>
<p>File path.</p></li>
<li><p>Scale</p>
<p>Numerical value.</p></li>
<li><p>Rotation (x)</p>
<p>In degrees.</p></li>
<li><p>Rotation (z)</p>
<p>In degrees.</p></li>
</ul>

<p><strong>Origin</strong>:</p>
<p>origin of model</p>

</td></tr></table>


一部の画像は[地理院タイル](http://portal.cyberjapan.jp/help/development/ichiran.html) (gazo1, dem)を利用して作成しました.

***
Back to [Export Settings](ExportSettings) | Qgis2threejs plugin version 1.0-dev
