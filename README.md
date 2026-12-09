# Manual for building a digital field mapping system for structural geology using Qfield for QGIS  <br>
## Used by Utrecht University BSc GEO3-1307 Structural Geology and MSc GEO4-1430 Fieldwork Research Instruction Geology courses  <br>
**Author:** Liviu Matenco  <br>
**Institution:** Utrecht University  <br>
**Version:** 2.0  <br>
**License:** MIT License   <br>
  <br>
## Requirements:   <br>
### **QGIS for any computer:** to define the digital field mapping project and post-fieldwork processing, https://qgis.org  <br>
### **Qfield for mobile devices/smartphones with GPS hardware incorporated:** for fieldwork mapping, https://qfield.org  <br>
  <br>
### The example solution `UU_GEO_fieldwork` is a students fieldwork area in SE Spain.   <br>
### The dataset provided is not real, has been modified for educational purposes.<br>
Note: The project and layers describe the CRS projection Worldwide system: Pseudo-Mercator / Ellipsoid Wold Geodetic System 1984 (WGS84), EPSG: 3857, which is less (1-2m) precise. If you need a better resolution, use your local projection system, but define the same CRS for the project and for the enclosed layers.<br>
  <br>
---  <br>
## What's New in Version 2.0<br>
* **Dynamic Categories:** Replaced static characterisation of `Types` to a dynamic one<br>
* **Generations of structures:** Assignment of levels of the same type (i.e . generations) in a `Generation` field.<br>
* **Replaced external png symbols:** Internal QGIS/Qfield Simple symbols are now used.<br>
* **Support for the Qfield Structural Geology Calculator, v 2.0:** Dynamic assignment of the `Types` field. See https://github.com/liviumatenco/Qfield-Structural-Geology-Calculator.<br>
    <br>
# Workflow in QGIS  <br>
### QGIS has different setups in various versions. The workflow is build in QGIS 4.2.1 for MacOS (27, Golden Gate). You may need to update the guide to your setup.  <br>
  <br>
> First install the Qfield Sync plugin for QGIS:  <br>
`Plugins` -> `Manage and install plugins` -> `Qfield Sync` -> `Install`  <br>
## Step 1: Project Definition.  <br>
Create a folder called `UU_GEO_fieldwork` with a sub-folder called `photos`, another sub-folder called `maps`  <br>
and another sub-folder called `fieldwork`.   <br>
Move the `symbols` folder from the `supplementary files` folder to the `UU_GEO_fieldwork` folder.  <br>
Open QGIS  <br>
Project -> Properties  <br>
---General  <br>
------Save paths  <br>
---------// The path is set to relative starting with the `UU_GEO_fieldwork` folder  <br>
---------Relative -> Apply  <br>
---CRS  <br>
------Filter  <br>
---------// Worldwide system: Pseudo-Mercator / Ellipsoid Wold Geodetic System 1984 (WGS84), EPSG: 3857  <br>
---------3857 -> Select -> Apply  <br>
---Qfield  <br>
------Attachments and folders  <br>
---------// Limiting the resolution of pictures to avoid creating projects too large in size  <br>
---------Maximum pixels  <br>
------------2400 px  <br>
---Save and close Project properties (OK)  <br>
Project -> Save as ...  <br>
---Save in the root folder UU_GEO_fieldwork with the name `UU_GEO_fieldwork.qgz`  <br>
## Step 2: Create a geopackage file containing multiple layers/tables  <br>
### Create the first file  <br>
Layer -> Create layer -> New GeoPackage Layer ...  <br>
---Filename  <br>
------Save in sub-folder fieldwork with the name `fieldwork.gkpg` -> Save  <br>
---Table name  <br>
------// Layer containing your stops  <br>
------locations  <br>
---Geometry type  <br>
------Point  <br>
---Include Z dimension  <br>
------yes  <br>
---Include M Value  <br>
------yes  <br>
---EPSG  <br>
------Universal Transverse Mercator (UTM) Z0ne 30N / Ellipsoid European Datum 1950 (ED50), EPSG: 3857  <br>
---// Define de follwowing structure, case sensitive  <br>
---Field List, all types are Text (string)  <br>
------uuid  <br>
------name  <br>
------description  <br>
------color  <br>
------rock type  <br>
------rock  <br>
------Team  <br>
------timestamp  <br>
------latlong(WGS84)  <br>
------xy-UTM30(ED50)  <br>
------Altitude  <br>
------Scope  <br>
---Save/OK  <br>
### Continue creating other layers/tables in the same geopackage file  <br>
Browser panel -> Project home -> fieldwork -> Right click `fieldwork.gkpg` -> New Table ...  <br>
---Name  <br>
------// Layer containing your structural measurements  <br>
------measurements  <br>
---Geometry type  <br>
------Point  <br>
---Include Z dimension  <br>
------yes  <br>
---Include M Value  <br>
------yes  <br>
---EPSG  <br>
------// Worldwide system: Pseudo-Mercator / Ellipsoid Wold Geodetic System 1984 (WGS84), EPSG: 3857  <br>
      3857  <br>
---// Define de follwowing structure, case sensitive  <br>
---Add Field, all types are Text (string)  <br>
------Type---------type Text (string)  <br>
------Generation--------type Integer (32 bit)<br>
------Dip azimuth------type Integer (32 bit)  <br>
------Dip---------type Integer (32 bit)  <br>
------Trend---------type Integer (32 bit)  <br>
------Plunge------type Integer (32 bit)  <br>
------Top to------type Integer (32 bit)  <br>
------Attachment------type Text (string)  <br>
------Team---------type Text (string)  <br>
------timestamp------type Text (string)  <br>
------latlong(WGS84)---type Text (string)  <br>
------xy-UTM30(ED50)---type Text (string)  <br>
------Altitude------type Text (string)  <br>
------Scope---------type Text (string)  <br>
---Save/OK  <br>
### Continue creating other layers/tables in the same geopackage file   <br>
Browser panel -> Project home -> fieldwork -> Right click fieldwork.gkpg -> New Table ...  <br>
---Name  <br>
------// Layer containing your locations photos (multiple possible in each stop)  <br>
------photos  <br>
---Geometry type  <br>
------No geometry  <br>
---// Define de follwowing structure, case sensitive  <br>
---Add Field, all types are Text (string)  <br>
------photo_uuid  <br>
------photo  <br>
------direction  <br>
------timestamp  <br>
------latlong(WGS84)  <br>
------Altitude  <br>
------filename  <br>
------Scope  <br>
---Save/OK  <br>
### Continue creating other layers/tables in the same geopackage file  <br>
Browser panel -> Project home -> fieldwork -> Right click fieldwork.gkpg -> New Table ...  <br>
---Name  <br>
------// Layer containing your interpretations of lithological, stratigraphic, structural or tectonic contacts  <br>
------lines  <br>
---Geometry type  <br>
------LineString  <br>
---Include Z dimension  <br>
------yes  <br>
---Include M Value  <br>
------yes  <br>
---EPSG  <br>
------// Worldwide system: Pseudo-Mercator / Ellipsoid Wold Geodetic System 1984 (WGS84), EPSG: 3857  <br>
      3857  <br>
---// Define de follwowing structure, case sensitive  <br>
---Add Field, all types are Text (string)  <br>
------type  <br>
------description  <br>
------color  <br>
---Save/OK  <br>
### Continue creating other layers/tables in the same geopackage  <br>
Browser panel -> Project home -> fieldwork -> Right click fieldwork.gkpg -> New Table ...  <br>
---Name  <br>
------// Layer containing your interpretations in areal extent (usually stratigraphic units)  <br>
------polygons  <br>
---Geometry type  <br>
------MultiPolygons  <br>
---Include Z dimension  <br>
------yes  <br>
---Include M Value  <br>
------yes  <br>
---EPSG  <br>
------// Worldwide system: Pseudo-Mercator / Ellipsoid Wold Geodetic System 1984 (WGS84), EPSG: 3857  <br>
      3857  <br>
---// Define de follwowing structure, case sensitive  <br>
---Add Field, all types are Text (string)  <br>
------name  <br>
------description  <br>
------color  <br>
---Save/OK  <br>
### Define a table with lithological types to be selected, separated by categories  <br>
// ---you can use a simple definition available in the supplementary file `lithology_value_relation.csv`  <br>
Layer -> Add Layer -> Add delimited text layer  <br>
---Open lithology_value_relation.csv in supplementary file  <br>
---File format  <br>
------CSV (comma separated values)  <br>
---First record has field names  <br>
------yes  <br>
---Geometry Definition  <br>
------No geometry (attribute table only)  <br>
---Add -> Close  <br>
**Drag and drop lithology_value_relation in the layers panel to fieldwork.gkpg in the Browser panel -> OK**  <br>
**Remove lithology_value_relation from the Layers panel**  <br>
  <br>
## Step 3: create online and offline maps, organize project  <br>
### Online Open Street Map  <br>
// Online map, add OSM standard plugin and map (Whole World)  <br>
Plugins -> Manage and Install Plugins -> QuickMapServices -> Install plugin  <br>
Web -> Quick Map Services -> OpenStreetMap -> OSM Standard  <br>
### Offline Spain topographic and geological maps  <br>
Zoom out and in to your interesting area  <br>
// For Spain you can install ArcGIS REST Servers for both geological and topographic maps  <br>
// ---See https://www.igme.es and https://centrodedescargas.cnig.es/CentroDescargas/btn  <br>
// ---Use the 1:50.000 GEODE geological map and 1:2.000-25.0000 BTN topographic map  <br>
// For efficiency I provide the current definition as two Layer Definition Files available  <br>
// ---in the `supplementary files` folder for your area in SE Spain  <br>
// ---1:50.000 GEODE map  <br>
Layer -> Add from Layer Definition File  <br>
---Select `GEODE 50K.qlr` -> Open  <br>
// 1:2.000-25.000 topographic map  <br>
Layer -> Add from Layer Definition File  <br>
---Select `BTN_Spain_topo.qlr` -> Open  <br>
### Create offline maps  <br>
// Offline map can be created for any of the online maps above (or their combination)   <br>
// ---by selecting/zooming in an area by using the Generate XYZ tiles (MBTiles) raster tool  <br>
// ---You must be online for the instructions below (data transfer from ArcGIS servers)  <br>
Processing -> Toolbox -> Search -> Generate XYZ tiles (MBTiles)  <br>
---Extent  <br>
------Either the current zoom (Draw from Map Canvas) of by defining a polygon  <br>
---Minimum zoom  <br>
------6  <br>
---Maximum zoom  <br>
------15 for geological maps, 16 for topographic maps  <br>
---Tile format  <br>
------JPG (smaller files)  <br>
---Output  <br>
------Save to file ...  <br>
---------Save to GEODE, BTN or OSM in the maps sub-folder  <br>
---Run  <br>
### Organize your project  <br>
// When you added the first layer QGIS has changed the projection system.  <br>
// Put it back to EPSG 3857  <br>
Project -> Properties  <br>
---CRS  <br>
---------3857 -> Select -> Apply  <br>
// Add all fieldwork.gkpg layers to the project by double-clicking the fieldwork.gkpg layers in the Browser panel  <br>
//---Note that you already have some of them in the Layers panel  <br>
// Organize by defining groups (Layers panel - Add group) and moving/adding layers to these groups  <br>
// Create the following structure  <br>
photos  <br>
lithology_value_relation  <br>
fieldwork (group)  <br>
---locations  <br>
---measurements  <br>
---lines  <br>
---polygons  <br>
maps (group)  <br>
---offline (sub-group)  <br>
------// Add your own  <br>
---online (sub-group)  <br>
------BTN_Spain_topo  <br>
------GEODE 50K  <br>
------OSM Standard  <br>
## Step 4: Linking the multiple photos in the photos layer with one location in the locations layer  <br>
Project -> Properties -> Relations -> Add relation  <br>
---Name---Attachment <br>
---Referenced Layer---locations <br>
---Referenced Field(s)---uuid <br>
---Referencing Layer---photos <br>
---Referencing Field(s)---photo_uuid <br>
---Id---attachments_relationship <br>
---Strength---Association  <br>
OK -> Save project  <br>
  <br>
## Step 5: Defining the properties of layers and every field in various layers.  <br>
// Double click on every layer/table  <br>
fieldwork (group)  <br>
---locations  <br>
------Symbiology  <br>
---------Rule based  <br>
------------// Below is just one definition for all points with a second phto symbol when points contain photos  <br>
------------// ---You can have different symbols based on what you want, for instance based on the Scope field.  <br>
------------// ---You can define each symbol by filtering in various fields (e.g., "Scope" = 'fieldwork')  <br>
------------// Press plus to add rules  <br>
------------Points (Simple marker, select the default circle)   <br>
---------------(no filter)  <br>
---------------Size 2.4  <br>
---------------Stroke width 0.6  <br>
---------------Fill color  <br>
------------------blue, 50% transparent  <br>
------------------function -> `with_variable('c',if("color" is not null and "color" != '', "color", @value),set_color_part(@c, 'alpha', 128))`  <br>
---------------Stroke color  <br>
------------------blue  <br>
------------------function -> `if("color" is not null and "color" != '', "color", @value)`  <br>
------------Photos (Simple marker, select the default square)<br>
---------------Filter, function -> `array_contains(aggregate('photos','array_agg',"photo_uuid"),"uuid")`  <br>
---------------Size 4  <br>
---------------Stroke width 0.6  <br>
---------------Fill color  <br>
------------------blue, 100% transparent  <br>
---------------Stroke color  <br>
------------------blue  <br>
------------------function -> `if("color" is not null and "color" != '', "color", @value)`  <br>
------------Symbol levels  <br>
---------------Points 1  <br>
---------------Photos 0  <br>
------Labels  <br>
---------// Bold 8 with a white buffer, next to the point, visible below 1:100.000 scale  <br>
---------Single Labels  <br>
---------Value  <br>
------------name  <br>
---------Text  <br>
------------Style  <br>
---------------bold  <br>
------------Size  <br>
---------------8  <br>
---------Buffer  <br>
------------Draw text buffer  <br>
---------------yes   <br>
---------Placement  <br>
------------Mode  <br>
---------------Around Point  <br>
---------Rendering  <br>
------------Scale dependent visibility: Yes  <br>
---------------1:100000  <br>
---------------0  <br>
      Attribute form, Type Drag and Drop Designer  <br>
---------Remove fid and uuid from Drag and Drop Designer, but set the following property for uuid  <br>
------------uuid  <br>
---------------Widget: hidden  <br>
---------------Default value:  <br>
------------------uuid()  <br>
---------Add new tab called 'Data'. Inside put the following fields:---  <br>
---------------name  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
------------description  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
------------color  <br>
---------------Editable: yes  <br>
---------------Widget: Value Map  <br>
------------------// You can make your own definition. A few colors already defined  <br>
------------------Load Data from CSV file -> supplementary file file `colors.csv`  <br>
---------------Default value  <br>
------------------// Default is blue, change as you wish  <br>
------------------function -> `'#377EB8'`  <br>
---------------When adding features: Reuse Last Entered Value  <br>
---------Add new tab called 'Rocks'. Inside put the following fields:  <br>
------------rock type  <br>
---------------Editable: yes  <br>
---------------Widget: Value Map  <br>
------------------Load Data from CSV file -> supplementary file file `rock type.csv`  <br>
---------------When adding features: Reuse Last Entered Value  <br>
------------rock  <br>
---------------Editable: yes  <br>
---------------Widget: Value Relation  <br>
------------------// few simple geological rock lithologies  <br>
------------------Layer: lithology_value_relation  <br>
------------------Key column: Value  <br>
------------------Value column: Description  <br>
---------------Order by  <br>
------------------Field: fid  <br>
---------------Filter expression  <br>
------------------function -> `"Category" = current_value('rock type')`  <br>
---------------When adding features: Reuse Last Entered Value  <br>
---------Add new tab called 'Photos'. Inside put the following fields:---  <br>
------------Attachment  <br>
---------Add new tab called 'Information'. Inside put the following fields:---  <br>
------------Team/Geologist  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------When adding features: Reuse Last Entered Value  <br>
------------timestamp  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// Takes the system date and time  <br>
------------------function -> `coalesce(format_date(now(),'yyyy-MM-dd @ HH:mm'),'N/A')`  <br>
------------latlong(WGS84)  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// Calculate the coordinates from the position of point in the map, update when moved  <br>
------------------function -> `coalesce(concat(round(y(transform($geometry,@layer_crs,'EPSG:4326')),6),',',round(x(transform($geometry,@layer_crs,'EPSG:4326')),6)),'N/A')`  <br>
---------------Apply default value on update: Yes  <br>
------------xy-UTM30(ED50)  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// Calculate the coordinates from the position of point in the map, update when moved  <br>
------------------function -> `coalesce(concat(round(x(transform($geometry,@layer_crs,'EPSG:23030')),2),',',round(y(transform($geometry,@layer_crs,'EPSG:23030')),2)),'N/A')`  <br>
---------------Apply default value on update: Yes  <br>
------------Altitude  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value  <br>
------------------// Calculate the Altitude form the internal GPS sensor, do NOT update when moved  <br>
------------------function ->  <br>
------------------CASE  <br>
                     WHEN @gnss_coordinate IS NULL THEN NULL  <br>
                     ELSE replace(format_number(z(@gnss_coordinate), 3),',','.')  <br>
                  END  <br>
------------Scope  <br>
---------------Widget: Value Map  <br>
------------------Load Data from CSV file -> supplementary file file `scope.csv`  <br>
---------------Default value:   <br>
-------------------> function `'fieldwork'`  <br>
---------------When adding features: Reuse Last Entered Value  <br>
------Display  <br>
---------Display   <br>
------------Display Name  <br>
------------function -> `COALESCE( "name", '<NULL>' )`  <br>
---------Sort Order  <br>
------------fid  <br>
   measurements  <br>
------// Because creating individual sysmbols is labour intensive, you may skip this entire section by directly <br>
------// ---loading the style of the entire layer in the file `measurements_style.qml` available in the supplementary files<br>
------Symbiology  <br>
---------// These symbols have to be defined manual. Symbols are custom defined by you  <br>
---------//---In all symbols the azimuth of dip has to point north (azimuth north) in their definition  <br>
---------//---You can also use the symbols available in the `symbols` sub-folder  <br>
---------// Insert the first two columns in the table below in the list  <br>
---------//---and double click the symbol when the line is defined  <br>
---------Categorized, Value: Type, add by pressing the plus symbol,   <br>
---------Symbol layer type: Simple symbol, and create your own symbols for: <br>
------------// plane-line, plane-line-sense require two symbols, one for the plane and one for the line <br>
------------// fault and shearzone require two symbols, one for the plane and one for the line with an arrow <br>
------------// ---press plus in the symbol selector to add one more symbol   <br>
------------plane---plane <br>
------------line---line <br>
------------plane-line---plane-line <br>
------------line-sense---line-sense <br>
------------plane-line-sense---plane-line-sense <br>
------------bedding---bedding <br>
------------foliation---foliation <br>
------------fault---fault <br>
------------shearzone---shearzone <br>
------------fault plane---fault plane <br>
------------fold---fold <br>
------------lineation---lineation <br>
------------stretching lineation---stretching lineation <br>
------------slickenlines---slickenlines <br>
------------fault gouge foliation---fault gouge foliation <br>
------------Riedel shear---Riedel shear <br>
---------// All symbols: Symbols are rotated based on theit type: planes with `Dip azimuth`, lines with `Trend` and sense with `Top to`  <br>
---------Rotation:  <br>
------------function -> `"Top to"`---  <br>
---------// All symbols:  <br>
---------Size of the longest  <br>
------------8  <br>
---------// You may want to make the sense of shear for faults with sense of shear smaller, like 6   <br>
---------// ---and vertically align it at the bottom of the symbol to start from the fault  <br>
------Labels  <br>
---------// Make all labes bold 8 with a white buffer, next to the point, visible below 1:100.000 scale  <br>
---------Rule-based Labeling  <br>
---------// Press plus to define two rules (planes or lines)  <br>
---------first rule  <br>
------------Filter  <br>
---------------function -> `COALESCE("Type", '') IN ('', 'bedding', 'fault', 'shearzone', 'foliation', 'fault plane', 'fault gouge foliation', 'Riedel shear', 'plane', 'plane-line', 'plane-line-sense')`  <br>
------------Value  <br>
---------------Dip  <br>
---------second rule  <br>
------------Filter  <br>
---------------function -> `COALESCE("Type", '') IN ('','line', 'line-sense', 'fold', 'lineation','stretching lineation', 'slickenlines')`  <br>
------------Value  <br>
---------------Plunge  <br>
---------// For both rules  <br>
---------Text  <br>
------------Style  <br>
---------------bold  <br>
------------Size  <br>
---------------8  <br>
---------Buffer  <br>
------------Draw text buffer  <br>
---------------yes   <br>
---------Placement  <br>
------------Mode  <br>
---------------Around Point  <br>
---------Rendering  <br>
------------Scale dependent visibility  <br>
---------------1:100000  <br>
---------------0  <br>
      Attribute form, Type Drag and Drop Designer  <br>
---------Remove fid from Drag and Drop Designer  <br>
---------Create a new tab called 'Data' by pressing the plus button  <br>
------------Label  <br>
---------------Data  <br>
------------Container type  <br>
---------------Tab  <br>
------------Number of columns  <br>
---------------1  <br>
---------// Inside put the following field (drag with your mouse)  <br>
------------Type  <br>
---------------Editable: yes  <br>
---------------Widget: Value Map  <br>
------------------Load Data from CSV file -> supplementary file file `type.csv`  <br>
---------------Constraints  <br>
------------------Not null  <br>
------------------Enforce not null constraint  <br>
---------------Generation  <br>
------------------Editable: yes  <br>
------------------Widget: Range  <br>
---------------------Editable  <br>
---------------------Minimum: 0  <br>
---------------------Maximum: 9  <br>
---------------------Step: 1  <br>
------------------Allow null<br>
---------------------Disabled<br>
---------Create 3 (three) rows as show/hide placeholders for the data.  <br>
------------Label  <br>
---------------<leave empty>  <br>
------------Container type  <br>
---------------Row  <br>
------------Within  <br>
---------------Data  <br>
-------------> press OK  <br>
------------First row  <br>
---------------Control visibility by expression  <br>
---------------function -> `COALESCE("Type", '') IN ('', 'plane', 'plane-line', 'plane-line-sense', 'bedding', 'fault', 'shearzone', 'foliation', 'fault plane', 'fault gouge foliation', 'Riedel shear')`  <br>
------------// Inside the first row put the following fields (drag with your mouse)  <br>
---------------Dip azimuth  <br>
------------------Editable: yes  <br>
------------------Widget: Range  <br>
---------------------Editable  <br>
---------------------Minimum: 0  <br>
---------------------Maximum: 360  <br>
---------------------Step: 1  <br>
------------------Allow null  <br>
---------------Dip  <br>
------------------Editable: yes  <br>
------------------Widget: Range  <br>
---------------------Editable  <br>
---------------------Minimum: 0  <br>
---------------------Maximum: 90  <br>
---------------------Step: 1  <br>
------------------Allow null  <br>
------------Second row  <br>
---------------Control visibility by expression  <br>
---------------function -> `COALESCE("Type", '') IN ('', 'line', 'plane-line', 'line-sense', 'plane-line-sense', 'fault','shearzone','fold', 'lineation','stretching lineation','slickenlines', 'plane with line')`  <br>
------------// Inside the second row put the following fields (drag with your mouse)  <br>
---------------Trend  <br>
------------------Editable: yes  <br>
------------------Widget: Range  <br>
---------------------Editable  <br>
---------------------Minimum: 0  <br>
---------------------Maximum: 360  <br>
---------------------Step: 1  <br>
------------------Allow null  <br>
---------------Plunge  <br>
------------------Editable: yes  <br>
------------------Widget: Range  <br>
---------------------Editable  <br>
---------------------Minimum: 0  <br>
---------------------Maximum: 90  <br>
---------------------Step: 1  <br>
------------------Allow null  <br>
------------Third row  <br>
---------------Control visibility by expression  <br>
---------------function -> `COALESCE("Type", '') IN ('line-sense','plane-line-sense','fault','shearzone','stretching lineation','slickenlines')`  <br>
------------// Inside the third row put the following field (drag with your mouse)  <br>
---------------Top to  <br>
------------------Editable: yes  <br>
------------------Widget: Range  <br>
---------------------Editable  <br>
---------------------Minimum: 0  <br>
---------------------Maximum: 360  <br>
---------------------Step: 1  <br>
------------------Allow null  <br>
---------Add new tab called 'Photo'. Inside put the following fields:---  <br>
------------// Just one photo possible in this layer  <br>
------------// ---Stores the photos full path and name relative to the project base   <br>
------------Attachment  <br>
---------------Widget: Text (string)  <br>
---------------Alias  <br>
------------------photo (only one)  <br>
---------------Editable: yes  <br>
---------------Widget: Attachment  <br>
---------------Store path as  <br>
------------------Relative to project path  <br>
---------------Storage mode  <br>
------------------File Paths  <br>
---------------Type  <br>
------------------Image  <br>
---------Add new tab called 'Information'. Inside put the following fields:---  <br>
------------Team/Geologist  <br>
---------------// Your name(s)  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Reuse Last Entered Value  <br>
------------timestamp  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// Takes the system date and time  <br>
------------------function -> `coalesce(format_date(now(),'yyyy-MM-dd @ HH:mm'),'N/A')`  <br>
------------latlong(WGS84)  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// Calculate the coordinates from the position of point in the map, update when moved  <br>
------------------function -> `coalesce(concat(round(y(transform($geometry,@layer_crs,'EPSG:4326')),6),',',round(x(transform($geometry,@layer_crs,'EPSG:4326')),6)),'N/A')`  <br>
---------------Apply default value on update  <br>
------------------Yes  <br>
------------xy-UTM30(ED50)  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// Calculate the coordinates from the position of point in the map, update when moved  <br>
------------------function -> `coalesce(concat(round(x(transform($geometry,@layer_crs,'EPSG:23030')),2),',',round(y(transform($geometry,@layer_crs,'EPSG:23030')),2)),'N/A')`  <br>
---------------Apply default value on update  <br>
------------------Yes  <br>
------------Altitude  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// Calculate the Altitude form the internal GPS sensor, do NOT update when moved  <br>
------------------function ->  <br>
------------------CASE  <br>
                     WHEN @gnss_coordinate IS NULL THEN NULL  <br>
                     ELSE replace(format_number(z(@gnss_coordinate), 3),',','.')  <br>
                  END  <br>
------------Scope  <br>
---------------Editable: no  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// The creator of this guide  <br>
------------------function -> `'© Utrecht University'`  <br>
---------------Apply default value on update  <br>
------------------Yes  <br>
------Display  <br>
---------Display   <br>
------------Display Name  <br>
---------------function ->---`COALESCE( "Type", '<NULL>' )`  <br>
------------Sort Order  <br>
---------------fid  <br>
------Qfield  <br>
---------Attachment settings  <br>
------------Attachment  <br>
---------------// Saves the photo files in the correct sub-folder with timestamp as name  <br>
---------------function -> `'photos/measurements_' || format_date(now(),'yyyyMMddhhmmsszzz') || '.{extension}'`  <br>
   photos  <br>
------Attribute form, Type Drag and Drop Designer  <br>
---------Remove fid and photo_uuid from Drag and Drop Designer  <br>
---------Add new tab called 'Photos'. Inside put the following fields:  <br>
------------photo  <br>
---------------// Stores the photos full path and name relative to the project base  <br>
---------------Editable: yes  <br>
---------------Widget: Attachment  <br>
---------------Store path as  <br>
------------------Relative to project path  <br>
---------------Storage mode  <br>
------------------File Paths  <br>
---------------Type  <br>
------------------Image  <br>
------------direction  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// Azimuth taken for the photo, taken from the internal compass  <br>
------------------function -> `if(@gnss_orientation != 'nan', format_number(@gnss_orientation, 1) || ' °', 'N/A')`  <br>
---------Add new tab called 'Information'. Inside put the following fields:  <br>
------------timestamp  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// Takes the system date and time  <br>
------------------function -> `coalesce(format_date(now(),'yyyy-MM-dd @ HH:mm'),'N/A')`  <br>
------------latlong(WGS84)  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// Takes the coordinates from the internal GPS.  <br>
------------------function ->  <br>
------------------CASE  <br>
                     WHEN @gnss_coordinate IS NULL THEN NULL  <br>
                     ELSE concat(replace(format_number(y(@gnss_coordinate), 6), ',', '.'),', ',replace(format_number(x(@gnss_coordinate), 6), ',', '.'))  <br>
                  END  <br>
------------altitude  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// Takes the altitude from the internal GPS  <br>
------------------function ->  <br>
------------------CASE  <br>
                     WHEN @gnss_coordinate IS NULL THEN NULL  <br>
                     ELSE replace(format_number(z(@gnss_coordinate), 3),',','.')  <br>
                  END  <br>
------------filename  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// The filename of the photo  <br>
------------------function -> `file_name("photo")`  <br>
---------------Apply default value on update  <br>
------------------Yes  <br>
------------Scope  <br>
---------------Editable: no  <br>
---------------Widget: Text Edit  <br>
---------------Default value:  <br>
------------------// The creator of this guide  <br>
------------------function -> `'© Utrecht University'`  <br>
---------------Apply default value on update  <br>
------------------Yes  <br>
------Qfield  <br>
---------Attachment settings  <br>
------------photo  <br>
---------------// Saves the photo files in the correct sub-folder with timestamp as name  <br>
---------------function -> `'photos/photos_' || format_date(now(),'yyyyMMddhhmmsszzz') || '.{extension}'`  <br>
---lines  <br>
------Symbiology  <br>
---------Categorized, Value: Type, add by pressing the plus symbol  <br>
------------// Make your own categories with symbols based on the `lines.csv` in the suplementary files  <br>
------------// ---Start with the example below (copy-aste further amd modify) and make sure that for   <br>
------------// ---all categories the color is taken from the color field. Make sure that all types are defined  <br>
------------Line  <br>
---------------Simple line  <br>
------------Stroke width  <br>
---------------1  <br>
------------Color  <br>
---------------// Take the color from the color field  <br>
---------------function -> `if("color" is not null and "color" != '', "color", @value)`  <br>
------Attribute form, Type Drag and Drop Designer  <br>
---------Remove fid from Drag and Drop Designer  <br>
---------Add new tab called 'Data'. Inside put the following fields:  <br>
------------type  <br>
---------------Editable: yes  <br>
---------------Widget: Value Map  <br>
------------------Load Data from CSV file -> supplementary file file `lines.csv`  <br>
---------------Constraints  <br>
------------------Not null  <br>
------------------Enforce not null constraint  <br>
------------description  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
------------color  <br>
---------------Editable: yes  <br>
---------------Widget: Color  <br>
---------------// Uses the system colors, in Qfield you get 5 colors  <br>
---------------Default value:   <br>
------------------function -> `'#e41a1c'`  <br>
---polygons  <br>
------Symbiology  <br>
---------Single Symbol  <br>
------------Fill  <br>
---------------Simple Fill  <br>
------------Stroke width  <br>
---------------1  <br>
------------// Stroke and (semitransparent) fill color are the same, defined by the field color  <br>
------------Fill Color  <br>
---------------function -> `set_color_part(if("color line" is not null and "color line" != '', "color line", @value),'alpha',77)`  <br>
------------Stroke Color  <br>
---------------function -> `if("color line" is not null and "color line" != '', "color line", @value)`  <br>
------Attribute form, Type Drag and Drop Designer  <br>
---------Remove fid from Drag and Drop Designer  <br>
---------Add new tab called 'Data'. Inside put the following fields:  <br>
------------name  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
------------description  <br>
---------------Editable: yes  <br>
---------------Widget: Text Edit  <br>
------------color   <br>
---------------Editable: yes  <br>
---------------Widget: Color  <br>
---------------// Uses the system colors, in Qfield you get 5 colors  <br>
---------------Default value:   <br>
------------------function -> `'#e41a1c'`  <br>
  <br>
## Step 6: Finalizing the project  <br>
// Hide photos and lithology_value_relation  <br>
Project -> Properties -> Data sources  <br>
---make photos and lithology_value_relation Private -> OK  <br>
Final Save your project, exit QGIS  <br>
  <br>
# Workflow in Qfield  <br>
// Copy the folder `UU_GEO_fieldwork` in the `Imported datasets` folder of the Qfield app on your mobile device.   <br>
// ---On IOS devices use the Files app to move the folder in the `Imported datasets` folder of the Qfield app.   <br>
// ---On Android devices Qfield has a system of copying/moving the folder.  <br>
// In Qfield settings make sure that Use native camera is enabled.   <br>
Qfield -> Settings -> Use native camera  <br>
---On  <br>
  <br>
## Start using and testing the correctness of your setup by inputting data.  <br>
// Compare to the solution of your assignment available in the folder `UU_GEO_fieldwork`  <br>
// ---Unzip file first and copy to your mobile device as above  <br>
  <br>
// At the end test and debug the project carefully!  <br>
  <br>
# Additional Plugins for QField and settings  <br>
// You can modify the plugins below by downloading on your computer and modyfying their QML JAVA programming  <br>
// Instalation on your mobile device in Qfield by copy-paste the links below in   <br>
Qfield -> Settings -> Manage plugins -> Install plugin from URL  <br>
<br>
## STRUCTURAL GEOLOGY CALCULATOR  <br>
// Contains:  <br>
// ---Tabs C, S, D, P, B - Geological compass and stereonet calculations with map measurements.  <br>
// ---Tabs 1-6: Rapid structural geology calculations needed in the field.  <br>
// Install via the Plugin Manager of QField, use the QRCode:  <br>
https://github.com/liviumatenco/Qfield-Structural-Geology-Calculator/ <br>
    <br>
## Changelog & Updates<br>
### Version 2.0:<br>
* **Dynamic Categories:** Replaced static characterisation of `Types` to a dynamic one<br>
* **Generations of structures:** Assignment of levels of the same type (i.e . generations) in a `Generation` field.<br>
* **Replaced external png symbols:** Internal QGIS/Qfield Simple symbols are now used.<br>
* **Support for the Qfield Structural Geology Calculator, v 2.0:** Dynamic assignment of the `Types` field. See https://github.com/liviumatenco/Qfield-Structural-Geology-Calculator.<br>
### Version 1.0: <br>
Initial release.<br>
