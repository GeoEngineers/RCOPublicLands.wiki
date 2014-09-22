# Setting up the Public Lands Map Tiles

## Introduction

The Washington Public Lands Application maps were designed using [Mapbox TileMill](https://www.mapbox.com/tilemill/).  The maps can be styled using Mapbox TileMill and hosted on MapBox or via hosting your own tile server.

## Prerequisites

* Mapbox TileMill is installed.  The easiest path is to use the installs provided on the [MapBox Website](https://www.mapbox.com/tilemill/).
* Mapbox Hosting Account.  You will need at least the Standard plan.

## Maps Referenced via the Application

There are several MapBox maps referenced via the application.  The SmartMine team had to separate each analysis layer in order to be able to support a more GIS layer table of contents control.

**Owner Category**

| Mapbox Project  |  Map ID   | Filter  | Thumbnail  |
|---|---|---|---|
| Washington Federal Lands  | eeheiser.14fv42t9  | PROVTYPE = 8  |   |
| Washington State Parks   | eeheiser.z4mwjyvi  | PROV1=605  |   |
| Washington DFW  |   | PROV1 = 641  |   |
| Washington DNR Aquatic  |   | (PROV1 = 640)  AND (AQUATIC = 1)  |   |
| Washington DNR Uplands  |   |   |   |
| Washington City/County  |   |   |   |
| Washington GLOBAL All Layers  |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |

##  Setting up the Map Projects

The Smartmine team created one Esri Shapefile from the Washington Public Lands Geodatabase.  The Shapefile references taxlot data developed by the team at the [University of Washington College of Forestry](http://www.ruraltech.org/gis/parcels/).  The MapBox TileMill Vector Data Source needs to be generated referencing this shapefile.  

* Download a copy of the data referenced by the mapping application here: [Public Lands Data](http://s3-us-west-2.amazonaws.com/rcopubliclandsdata/rco_publiclands_parcels_071514.zip).

To upload the 

## Public Lands Vector Map Tile Settings

**Zoom Levels:** 7 - 15

**Map Center:** -120.1135,47.4615,8

**Map Bounds:** -124.8871,45.5217,-116.8891,49.0378

**Map Scale Factor:** 1

**Map MetaTile Size:** 2