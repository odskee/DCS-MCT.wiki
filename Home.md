# MCT

<br />

**20/08/2024 - I'm developing quicker than I can update the wiki; help docs are up-to-date within MCT itself.**
<br />
**06/07/2024 - This documentation has inaccuracies following the latest update.  This is currently being corrected.**



<br />

DCS Mission & Commander Toolbox is a stand-alone tool to design, build and share an aviation based MilSim mission. MCT attempts to skirt the fine line between the MilSim environment and it's real-world counterparts - great effort is made to use conventional terms, practices and approaches wherever possible while accommodating the many differences and limitations of the MilSim environments we use and the people we interact with. One of the primary incentives for building MCT is to provide the community with a more suitable and appropriate alternative to the often used messy and chaotic approach of spreadsheet UI's.

Some of the main features available in the current release of MCT are:
* Visual / Interactive Route Builder.
* Management and Control over Package and Package Asset structure.
* Kneeboard generation in PDF, PNG and / or JPG with the option to compress when exporting.
* Custom kneeboard templates based on HTML / CSS allowing custom kneeboard designs.
* Advanced Profile Management
* TacRes Analyser - Easily extract your flight time from a TacView recording
* Tools and Calculators - a growing number of tools useful for various Op Planning tasks.
* Auto-Coordinate Format Conversion - enter coordinates in any valid format for auto-conversion to the selected coordinate type.
* DCS Miz import - import Assets and Intel from a DCS .Miz file.
* Plenty more...

<br />

![Home View](https://github.com/odskee/DCS-MCT/blob/main/Images/HomeView.png)

<br />

**Get started with your first TacOp, check out [https://github.com/odskee/DCS-MCT/wiki/02.-TacPac-Builder](https://github.com/odskee/DCS-MCT/wiki/02.-TacPac-Builder)**.

<br /> <br />

## Requirements
The requirements for MCT should be pretty minimal, for the best experience you will need (for your platform of choice):

* Windows - .NET8 or higher & Windows 10.0.19043.0 (May 2021 Update)
* Android -  7.0 (API 24) or higher
* iOS - 14 or higher
* macOS - 11 or higher (using Mac Catalyst)

<br /> <br />

## Tools
MCT has a growing number of tools available, which you can find on the 'Tools' page...

<br />

![Tools Image](https://github.com/odskee/DCS-MCT/blob/main/Images/Tools.png)

### Waypoint Extraction
'Extract Waypoints From CF' and 'Extract Waypoints From Miz' will extract the waypoints for all found units, and place the results into your clipboard as CSV.  Simply past the results into any number of Sheets / Excel based applications.

<br />

### Calculators
<br />
Currently available is the conversion between Feet and Meters, in addition to Geo-Coordinate position calculation from a bearing (in Degrees) and Distance (in Meters).  You can either enter the Coordinate values manually, or by clicking locate button followed by clicking on the desired location on the pop-up map (See the section on Settings / Defaults to adjust the Coordinate type).
<br /> <br /> 

![Tools 3](https://github.com/odskee/DCS-MCT/blob/main/Images/Tools2.png)

<br /> <br /> 

<br />

## Settings

MCT settings are divided into a number of categories...

<br />

### General

* DCS Saved Games Location - MCT will use this to import various settings for user convenience.
* DCS Installation Location - MCT will use this to import various settings for user convenience.
* Auto-Update Modules - When enabled, each time MCT starts, it will attempt to discover any new DCS modules.
* Allow Unsafe HTML - When enabled, custom kneeboard templates may contain optional scripts (this can be dangerous if you do not trust the source).
* Enable Debug Options - Show additional debug options usually hidden in MCT.
* Max Recent TacOp - The maximum number of recently created TacOps to show on the navigation panel.
* Import DCS Module Names - Manually attempt to discover new modules in DCS.
* Create DCS Mission Files - Not Currently Implemented.
* Wipe Database - !!!

<br />

![Settings General](https://github.com/odskee/DCS-MCT/blob/main/Images/Settings_General.png)

<br /> <br /> <br />

### Units / Defaults

Allows you to set the default units MCT will use to display information - these settings are global, a change in any location applies application wide.

<br />

![Settings Units_Defaults](https://github.com/odskee/DCS-MCT/blob/main/Images/Settings_Defaults.png)

<br /> <br />

### Maps

You can add, edit and remove custom theatres from this section - for the purposes of DCS, coordinate calculation is computed from a known (usually centre) position based on an offset in meters.  When a new terrain is available, you can begin planning without requiring MCT to update by adding the map yourself.

To locate the centre position - open the terrain in DCS mission editor, ensure your coordinate type is set to "Metric" and locate the X:0, Y:0 position.  Zoom in to the maximum possible and place a marker on this point using Left Control + Y.  Copy the DCS computed coordinates from the pop-up into MCT.

<br />

![Settings Maps](https://github.com/odskee/DCS-MCT/blob/main/Images/Settings_Maps.png)