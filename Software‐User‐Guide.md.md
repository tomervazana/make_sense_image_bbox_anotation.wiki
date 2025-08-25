# Software User Guide

### To start the docker container make-sense use the command:
```
docker start -ai make-sense
```
Note: The name should container should be `make-sense` by default, you can verify that with the command: `docker ps -a`

### Importing Images & Exporting Labels:
1. Click on the button `Get started` on the bottom right corner 
2. Drop the raw images into the box -> select `Object Detection` 
3. Click on the `+` button and write the names of the labels 
4. Change the project name
5. Draw rectangle 
6. Choose label on the top left corner
7. Repeat 5-7 for all the images
8. To save all the annotated labels: `Actions` (on the menu in the top left side) -> `Export Annotations` -> mark `A .zip file containing files in YOLO format` -> Click `Export`


### Importing Annotations:
1. Same as 1-4 in Importing Images
2. Create a `labels.txt` file where each row represent a class. for example if we have 1 class Dog the content of labels.txt should be:
```
Dog
```
`Actions` (on the menu in the top left side) -> `Import Annotations` -> mark `Multiple files in YOLO format along with labels names definition - labels.txt file.` -> Drop the folder with the labels and the file `labels.txt` from step 2 -> Click `Import`


### Tips & Tricks:
- Use keyboard shortcuts when scrolling through images. [Keyboard Shortcuts](https://skalskip.github.io/make-sense/shortcuts/)
- Use Ubuntu's accessibility for zoom and crosshair if it helps.
- Modify the mouse sensitivity.
- Export the annotations once in a while to save your current progress.