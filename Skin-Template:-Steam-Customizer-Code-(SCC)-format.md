# Introduction
Each skin has a file called `skin.scc` in the root of the folder.  
This file is an important link between visual representation and customization information.

# Format
Steam Customizer Code (SCC) is heavily based on [JSON](http://www.json.org/) data-interchange format.  
Such file consists of 6 core parts:

    {
      "version": <string>,
      "metadata": <object>,
      "variables": <object>,
      "groups": <object>,
      "views": <object>,
      "files": <object>
    }

### Version
Skin version number.  
Ideally this should be convertible into a number and should be updated in an increasing order.

### Metadata
Metadata object:

    {
      "skinBase": <string, required>,
      "folderName": <string, required>,
      "name": <string, required>,
      "author": <string, required>,
      "authorUrl": <string>,
      "skinURL": <string>,
      "description": <string>
    }

**skinBase** *Required*  
Name of the skin on which to base this skin on ("default" - base on Valve default Steam skin)

**folderName** *Required*  
Name of the generated skin folder name in .../Steam/skins/ folder

**name** *Required*  
Name of the skin, rendered in GUI

**author** *Required*  
Author name, used as extra metadata in manager

**authorUrl**  
Author site link, used as extra metadata in manager

**skinURL**  
Original skin site link, used as extra metadata in manager

**description**  
Description of the skin, used as extra metadata in manager

**color**  
Primary theme color of the skin in hexadecimal form with leading `0x`, used as extra metadata in manager

### Variables
Variables are the core of Steam Customizer templating.  
Read about the whole format [here.](./Schema:-Variables)

### Groups

### Views

### Files