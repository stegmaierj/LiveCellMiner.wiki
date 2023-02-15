# Some troubleshooting tips and questions are collected here
## Color Maps 
For generating custom colormaps RGB codes of desired colors are needed. HEX codes are shorter and some palettes are based on HEX codes only. Here a manual transformation from HEX to RGB code is needed before generating custom colormaps.
Two [colorblind](https://stackoverflow.com/questions/57153428/r-plot-color-combinations-that-are-colorblind-accessible) maps (with either 8- or 12-color palette) generated and can be added to the new version.

![alt text](https://i.imgur.com/wjlNUjk.png "8-color palette") 
![alt text](https://i.imgur.com/rKZKmoj.png "12-color palette")
## Single features
Distinct single features can be deleted by selecting it from “Single Features” dropdown and then calling from the menu “Edit -> Delete -> Selected Single Features”.

## LiveCellMiner -> Align -> Randomly Select Cells
After using the randomly selected cells to manual correct in the GUI, select again all data points before training the classifier (?).

## LiveCellMiner -> Show -> Synchronization GUI
Difference between red and blue highlighted cells. What is the outcome for the classifier?

## Add GeneSymbol Output Variable
Is it possible to add a new output variable containing the Genesymbol to which the different oligos are targeted? This would make it easier to group distinct oligos in some experiments under the same Genesymbol without generating a new text file.
```
Position   OligoID GeneSymbol
0001	Oligo1	GeneA
0002	Oligo2	GeneA
0003	Oligo3	GeneA
```

