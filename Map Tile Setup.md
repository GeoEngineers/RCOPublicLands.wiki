# Setting up the Public Lands Map Tiles

## Introduction

The Washington Public Lands Application maps were designed using [Mapbox TileMill](https://www.mapbox.com/tilemill/).  The maps can be styled using Mapbox TileMill and hosted on MapBox or via hosting your own tile server.

All Mapbox tiles are hosted via RCO's Mapbox account

![](https://github.com/GeoEngineers/RCOPublicLands/blob/master/content/images/rcomapbox_tiles.png)

## Prerequisites

* Mapbox TileMill is installed.  The easiest path is to use the installs provided on the [MapBox Website](https://www.mapbox.com/tilemill/).
* Mapbox Hosting Account.  You will need at least the Standard plan.

## Maps Referenced via the Application

There are several MapBox maps referenced via the application.  The SmartMine team had to separate each analysis layer in order to be able to support a more GIS layer table of contents control.

**Owner Category**

| Mapbox Project  |  Map ID   | 
|---|---|
| Washington Federal Lands  | eeheiser.14fv42t9  
| Washington State Parks   | eeheiser.z4mwjyvi  
| Washington DFW  |   eeheiser.2meoecdi
| Washington DNR Aquatic  |   eeheiser.l1a1c3di
| Washington DNR Uplands  |   eeheiser.nzflayvi
| Washington City/County  |   eeheiser.ow1jdcxr
| Washington GLOBAL All Layers  | eeheiser.32g1fw29 

**Land Use Category**

| Mapbox Project  |  Map ID   | 
|---|---|
| Conservation  | eeheiser.5c73c8fr  
| Developed Recreation   | eeheiser.qae2ke29  
| Habitat and Passive Recreation  |   eeheiser.79t138fr
| Other  |   eeheiser.i2fkcsor
| Revenue Generating  |   eeheiser.zxsz6w29

**Acquisition Category**

| Mapbox Project  |  Map ID   | 
|---|---|
| DFW Acquisitions  | eeheiser.84c84cxr  
| DNR Acquisitions   | eeheiser.7d8wipb9  
| Parks Acquisitions  |   eeheiser.5d0zr529

##  Setting up the Map Projects

GeoEngineers created one Esri Shapefile from the Washington Public Lands Geodatabase.  The Shapefile references taxlot data developed by the team at the [University of Washington College of Forestry](http://www.ruraltech.org/gis/parcels/).  The MapBox TileMill Vector Data Source needs to be generated referencing this shapefile.  

* Download a copy of the data referenced by the mapping application here: [Public Lands Data](http://s3-us-west-2.amazonaws.com/rcopubliclandsdata/rco_publiclands_parcels_071514.zip).

All of the Mapbox CartoCSS projects are located under the `/tiles` directory of this repository.

## Public Lands Vector Map Tile Settings

All CartoCSS Maps were exported to .mbtiles using the following tile extent settings:

**Zoom Levels:** 7 - 15

**Map Center:** -120.1135,47.4615,8

**Map Bounds:** -124.8871,45.5217,-116.8891,49.0378

**Map Scale Factor:** 1

**Map MetaTile Size:** 2