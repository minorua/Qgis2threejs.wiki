In QGIS 3.36 or later, the **Qt WebEngine** view — which is based on Chromium browser — can be used with Qgis2threejs plugin.

If **PyQt-WebEngine** is not installed, you will need to install it first.

## Installing PyQt-WebEngine

### Using the OSGeo4W Installer

1. Select **Advanced Install**.
2. On the **Select Packages** screen, find `python3-pyqtwebengine` package, and click the **skip** text to choose the latest version.
3. Click the **Next** button, then proceed with the installation.

**Note:**  
**QGIS 4.0**, released in March 2026, is based on **Qt6**. However, the PyQt-WebEngine package for Qt6 is currently not provided in OSGeo4W. The available `python3-pyqtwebengine` package is based on PyQt5. Therefore, in QGIS 4.0 installed via OSGeo4W, the preview function that relies on Qt WebEngine is not available. The export function can still be used.

### On Debian/Ubuntu

`sudo apt install python3-pyqt5.qtwebengine`

**Note:**  
`python3-pyqt5.qtwebengine` version **5.15.6** or later is required.
On some distributions (e.g. Ubuntu 22.04), the version provided by the system package manager may be older and does not meet this requirement.

### On macOS

On macOS, official QGIS distributions may include an outdated version of **PyQt5**, which can prevent Qgis2threejs from running properly.
Follow the steps below to install or update the required packages inside the QGIS bundled Python environment.

1. Open **Terminal**.

2. Check your QGIS application name — usually one of the following:
   - `QGIS-LTR.app` (Long Term Release)
   - `QGIS.app` (Latest version)

   If your QGIS application name is QGIS.app, replace QGIS-LTR.app with QGIS.app in the commands below.

3. Uninstall old PyQt5 packages:

   `/Applications/QGIS-LTR.app/Contents/MacOS/bin/pip3 uninstall PyQt5`

4. Install the required packages:

   `/Applications/QGIS-LTR.app/Contents/MacOS/bin/pip3 install PyQt5 PyQtWebEngine`

**Note:**  
The above procedure reflects the installation method as confirmed in November 2025. For more details, please refer to [Issue #327](https://github.com/minorua/Qgis2threejs/issues/376)
