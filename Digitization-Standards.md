
BDRC only accepts images meeting the following requirements ([real-life examples](https://github.com/buda-base/digitization-guidelines/wiki/Image-standards/_edit#real-life-examples)):

## Standard Work Folder

📂 **AB0001** *- work folder named with the current text's Accession Number*
</br>
* 📂 [archive](https://github.com/buda-base/digitization-guidelines/wiki/Image-standards/_edit#standard-archive-images)
* 📂 [images](https://github.com/buda-base/digitization-guidelines/wiki/Image-standards/_edit#standard-web-images)
* 📂 [sources](https://github.com/buda-base/digitization-guidelines/wiki/Image-standards/_edit#standard-source-files) *- (optional)*
* 📄 [metadata.xlsx](https://github.com/buda-base/digitization-guidelines/wiki/Image-standards/_edit#standard-metadata-file)

<details><summary><i>read more </i></summary><blockquote>

The images of a work are presented in 3 folders: 

1. `archive` - the archival images
1. `image` - the web images
1. `source` - the original files if available

If other folders are presents, they're also stored in our archives but are not ignored by our processing pipeline.

The web images are the images that will appear on the website and should be derivable from the archival images automatically.

</details></blockquote>


## **Standard Archive Images**
📂 **archive** - large size images for long term archival
  * 📂 **01** - volume 1 folder. One folder per volume
     * 🖼 **0001.tif** - Tiff, RGB, 24, 400dpi, Zip compression for **scanned images**
     * 🖼 **0002.tif** - Tiff, RGB, 24, 400dpi, LZW compression for **camera images**
     * 🖼 **0003.tif** - Tiff, Grayscale, 24, 400dpi, Zip compression for **microfilm images**
     * 🖼 **...**
  * 📂 **02** - volume 2 folder
  * 📂 **03** - ...


Features|Standards|
--------|---------|
File format | TIFF
Resolution | 400dpi or bigger for special editions
bit depth | 24bit
Color space | RGB for scanner and camera, Grayscale for microfilms
Compression | Zip for scanner and microfilms, LZW for camera
Pixel dimensions | Consistent width


<details><summary><i>read more</i></summary><blockquote>
We should document the following options:

* definition of special artefact: 
   1. 600dpi is recommended specially beautiful manuscript or editions (xylo or modern)
* images should be encoded as grayscale in the following two cases:
   1. when the original is grayscale (ex: scan of a microfilm that is in grayscale, or scan of a xerox reproduction)
   1. scan of an unillustrated page of an unremarkable modern edition printed in black ink 

| Feature | Standard | 
| ------------ | ------------- | 
| File format |TIFF with the following compression in order of preference:<ul><li>Zip(most compressed, different from LZW)</li><li>LZW (except in 16 bit case, as this makes the files larger than uncompressed ones)</li><li>no compression</li></ul> </li></ul>|
| Resolution indication|<ul><li>400 dpi of the original artefact</li><li>600 dpi of the original artefact for remarkable ones</li></ul>               |
| Bit depth | <ul><li>8 bit/canal (24 bit total) in the general case</li><li>16 bit/canal (48 bit total for color images) for remarkable artefacts</li></ul>
| Color space | For color images:<ul><li>sRGB in the general case</li><li>Adobe RGB or ProRGB for remarkable artefacts</li></ul> For greyscale:<ul><li>Grey Gamma 2.2 </li></ul>                    
| Pixel dimensions| consistent width |
| Processing that should be applied at this stage | <ul><li>file naming (see tutorial)</li><li>rotating</li><li>(no resizing)</li><li>tiff compression (see tutorial)</li><li>make complete exif metadata (see tutorial)<ul><li> for images from camera:</li><li>cropping (see tutorial)</li><li>color correction (see tutorial)</li><li>lens correction (see tutorial)</li><li>include actual dpi in the metadata (see tutorial)
</li></ul> </li></ul>
</blockquote></details>


## **Standard Web Images**

📂 **images** - small size images for the website
  * 📂 **01** - volume 1 folder, one folder per volume
     * 🖼 **0001.jpg** - JPEG progressive for [color content]()
     * 🖼 **0002.tif** - TIFF G4 for [black and white content]()
     * 🖼 **0003.tif** - ??? for [grey content]()
     * 🖼 **...**
  * 📂 **02** - volume 2 folder
  * 📂 **03** - ...


#### A. Color images
Features|Standards|
--------|---------|
File format | Progressive JPEG
Resolution indication | 400dpi
bit depth | 24bit
Color space | RGB
Compression | 60
File size | Less than 400KB
Pixel dimensions | Consistent width
[Resizing](https://github.com/buda-base/digitization-guidelines/wiki/Image-resizing-ratio) | According to scan-time Shad

#### B. Black and White
Features|Standards|
--------|---------|
File format | TIFF
Resolution indication | 400dpi
bit depth | binary
Color space | BW
Compression | G4
File size | Less than 100KB
Pixel dimensions | Consistent width
[Resizing](https://github.com/buda-base/digitization-guidelines/wiki/Image-resizing-ratio) | According to scan-time Shad

#### C. Grayscale
Features|Standards|
--------|---------|
File format | JPEG Grayscale 
Resolution indication | 400dpi
bit depth | 8
Color space | RGB
Compression | JPEG Progressive
File size | Less than 400KB
Pixel dimensions | Consistent width
[Resizing](https://github.com/buda-base/digitization-guidelines/wiki/Image-resizing-ratio) | According to scan-time Shad


<details><summary>read more</summary><blockquote>
Images should be encoded as:

* grayscale when the original is grayscale (ex: scan of a microfilm that is in grayscale, or scan of a xerox reproduction)
* grayscale for a non-illustrated page of a remarkable modern edition printed in black ink
* binary (black and white) for a non-illustrated page of an unremarkable modern edition printed in black ink 


| Feature | Standard | 
| ------------ | ------------- | 
| File format | <ul><li>JPEG for color and grayscale images</li><li>TIFF G4 compression for binary images</li></ul> 
| Color Profile | <ul><li>sRGB (color)/Grey Gamma 2.2</li></ul>
| File size | Color images: <ul><li>smaller than 900 KB for remarkable or difficult to read artefacts</li><li>smaller than 600 KB otherwise</li></ul> grayscale:<ul><li>smaller than 400 KB for remarkable or difficult to read artefacts</li><li>smaller than 200 KB otherwise</li></ul>Binary (black and white):<ul><li>smaller than 100 KB</li></ul>|
| Processing that should be applied at this stage | <ul><li>jpeg encoding and optimization (see tutorial)</li><li>tiff G4 encoding (see tutorial)</li><li>resizing, with dpi conservation (see tutorial)</li></ul> </li></ul></li> 
</blockquote></details>

## Standard Source Files

📂 **sources** - original files as received, not needed for Tiff no compression
  * 📂 **01** - volume 1 folder, one folder per volume
     * 🖼 **0001.pdf** - one pdf per volume
  * 📂 **02**
     * 🖼 **0001.png** - files as received
     * 🖼 **0002.gif**
     * 🖼 **0003.bmp**
     * 🖼 **...**
  * 📂 **03** - volume 2 folder
     * 🖼 **0002.tif** - multiple page TIFF, one file per volume
  * 📂 **04** - ...


Features|Standards|
--------|---------|
File format | as received, no processing
Resolution indication | as received, no processing
bit depth | as received, no processing
Color space | as received, no processing
Compression | as received, no processing
File size | as received, no processing

<details><summary><i>read more </i></summary><blockquote>

The source images should come as they are originally, organized by volume (one per folder) if relevant. Original files should undergo no processing, except in the case of RAW images that should be converted to TIFF with:
* compression by order of preference: zip, lzw (only for 8-bit cases, please do not use lzw for 16 bit), no compression
* 16bit /canal ???
* sRGB color space, or Adobe RGB or ProRGB for remarkable artefacts ???

</details></blockquote>

## Standard Metadata File

* 📄 metadata.xlsx


Features|Standards|
--------|---------|
Source | as received, no processing
... | explanation
... | explanation
... | explanation
... | explanation
... | explanation
... | explanation


<details><summary><i>read more </i></summary><blockquote>

The source images should come as they are originally, organized by volume (one per folder) if relevant. Original files should undergo no processing, except in the case of RAW images that should be converted to TIFF with:
* compression by order of preference: zip, lzw (only for 8-bit cases, please do not use lzw for 16 bit), no compression
* 16bit /canal
* sRGB color space, or Adobe RGB or ProRGB for remarkable artefacts

</details></blockquote>

## Real-life Examples
### A special manuscript, Camera, འཕགས་པ་ཤེས་རབ་ཀྱི་ཕ་རོལ་དུ་ཕྱིན་པ་བརྒྱད་སྟོང་པ། (full color)

<details><summary> 📂 W3CN7810 </summary><blockquote>
<details><summary> 📂 archive </summary><blockquote>
<details><summary> 📂 01 </summary><blockquote>

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/archive/0001.png" height="23" width="85"> 0001.tif - TIFF, RGB, Zip compression, 2121x484, 1.66MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/archive/0002.png" height="23" width="85"> 0002.tif - TIFF, RGB, Zip compression, 2121x484, 2.08MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/archive/0003.png" height="23" width="85"> 0003.tif - TIFF, RGB, Zip compression, 2166x518, 2.53MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/archive/0004.png" height="23" width="85"> 0004.tif - TIFF, RGB, Zip compression, 2166x518, 2.53MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/archive/0005.png" height="23" width="85"> 0005.tif - TIFF, RGB, Zip compression, 2202x533, 2.59MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/archive/0006.png" height="23" width="85"> 0006.tif - TIFF, RGB, Zip compression, 2202x533, 2.57MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/archive/0007.png" height="23" width="85"> 0007.tif - TIFF, RGB, Zip compression, 2098x495, 2.28MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/archive/0008.png" height="23" width="85"> 0008.tif - TIFF, RGB, Zip compression, 2055x495, 2.29MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/archive/0009.png" height="23" width="85"> 0009.tif - TIFF, RGB, Zip compression, 2155x522, 2.47MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/archive/0010.png" height="23" width="85"> 0010.tif - TIFF, RGB, Zip compression, 2088x497, 2.22MB

</blockquote></details></blockquote></details>
<details><summary> 📂 image </summary><blockquote>
<details><summary> 📂 01 </summary><blockquote>

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/images/0001.png" height="23" width="85"> 0001.jpg - progressive JPEG, RGB, quality 60, 2121x484, 66.94KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/images/0002.png" height="23" width="85"> 0002.jpg - progressive JPEG, RGB, quality 60, 2121x484, 103.33KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/images/0003.png" height="23" width="85"> 0003.jpg - progressive JPEG, RGB, quality 60, 2166x518, 107.68KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/images/0004.png" height="23" width="85"> 0004.jpg - progressive JPEG, RGB, quality 60, 2166x518, 121.32KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/images/0005.png" height="23" width="85"> 0005.jpg - progressive JPEG, RGB, quality 60, 2202x533, 118.49KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/images/0006.png" height="23" width="85"> 0006.jpg - progressive JPEG, RGB, quality 60, 2202x533, 124.89KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/images/0007.png" height="23" width="85"> 0007.jpg - progressive JPEG, RGB, quality 60, 2098x495, 111.26KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/images/0008.png" height="23" width="85"> 0008.jpg - progressive JPEG, RGB, quality 60, 2055x495, 112.71KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/images/0009.png" height="23" width="85"> 0009.jpg - progressive JPEG, RGB, quality 60, 2155x522, 120.97KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/images/0010.png" height="23" width="85"> 0010.jpg - progressive JPEG, RGB, quality 60, 2088x497, 115.89KB

</blockquote></details></blockquote></details>
<details><summary> 📂 source </summary><blockquote>
<details><summary> 📂 01 </summary><blockquote>
</br>
<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/source/0001.png" height="23" width="85"> 0001.jpg - JPEG, RGB, quality 60, 2121x484, 69.08KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/source/0002.png" height="23" width="85"> 0002.jpg - JPEG, RGB, quality 60, 2121x484, 105.70KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/source/0003.png" height="23" width="85"> 0003.jpg - JPEG, RGB, quality 60, 2166x518, 109.60KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/source/0004.png" height="23" width="85"> 0004.jpg - JPEG, RGB, quality 60, 2166x518, 123.40KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/source/0005.png" height="23" width="85"> 0005.jpg - JPEG, RGB, quality 60, 2202x533, 120.54KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/source/0006.png" height="23" width="85"> 0006.jpg - JPEG, RGB, quality 60, 2202x533, 126.24KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/source/0007.png" height="23" width="85"> 0007.jpg - JPEG, RGB, quality 60, 2098x495, 113.21KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/source/0008.png" height="23" width="85"> 0008.jpg - JPEG, RGB, quality 60, 2055x495, 114.64KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/source/0009.png" height="23" width="85"> 0009.jpg - JPEG, RGB, quality 60, 2155x522, 122.85KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/camera/W3CN8197/source/0010.png" height="23" width="85"> 0010.jpg - JPEG, RGB, quality 60, 2088x497, 115.85KB

</blockquote></details></blockquote></details>

<details><summary> 📄 W3CN7810.xlsx - “Bibliographic Info Sheet” in Excel format </summary><blockquote>
</blockquote></details>
</blockquote></details></blockquote></details></blockquote></details></blockquote></details></blockquote></details></blockquote></details>

### A special manuscript, Scan, རྙིང་མའི་རྒྱུད་འབུམ། པོད་གཉིས་པ། (full color)

<details><summary> 📂 W3CN8197 </summary><blockquote>
<details><summary> 📂 archive </summary><blockquote>
<details><summary> 📂 01 </summary><blockquote>

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/archive/0001.png" height="23" width="85"> 0001.tif - TIFF, RGB, Zip compression, 1116x236, 301.19KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/archive/0002.png" height="23" width="85"> 0002.tif - TIFF, RGB, Zip compression, 1114x237, 418.51KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/archive/0003.png" height="23" width="85"> 0003.tif - TIFF, RGB, Zip compression, 1115x236, 356.68KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/archive/0004.png" height="23" width="85"> 0004.tif - TIFF, RGB, Zip compression, 1114x236, 400.51KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/archive/0005.png" height="23" width="85"> 0005.tif - TIFF, RGB, Zip compression, 1115x236, 370.37KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/archive/0006.png" height="23" width="85"> 0006.tif - TIFF, RGB, Zip compression, 1114x236, 358.30KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/archive/0007.png" height="23" width="85"> 0007.tif - TIFF, RGB, Zip compression, 1116x236, 358.69KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/archive/0008.png" height="23" width="85"> 0008.tif - TIFF, RGB, Zip compression, 1115x236, 361.09KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/archive/0009.png" height="23" width="85"> 0009.tif - TIFF, RGB, Zip compression, 1114x236, 361.09KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/archive/0010.png" height="23" width="85"> 0010.tif - TIFF, RGB, Zip compression, 1115x236, 368.77KB

</blockquote></details></blockquote></details>
<details><summary> 📂 image </summary><blockquote>
<details><summary> 📂 01 </summary><blockquote>

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/images/0001.png" height="23" width="85"> 0001.jpg - progressive JPEG, RGB, quality 60, 2790x590, 78.85KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/images/0002.png" height="23" width="85"> 0002.jpg - progressive JPEG, RGB, quality 60, 2785x592, 120.06KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/images/0003.png" height="23" width="85"> 0003.jpg - progressive JPEG, RGB, quality 60, 2785x589, 119.39KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/images/0004.png" height="23" width="85"> 0004.jpg - progressive JPEG, RGB, quality 60, 2788x589, 120.63KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/images/0005.png" height="23" width="85"> 0005.jpg - progressive JPEG, RGB, quality 60, 2788x589, 114.38KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/images/0006.png" height="23" width="85"> 0006.jpg - progressive JPEG, RGB, quality 60, 2784x589, 111.24KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/images/0007.png" height="23" width="85"> 0007.jpg - progressive JPEG, RGB, quality 60, 2789x589, 112.81KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/images/0008.png" height="23" width="85"> 0008.jpg - progressive JPEG, RGB, quality 60, 2786x589, 115.11KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/images/0009.png" height="23" width="85"> 0009.jpg - progressive JPEG, RGB, quality 60, 2792x589, 109.86KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20special%20manuscript%20images/scan/W3CN7810/images/0010.png" height="23" width="85"> 0010.jpg - progressive JPEG, RGB, quality 60, 2788x589, 111.47KB

</blockquote></details></blockquote></details>

<details><summary> 📄 W3CN8197.xlsx - “Bibliographic Info Sheet” in Excel format </summary><blockquote>
</blockquote></details>
</blockquote></details></blockquote></details></blockquote></details></blockquote></details></blockquote></details></blockquote></details>

### Modern Pecha format publication, Scan, གླེགས་བམ་རིན་པོ་ཆེ་དགོས་འདོད་ཀུན་འབྱུང་ཞེས་བ་བཞུགས་སོ། (full color)

<details><summary> 📂 W3CN4044 </summary><blockquote>
<details><summary> 📂 archive </summary><blockquote>
<details><summary> 📂 01 </summary><blockquote>

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/archive/0001.png" height="23" width="85"> 0001.tif - TIFF, RGB, Zip compression, 3490x828, 4.18MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/archive/0002.png" height="23" width="85"> 0002.tif - TIFF, RGB, Zip compression, 6229x1054, 6.75MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/archive/0003.png" height="23" width="85"> 0003.tif - TIFF, RGB, Zip compression, 6229x1052, 3.27MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/archive/0004.png" height="23" width="85"> 0004.tif - TIFF, RGB, Zip compression, 6229x1052, 5.14MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/archive/0005.png" height="23" width="85"> 0005.tif - TIFF, RGB, Zip compression, 6229x1053, 5.11MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/archive/0006.png" height="23" width="85"> 0006.tif - TIFF, RGB, Zip compression, 6229x1054, 5.79MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/archive/0007.png" height="23" width="85"> 0007.tif - TIFF, RGB, Zip compression, 6229x1060, 7.47MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/archive/0008.png" height="23" width="85"> 0008.tif - TIFF, RGB, Zip compression, 6229x1060, 7.70MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/archive/0009.png" height="23" width="85"> 0009.tif - TIFF, RGB, Zip compression, 6229x1058, 6.92MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/archive/0010.png" height="23" width="85"> 0010.tif - TIFF, RGB, Zip compression, 6229x1060, 7.33MB

</blockquote></details></blockquote></details>
<details><summary> 📂 image </summary><blockquote>
<details><summary> 📂 01 </summary><blockquote>

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/images/0001.png" height="23" width="85"> 0001.jpg - progressive JPEG, RGB, quality 80, 3115x527, 131.07KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/images/0002.png" height="23" width="85"> 0002.jpg - progressive JPEG, RGB, quality 80, 3115x527, 6.88KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/images/0003.png" height="23" width="85"> 0003.jpg - progressive JPEG, RGB, quality 80, 3115x526, 117.89KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/images/0004.png" height="23" width="85"> 0004.jpg - progressive JPEG, RGB, quality 80, 3115x526, 178.13KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/images/0005.png" height="23" width="85"> 0005.jpg - progressive JPEG, RGB, quality 80, 3115x527, 176.96KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/images/0006.png" height="23" width="85"> 0006.jpg - progressive JPEG, RGB, quality 80, 3115x527, 206.94KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/images/0007.png" height="23" width="85"> 0007.jpg - progressive JPEG, RGB, quality 80, 3115x530, 233.22KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/images/0008.png" height="23" width="85"> 0008.jpg - progressive JPEG, RGB, quality 80, 3115x530, 239.60KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/images/0009.png" height="23" width="85"> 0009.jpg - progressive JPEG, RGB, quality 80, 3115x529, 224.22KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/Color/W3CN4044/images/0010.png" height="23" width="85"> 0010.jpg - progressive JPEG, RGB, quality 80, 3115x530, 232.56KB

</blockquote></details></blockquote></details>

<details><summary> 📄 W3CN4044.xlsx - “Bibliographic Info Sheet” in Excel format </summary><blockquote>
</blockquote></details>
</blockquote></details></blockquote></details></blockquote></details></blockquote></details></blockquote></details></blockquote></details>

### Modern Pecha format publication, Scan, དཔལ་འབྲི་གུང་བཀའ་བརྒྱུད་ཀྱི་ཞལ་འདོད་གཅེས་བཏུས་བཞུགས་སོ། (Black and White)

<details><summary> 📂 W3CN4363 </summary><blockquote>
<details><summary> 📂 archive </summary><blockquote>
<details><summary> 📂 01 </summary><blockquote>

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/archive/0001.png" height="23" width="85"> 0001.tif - TIFF, RGB, Zip compression, 6229x1054, 4.18MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/archive/0002.png" height="23" width="85"> 0002.tif - TIFF, RGB, Zip compression, 6229x1054, 6.75MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/archive/0003.png" height="23" width="85"> 0003.tif - TIFF, RGB, Zip compression, 6229x1052, 3.27MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/archive/0004.png" height="23" width="85"> 0004.tif - TIFF, RGB, Zip compression, 6229x1052, 5.14MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/archive/0005.png" height="23" width="85"> 0005.tif - TIFF, RGB, Zip compression, 6229x1053, 5.11MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/archive/0006.png" height="23" width="85"> 0006.tif - TIFF, RGB, Zip compression, 6229x1054, 5.79MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/archive/0007.png" height="23" width="85"> 0007.tif - TIFF, RGB, Zip compression, 6229x1060, 7.47MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/archive/0008.png" height="23" width="85"> 0008.tif - TIFF, RGB, Zip compression, 6229x1060, 7.70MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/archive/0009.png" height="23" width="85"> 0009.tif - TIFF, RGB, Zip compression, 6229x1058, 6.92MB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/archive/0010.png" height="23" width="85"> 0010.tif - TIFF, RGB, Zip compression, 6229x1060, 7.33MB

</blockquote></details></blockquote></details>
<details><summary> 📂 image </summary><blockquote>
<details><summary> 📂 01 </summary><blockquote>

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/images/0001.png" height="23" width="85"> 0001.jpg - progressive JPEG, RGB, quality 80, 3115x527, 131.07KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/images/0002.png" height="23" width="85"> 0002.jpg - progressive JPEG, RGB, quality 80, 3115x527, 6.88KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/images/0003.png" height="23" width="85"> 0003.jpg - progressive JPEG, RGB, quality 80, 3115x526, 117.89KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/images/0004.png" height="23" width="85"> 0004.jpg - progressive JPEG, RGB, quality 80, 3115x526, 178.13KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/images/0005.png" height="23" width="85"> 0005.jpg - progressive JPEG, RGB, quality 80, 3115x527, 176.96KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/images/0006.png" height="23" width="85"> 0006.jpg - progressive JPEG, RGB, quality 80, 3115x527, 206.94KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/images/0007.png" height="23" width="85"> 0007.jpg - progressive JPEG, RGB, quality 80, 3115x530, 233.22KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/images/0008.png" height="23" width="85"> 0008.jpg - progressive JPEG, RGB, quality 80, 3115x530, 239.60KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/images/0009.png" height="23" width="85"> 0009.jpg - progressive JPEG, RGB, quality 80, 3115x529, 224.22KB

<img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/a%20mordern%20pecha%20format%20publication/Scan/BW/W3CN4363/images/0010.png" height="23" width="85"> 0010.jpg - progressive JPEG, RGB, quality 80, 3115x530, 232.56KB

</blockquote></details></blockquote></details>

<details><summary> 📄 W3CN4363.xlsx - “Bibliographic Info Sheet” in Excel format </summary><blockquote>
</blockquote></details>
</blockquote></details></blockquote></details></blockquote></details></blockquote></details></blockquote></details></blockquote></details>