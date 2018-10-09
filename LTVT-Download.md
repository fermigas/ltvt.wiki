<div class="wiki" id="content_view" style="display: block;">[Downloads](Downloads.html)..  

* * *

# <a name="LTVT Program Download"></a>LTVT Program Download

_(latest version)_  

<div id="toc">

# Table of Contents

<div style="margin-left: 1em;">[LTVT Program Download](#LTVT Program Download)</div>

<div style="margin-left: 2em;">[Description](#LTVT Program Download-Description)</div>

<div style="margin-left: 2em;">[Development Version](#LTVT Program Download-Development Version)</div>

<div style="margin-left: 2em;">[Revision History](#LTVT Program Download-Revision History)</div>

<div style="margin-left: 2em;">[Upgrades](#LTVT Program Download-Upgrades)</div>

<div style="margin-left: 2em;">[Latest Release Files](#LTVT Program Download-Latest Release Files)</div>

<div style="margin-left: 3em;">[Newest](#LTVT Program Download-Latest Release Files-Newest)</div>

<div style="margin-left: 3em;">[Older](#LTVT Program Download-Latest Release Files-Older)</div>

<div style="margin-left: 3em;">["Full" Download](#LTVT Program Download-Latest Release Files-"Full" Download)</div>

<div style="margin-left: 2em;">[Source Code](#LTVT Program Download-Source Code)</div>

<div style="margin-left: 2em;">[Download Archive](#LTVT Program Download-Download Archive)</div>

<div style="margin-left: 2em;">[Special Versions](#LTVT Program Download-Special Versions)</div>

<div style="margin-left: 2em;">[Instruction Manuals](#LTVT Program Download-Instruction Manuals)</div>

<div style="margin-left: 2em;">[Additional Resources](#LTVT Program Download-Additional Resources)</div>

</div>

## <a name="LTVT Program Download-Description"></a>Description

LTVT is _not_ a "self-installing" program, yet it is an easy to install program. It consists of a number of separate components which the user is free to place in whatever folders they want on their computer system. The only files that need to be in the same folder are the current program executable and help file.  

Those who have not used LTVT before, and wish to download all the files required to create a simple, but functioning, installation of the current version in a single zipped folder can find them [here](LTVT%20Download.html#FullDownload). Although other configurations are possible, those unfamiliar with LTVT need only unzip this folder and double-click on the LTVT program icon. The basic program should run immediately, "out-of-the-box". The main problem that is encountered is with the [Help file](Help%20Menu.html). You will probably need to double-click on that icon separately and tell your PC security software that it is safe to open.  

To [update](LTVT%20Download#Upgrades) an existing installation, one needs only to scan the lists below, and replace the few files of interest that have been modified since your last download.  

_<span style="color: #ff0000;">Note: if you are interested in using LTVT primarily for generating digital simulations of the Moon's appearance at a particular date and time see these "How To" [download recommendations](Making%20DEM%20Simulations.html) for getting started.</span>_  

<a name="DevelopmentVersion"></a>  

## <a name="LTVT Program Download-Development Version"></a>Development Version

The development version builds on the most recent release (LTVT_v0_21_4.exe), correcting errors and adding new features. To run the development version, simply download this file and double-click on it instead of the current executable in your LTVT folder (the older executable can be deleted, but does not need to be). LTVT_v0_21_5x.exe adds, for each IAU-named dot, [a link](Additional%20Information%20about%20Nearest%20Dot.html) to the related IAU Gazetteer web page, and also a new [script-reading](LTVT%20scripts.html) capability that can be used to automate operations:  

*   [LTVT_v0_21_5x.exe](files/LTVT_v0_21_5x.exe) -- program executable for Windows PC's _(1240 KB; <span style="color: #ff0000;">rev. 18 Jul 2011</span>)_

(the "x" suffix indicates this a temporary test version which may be replaced by a new file of the same name as changes are made preceding the eventual release of the "official" LTVT_v0_21_5.exe). The 27 November 2010 adds a checkbox to the [DEM Options](DEM%20Options.html) which can be used to prevent the DEM sun angle mode from reverting to "Norm" when new geometries or textures are drawn. The 18 Jul 2011 version corrects a logic error in the previous (March 2011) version which in 3D DEM simulations suppressed the mouse readout of longitude, latitude and height information beyond the nominal geometric limb circle.  

_Note: those having problems with unwanted scroll bars appearing around the LTVT windows, see [LTVT Download -- Scrollbar Special](LTVT%20Download%20--%20Scrollbar%20Special.html)_  

For further details of corrections and innovations in the development version, see the end of the [Revision History](http://ltvt.wikispaces.com/file/view/LTVT_Revision_History.txt) file.  
<a name="RevisionHistory"></a>  

## <a name="LTVT Program Download-Revision History"></a>Revision History

The changes that the program has undergone, including those in the most recent development version, are detailed in the following text file:  

*   [LTVT_Revision_History.txt](files/LTVT_Revision_History.txt) _(88 KB; <span style="color: #ff0000;">rev. 18 Jul 2011</span>)_

Reading the last part of it will let you know if the latest version has any new features or corrections of interest.  

**Principal changes from v_0_21_3 to v_0_21_4** :  

1.  Incorporates a new feature requested by [Maurice Collins](http://moonscience.yolasite.com/) whereby constant sun angle DEM simulations can be drawn with the solar azimuth everywhere radially outward from the sub-observer point. This is accomplished by checking the "Const" radio button in the "Geometry" panel of the main window, and setting the "Azimuth" to 999 (for radial out) or -999 (for radial in).
2.  Corrects an error in which the Gamma Boost specified on the [DEM Options](DEM%20Options.html) page was being ignored. The modification of the data in the solar geometry input boxes, when switching in and out of the constant illumination mode, has also been modified.
3.  New lighting controls appear as a series of radio buttons under the Sub-solar point input boxes in the [Main Screen](Main%20Screen.html). They affect only [DEM simulations](Digital%20Topography.html). _High_ and _Low_ represent the effects of the finite size of the light source (Sun) as seen from the target planet. Selecting _High_ renders the simulated lights and shadows using the highest point visible on the solar limb. Selecting _Low_ renders them using the lowest point. _Const_ produces the artificial illumination described above that has at all points the same user specifiable sun angle (relative to the local horizontal) and azimuth (relative to the direction to the Moon's north pole).
4.  All previous versions of LTVT have produced "orthographic" views (that is, showing the target planet as viewed with "parallel rays" from an infinite distance). A new checkbox requesting a correction for the observer's finite viewing distance can be found on the [DEM Options](DEM%20Options.html) form. It affects _only_ 3D DEM renderings, and uses the calculated distance from the observer to the center of the target planet (hence a [Compute Geometry](Compute%20Geometry.html) operation is required before the simulation can be drawn).
5.  Includes a one line internal change to (hopefully) handle calibrated spacecraft images in which the original data is mirror-reversed compared to the normal lunar imaging expectations (as is the case with many of the rough mosaics produced by the [LROC WAC Previewer](http://ltvt.wikispaces.com/Utility+Programs#WAC_Viewer) utility program. Previously the mirroring code was ignored for spacecraft images.

[more...](Download%20Archive.html#More_revision_info)  
<a name="Upgrades"></a>  

## <a name="LTVT Program Download-Upgrades"></a>Upgrades

If you have an existing installation, upgrading LTVT to the latest release requires only replacing those files that have more recent revision dates. Typically this will consist of the program executable and help files. Less frequently the Named_Lunar_Features and TAI_Offset files may be updated to reflect changes in the source data. Any existing installation will do. Only the files provided here that are newer than the existing ones need to be replaced. Please also note that if a file (like LTVT.exe) has been revised multiple times you _do not_ need to download the intermediate versions -- the old ones are kept here for completeness, but you only need the latest one. If you find it is working to your satisfaction you can delete any older versions.  
<a name="LatestRelease"></a>  

## <a name="LTVT Program Download-Latest Release Files"></a>Latest Release Files

Placing the following files (listed here for convenience only in reverse chronological order) in a single folder on a Windows PC creates a small, but functional, implementation of LTVT:  
<a name="Newest"></a>  

### <a name="LTVT Program Download-Latest Release Files-Newest"></a>Newest

*   [Named_Lunar_Features.csv](files/Named_Lunar_Features.csv) -- LTVT [dot file](Dot%20Files.html) representing all lunar features named in the [IAU Planetary Gazetteer](http://the-moon.wikispaces.com/IAU%20Planetary%20Gazetteer) _(<span style="color: #ff0000;">rev. 18 Dec 2012</span> -- LOLA coordinates & new minor features)_  
    Note: in addition to listing all IAU-named features, this file "flags" certain somewhat arbitrarily-selected landmarks for display when the LTVT feature size threshold is set to -1\. You are free to open the file (with a text editor) and change the flagging to suit your own taste. For example, an alternative version flagging instead selected features whose names appear on the Sky and Telescope Field Map of the (nearside of the) Moon can be found in [dot files](dot%20files.html). The IAU feature names have been upgraded to include the information in the IAU "name origin" field, which can be displayed by LTVT_v0_21 and higher, but will be ignored by earlier versions of LTVT.
    *   On 4 June 2012, the IAU introduced new positions and diameters for the lunar features using the [LOLA coordinate system](http://astrogeology.usgs.gov/HotTopics/index.php?/archives/449-Coordinates-of-Named-Lunar-Features-Now-Available-in-LOLA-Reference-Frame.html), which are incorporated in the current file. The last version with the older and ULCN2005 coordinates has been archived as:
        *   [Named_Lunar_Features-ULCN2005.csv](files/Named_Lunar_Features-ULCN2005.csv)
    *   On 18 October 2010, the IAU introduced a [completely new](http://astrogeology.usgs.gov/HotTopics/index.php?/archives/411-Lunar-Coordinates-Now-Available-in-ULCN-2005.html) set of positions and diameters for the lunar features, which are incorporated in the current file. The last version with the old, and generally less accurate, coordinates has been archived as:
        *   [Named_Lunar_Features-pre_ULCN2005.csv](files/Named_Lunar_Features-pre_ULCN2005.csv)
*   [LTVT_v0_21_4.exe](files/LTVT_v0_21_4.exe) -- program executable for Windows PC's _(1229 KB; <span style="color: #ff0000;">rev. 8 Nov 2010</span> -- to incorporate the latest improvements you may wish to replace this with the most recent development version)_
*   _[LTVT_UserGuide.chm](files/LTVT_UserGuide.chm) -- compiled help file for v0_21_4 -- can be opened separately or from within program on any recent Windows PC_ (379 KB; <span style="color: #ff0000;">rev. 8 Nov 2010</span>)

### <a name="LTVT Program Download-Latest Release Files-Older"></a>Older

*   [Observatory_List.txt](files/Observatory_List.txt) -- (optional) an example list of observing sites for selection from the drop-down list on the main LTVT form -- you can add additional lines from within the program or with a text editor _(1 KB; rev. 25 Mar 2009)_
    *   _Note: a much more extensive Observatory List is available [here](Calibrated%20Full%20Disk%20Images.html#ObservingLocations)._
*   [TAI_Offset_Data.txt](files/TAI_Offset_Data.txt) -- a text file with tiny time offsets needed for precise reading of ephemeris file _(3 KB; rev. 18 Dec 2008 -- includes [new leap second](http://www.timeanddate.com/time/leapseconds.html) effective 1 Jan 2009)_
*   [land_shallow_topo_2048.jpg](files/land_shallow_topo_2048.jpg) -- sample [Earth texture](Earth%20texture.html) from NASA's [Visible Earth](http://visibleearth.nasa.gov/view_rec.php?id=2433) _(234 KB; 18 Oct 2008 -- added here 22 Nov 2008)_ -- this (or a similar file) is needed for drawing [Earth as seen from Moon](Earth%20Viewer.html)
*   [LTVT_ReadMe.txt](files/LTVT_ReadMe.txt) -- detailed installation directions _(7 KB; rev. 7 Jun 2008)_
*   [PhotoSessions.csv](files/PhotoSessions.csv) -- (optional) a sample listing of photo dates and times to demonstrate LTVT's ability to locate frames potentially showing a particular feature under a particular lighting. This list is for the plates in the [Consolidated Lunar Atlas](Consolidated%20Lunar%20Atlas.html) . Searching it requires downloading the JPL epehemeris for 1950-2000\. _(7 KB; rev. 1 Oct 2006)_
*   [lores.jpg](files/lores.jpg) -- a low-resolution shaded relief texture map of the Moon _(706 KB; rev. 23 Feb 2005)_
*   [unxp2000.405](files/unxp2000.405) -- a sample JPL ephemeris file covering the years 2000-2050 -- required for automatically determining viewing geometry _(4558 KB; rev. 7 Jun 1997)_

<a name="FullDownload"></a>  

### <a name="LTVT Program Download-Latest Release Files-&quot;Full&quot; Download"></a>"Full" Download

Should it prove more convenient, the entire preceding file set (with the older "Named_Lunar_Features.csv") can be downloaded as a single zipped package:  

*   [LTVT_v0_21_4_full_version.zip](files/LTVT_v0_21_4_full_version.zip) -- above files in zipped format _(<span style="color: #ff0000;">rev. 18 Dec 2012</span> -- includes latest versions of all files, including "stable" release + latest dot file)_

Note that this is a "full" download only in the sense that the folder contains a complete functioning installation of the latest version of the program. To run LTVT, simply unzip the folder and copy it to any desired location on your computer. The program itself is activated by double-clicking "LTVT_vNNN.exe" (where "NNN" is the current revision number). Adding [additional images and files](Supplemental%20Files.html) will greatly enhance the utility of the program. Also the current _Named Lunar Features_ dot file ([available above](http://ltvt.wikispaces.com/LTVT+Download#Newest)) differs from the one in the zip file by including recent IAU-mandated name changes.  

<a name="LatestSourceCode"></a>  

## <a name="LTVT Program Download-Source Code"></a>Source Code

LTVT is written in the Delphi 6 programming language (a Windows-oriented dialect of Pascal). The source files from which it was compiled are available here:  

*   [LTVT_Source_Code_v0_21_4.zip](files/LTVT_Source_Code_v0_21_4.zip) _(328 KB; <span style="color: #ff0000;">rev. 8 Nov 2010</span>)_

## <a name="LTVT Program Download-Download Archive"></a>Download Archive

[Archive](Download%20Archive.html) of past release files and source code  
<a name="SpecialVersions"></a>  

## <a name="LTVT Program Download-Special Versions"></a>Special Versions

*   [Special version](Special%20Version%20-%20Constant%20Illumination.html) of LTVT_v0_21_3.exe making it possible to generate DEM simulations with "constant" illumination.

## <a name="LTVT Program Download-Instruction Manuals"></a>Instruction Manuals

The most in depth directions for use of LTVT are currently in the built in [Help File](Help%20Menu.html) mentioned near the top of this page. For additional instruction see:  

*   George Tarsoudis' Greek language [PDF Manual](http://www.astrothraki.gr/images/stories/Diafora/PDF_Files/SolarSystem/Moon/07_egxeiridio_ltvt_tar.pdf) _(1.36Mb)_
*   Maurice Collins' [directions](http://moonscience.yolasite.com/resources/LTVT%20setup.pdf) (758 Kb) for making [DEM simulations](Digital%20Topography.html) combining LOLA topography with the Clementine "albedo" map.

## <a name="LTVT Program Download-Additional Resources"></a>Additional Resources

The LTVT experience can be greatly enhanced by downloading files of interest from the following pages:  

*   [Dot Files](Dot%20Files.html) -- supplementary files listing features and data points for display with LTVT
*   [Ephemeris Files](Ephemeris%20Files.html) -- directions for obtaining from JPL
*   [Texture Files](Texture%20Files.html) -- directions for obtaining from the USGS
*   [DEM Files](Digital%20Topography.html) -- digital elevation models
*   [Image Support Data](Image%20Support%20Data.html) -- sources of information on the date, time and locations from which various images suitable for display with LTVT were obtained
*   [Image Resources](Image%20Resources.html) -- sources of lunar images for display with LTVT including maps, satellite and Earth-based professional images, and amateur images; many with LTVT calibrations and lists of URL's for downloading copies of the images with known calibrations.
*   [Utility Programs](Utility%20Programs.html) -- supplementary programs for performing and automating a number of LTVT housekeeping chores, including image downloading.

* * *

This page has been edited 113 times. The last modification was made by <span class="membersnap">- [![JimMosher](files/external-39f6349cba31aa1be9c60f9a09377484.jpg)](http://www.wikispaces.com/user/view/JimMosher) [JimMosher](http://www.wikispaces.com/user/view/JimMosher)</span> on Dec 18, 2012 5:50 pm</div>