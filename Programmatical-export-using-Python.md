**This feature will be added in version 1.4**

Do you want to export many scenes to web? You can do it programmatically using Python!

### Step 1
You need to prepare an export settings file. The export settings contains various items, so you might want to create the settings file using the plugin dialog.

Procedure:

1. Open a project and click the Qgis2threejs button in the web tool bar to open the plugin dialog.
2. Configure the export settings.
3. Click the Run button to see the export on the web browser and check that the the settings are good.
4. Open the plugin dialog again, click the settings button at the bottom-left corner, and then save the export settings to a file (file extension is `.qto3settings`).

### Step 2
You are ready to play with Python. Let's open the QGIS Python console. Maybe you need QGIS whose version >= 2.6???

```Python
from PyQt4.QtCore import QSize
from qgis.core import QgsMapSettings, QgsRectangle
from Qgis2threejs.api import RotatedRect, ExportSettings, exportToThreeJS

# Create an export settings object
export_settings = ExportSettings()

# Path to the prepared .qto3settings file
settings_path = "D:/example.qto3settings"
#from os.path import expanduser
#home = expanduser("~")

export_settings.loadSettingsFromFile(settings_path)

# Map settings
## Method 1. Get map settings from the map canvas
mapSettings = iface.mapCanvas().mapSettings()
outputSize = mapSettings.outputSize()

## Method 2. Create a new map settings
# outputSize = QSize(600, 400)
# mapSettings = QgsMapSettings()
# mapSettings.setOutputSize(outputSize)
# TODO: add layers

# Places to export, size of extent and rotation
places = [(u'135', QgsPoint(135, 35)), (u'136', QgsPoint(136, 35)), (u'137', QgsPoint(137, 35)) ]
width = 2000.
height = width * outputSize.width() / outputSize.height()
rotation = 0

# Output filename template
path_tmpl = "D:/output_places/{0}.html"

wgs84 = QgsCoordinateReferenceSystem(4326)
pmercator = QgsCoordinateReferenceSystem(3857)
transform = QgsCoordinateTransform(wgs84, pmercator)

for name, point in places:
  # Coordinate transformation
  center = transform.transform(point)

  # Set map extent
  ## Method 1. use QgsRectangle
  mapSettings.setExtent(QgsRectangle(center.x() - width / 2, center.y() - height / 2, center.x() + width / 2, center.y() + height / 2))
  ## Method 2. use RotatedRect
  # rect = RotatedRect(center, width, height, rotation)
  # rect.toMapSettings(mapSettings)

  export_settings.setMapSettings(mapSettings)
  export_settings.setOutputFilename(path_tmpl.format(name))

  # Check validity of export settings
  err_msg = export_settings.checkValidity()
  if err_msg:
    print err_msg
    break
  if exportToThreeJS(export_settings, iface.legendInterface()):
    print name + " exported"

  # from Qgis2threejs import qgis2threejstools as tools
  # tools.openHTMLFile(export_settings.htmlfilename)
```

# TODO

* into UTM projection
* api.Exporter class and smaller export code