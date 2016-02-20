# Introduction
Each skin has a file called `skin.json` in the root of the folder. This file is an important link between visual representation and customization information.
# General format
The file is in JSON format and consists of 6 core parts:

    {
      ["version": <string>](#version),
      "metadata": <object>,
      "variables": <object>,
      "groups": <object>,
      "views": <object>,
      "files": <object>
    }
## Version
Skin version number. Ideally this should be convertible into a number and should be updated in an increasing order.