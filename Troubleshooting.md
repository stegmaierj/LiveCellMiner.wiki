# Some troubleshooting tips and questions are collected here
## Color Maps 
For generating custom colormaps RGB codes of desired colors are needed. HEX codes are shorter and some palettes are based on HEX codes only. Here a manual transformation from HEX to RGB code is needed before generating custom colormaps.
Two [colorblind](https://stackoverflow.com/questions/57153428/r-plot-color-combinations-that-are-colorblind-accessible) maps (with either 8- or 12-color palette) generated and can be added to the new version.

![alt text](https://i.imgur.com/wjlNUjk.png "8-color palette") 
![alt text](https://i.imgur.com/rKZKmoj.png "12-color palette")
## Single features
Distinct single features can be deleted by selecting it from “Single Features” dropdown and then calling from the menu “Edit -> Delete -> Selected Single Features”.

## Application-Specific Extension Not Found
In case you installed SciXMiner properly but do not see the LiveCellMiner toolbox appearing in the application-specific extensions, please double-check if you properly copied the sources to the right folder. More specifically: copy the contents of `https://github.com/stegmaierj/LiveCellMiner/Source` to your local SciXMiner folder in the upfolder `/Path/to/my/SciXMiner/application_specials/livecellminer/` . They should not be placed in a subfolder therein, but directly in the `livecellminer` folder. After ensuring this, restart SciXMiner and the toolbox should be available from the GUI. There are further details also mentioned in the following [issue](https://github.com/stegmaierj/LiveCellMiner/issues/1).


