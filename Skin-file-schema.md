# Introduction
Each skin has a file called `skin.json` in the root of the folder.
This file is an important link between visual representation and customization information.

# General format
The file is in JSON format and consists of 6 core parts:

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
      "author": <string>,
      "authorUrl": <string>,
      "skinURL": <string>,
      "description": <string>
    }

* skinBase
Name of the skin on which to base this skin on ("default" - base on Valve default Steam skin)