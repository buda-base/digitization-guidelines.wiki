#### For color images:
* scan time j2k; 39s to scan and process; 61.97MB for archive + images
* scan time tiff no-compression; 33s to scan and process; 148MB for archive + images

#### For BW images:
* scan time j2k; 40s to scan and process; 61.2MB for archive + images
* scan time tiff no-compression; 25s to scan and process; 146.970MB for archive + images


| Folder name | Format                              |  Format                | Time taking(second) |  Time taking(second)         | No. of image | Total size |
|-------------|-------------------------------------|-----------------------|---------------------|------------|--------------|------------|
|             | Scan time                           | Convert to            | Scan                | Conversion |              |            |
|             |                                     |                       |                     |            |              |            |
| Source      | j2k, 24bit, 400dpi, jpeg2000        |                       | 26s                 |            | 10           | 60.3MB     |
| Archive     | Same as source                      |                       |                     |            | 10           | 60.3MB     |
| Image       |                                     | Color jpg(quality 20) |                     | 13s        | 10           | 1.94MB     |
|             |                                     | Tiff,BW,G4            |                     | 14s        | 10           | 982KB      |
|             |                                     |                       |                     |            |              |            |
| Source      | tiff, 24bit, 400dpi, no compression |                       | 23s                 |            | 10           | 241MB      |
| Archive     |                                     | tiff, zip             |                     | 7s         | 10           | 146MB      |
| Image       |                                     | Color jpg             |                     | 3s         | 10           | 2MB        |
|             |                                     | Tiff,BW,G4            |                     | 5s         | 10           | 970KB      |