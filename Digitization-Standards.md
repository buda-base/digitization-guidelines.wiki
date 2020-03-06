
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

thumbnail | **file name** - format, quality/compression, color, dimension, size

* [___] **0001.jpg** - progressive JPEG, quality: 60, RGB, 145x4751, 261.57KB
* [___] 0001.tif, TIFF, compression: none, RGB, 145x4751, 261.57KB
* [___] 0001.tif, TIFF, compression: G4, BW, 145x4751, 261.57KB



a. A special manuscript, text name

> W098702397203 (full color)

a. A special book format modern publication, text name

> W098702397203 (all color)


a. A modern book format publication with , text name

> W098702397203 (BW for text + color for cover/illustration)

a. A modern pecha format publication, text name

> W098702397203 (full BW)


