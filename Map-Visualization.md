The map visualization code is under `html/app` and Leaflet is used to query to the ArcGIS Online.
Data migration from the MySQL to ArcGIS is explained in [Admin Interfaces](https://github.com/OpenDataEnterprise/impact-map/wiki/Admin-Interfaces-(For-Developers))

# File Execution Sequences
- If a user clicks the "Map" menu, it loads the `html/map.html` file.
- `html/app/bootloader.js` is called from `map.html`. The JS files make use of the [DOJO Toolkit](https://en.wikipedia.org/wiki/Dojo_Toolkit) as the JS framework to structure the AJAX/jQuery calls. 
- `bootloader.js` first calls `Main.js` which calls other JS files (to create control bars and search boxes). 
- Particularly, `html/app/js/map/MapController.js` loads the OpenStreetMap as the base map (and adds other widgets).
- 'html/app/js/map/map_config.js` loads ArcGIS data on top of the base map (i.e., `MapController` makes use of `MapConfig` to load the data, and `map_config.js` has a hardcoded URL to the ArcGIS DB. 
   - If the system is revised to use the data from the MySQL directly, query statements to the ESRI (e.g., `L.esri.Tasks.Query`) need to be replaced to AJAX calls to the MySQL. 

# Data Export
- Actual functions that export data (either CSV or JSON) from the map table is implemented in `html/app/widgets/tableResults.js`.
- The export functions are triggered from `LayerControl.js`
