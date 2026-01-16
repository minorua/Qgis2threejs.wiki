In QGIS 3.36 or later, the **Qt WebEngine** view — which is based on Chromium browser — can be used with Qgis2threejs plugin.

If **PyQt-WebEngine** is not installed, you will need to install it first.

## Installing PyQt-WebEngine

### Using the OSGeo4W Installer

1. Select **Advanced Install**.
2. On the **Select Packages** screen, find `python3-pyqtwebengine` package, and click the **skip** text to choose the latest version.
3. Click the **Next** button, then proceed with the installation.

**Note:**  
As of November 2025, OSGeo4W does not provide the package `python3-pyqt6.qtwebengine`.
Only PyQt5-based package `python3-pyqtwebengine` may be available.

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

## Notes

- When **PyQt-WebEngine** is available, a new item named **"Qgis2threejs Exporter (WebEngine)"** will appear under the **Web — Qgis2threejs** submenu.
- In **Qgis2threejs version 2.8**, if PyQt-WebEngine is available, clicking the **Qgis2threejs** toolbar icon will launch the exporter using the **WebEngine** view. However, after you launch the exporter by selecting "Qgis2threejs Exporter (WebKit)" from the menu, the last-used web view will be used.
