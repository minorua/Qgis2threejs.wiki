Object Types for Point Layer
============================

This page describes object types for point layer, and their specific settings.

[Sphere](#Sphere) | [Cylinder](#Cylinder) | [Cube](#Cube) | [Cone](#Cone) | [Disk](#Disk) | [Icon](#Icon) | [JSON model](#JSON)

***
## <a name="Sphere"/> Sphere

**three.js geometry class:**

  [SphereGeoemtry](http://threejs.org/docs/#Reference/Extras.Geometries/SphereGeometry)

**Settings**:

* Radius

  Numerical value.

**Origin**:

  center of sphere



***
## <a name="Cylinder"/> Cylinder

**three.js geometry class:**

  [CylinderGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry)

**Settings**:

* Radius

  Numerical value.

* Height

  Numerical value.

**Origin**:

  center of bottom (if height > 0)


***
## <a name="Cube"/> Cube

**three.js geometry class:**

  [CubeGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CubeGeometry)

**Settings**:

* Width

  Numerical value.

* Depth

  Numerical value.

* Height

  Numerical value.

**Origin**:

  center of bottom (if height > 0)



***
## <a name="Cone"/> Cone

**three.js geometry class:**

  [CylinderGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry)

**Settings**:

* Radius

  Numerical value.

* Height

  Numerical value.

**Origin**:

  center of bottom (if height > 0)



***
## <a name="Disk"/> Disk

**three.js geometry class:**

  [CylinderGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry)

**Settings**:

* Radius

  Numerical value.

* Dip

  In degrees.

* Dip direction

  In degrees.

**Origin**:

  center of disk  



***
## <a name="Icon"/> Icon

**three.js object class:**

  [Sprite](http://threejs.org/docs/#Reference/Objects/Sprite)

**Settings**:

* Image file

  File path.

* Scale

  Numerical value.



**Origin**:

  center of image



***
## <a name="JSON"/> JSON model

**Settings**:

* JSON file

  File path.

* Scale

  Numerical value.

* Rotation (x)

  In degrees.

* Rotation (z)

  In degrees.


**Origin**:

  origin of model



***
Back to [Export Settings](ExportSettings.html) | Qgis2threejs plugin version 1.0-dev
