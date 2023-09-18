## Description

Reaper is a complete digital audio production application.<br>
You can use Reaper 60 days for free to evaluate it's features.

We can use Reaper to set exact timestamps on the timeline and extract the markers to a csv-file.

## Prerequisites

It is important to change some settings to our needs.

### Frame Rate

1. At the top menu click on **File** 
1. Open the **Project settings**
1. Navigate to **Video**
1. Set the **Frame rate** to **24**

### Time Units

1. At the top menu click on **View**
1. Hover over **Time unit for ruler** to expand the submenu
1. Select **Hours:Minutes:Seconds:Frames**

## Edit

### Import Audio files

To import audio file, simply drag and drop them into reaper.

### Set Markers

To set markers, you can hit the 'm'-key on your keyboard.<br>
This is possible while the audio track plays and if it's paused.

I suggest to set markers only when the track is paused so you can be more precise.

### Manage and export Markers

1. At the top menu click on **View**
1. Open **Region/Marker manager**
1. Edit the markers to your needs
1. **Right-click** with your mouse somewhere in the **Region/Marker manager** window
1. Click on **Export regions/markers**
1. Select a filepath and a filename for your csv-export

You can now use this csv-file to import it with the lasergraph-timecode-importer.

#### Notes
* It is not possible to export only selected markers


