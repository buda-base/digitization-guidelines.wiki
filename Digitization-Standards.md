### Standard Folder Structure

<details><summary> 📂 AB0001 - work folder named with the current text’s Accession Number
 </summary><blockquote>
<details><summary> 📄 AB0001.xlsx - “Bibliographic Info Sheet” in Excel format </summary><blockquote>
</blockquote></details>
<details><summary> 📂 archive - large size images for long term archival </summary><blockquote>
<details><summary> 📂 01 - volume 1 folder. One folder per volume </summary><blockquote>

~~~
🖼 0001.tif - cover image
🖼 0002.tif - text image in JPEG2000, RGB, wavelets compression
🖼 0003.tif - …
~~~
</blockquote></details>
<details><summary> 📂 02 - volume 2 folder </summary><blockquote>

~~~
🖼 0001.tif
🖼 0002.tif
~~~
</blockquote></details>
<details><summary> 📂 03 - volume 3 folder </summary><blockquote>

~~~
🖼 0001.tif
🖼 0002.tif
~~~

</blockquote></details>
</blockquote></details>
<details><summary> 📂 images - small size web images for the website and the apps </summary><blockquote>
<details><summary> 📂 01 </summary><blockquote>

~~~
🖼 0001.jpg - cover image in JPEG, RGB, JPEG compression
🖼 0002.tif - text image in TIFF, BW, G4 compression
🖼 0003.tif - …
~~~

</blockquote></details>
<details><summary> 📂 02 </summary><blockquote>

~~~
🖼 0001.tif
🖼 0002.tif
~~~

</blockquote></details>
<details><summary> 📂 03 </summary><blockquote>

~~~
🖼 0001.tif
🖼 0002.tif
~~~
</blockquote></details>
</blockquote></details>
<details><summary> 📂 Sources  - comment here </summary><blockquote>
<details><summary> 📂 01 </summary><blockquote>

~~~
🖼 0001.jpg - ???
🖼 0002.tif - ????
🖼 0003.tif - …
~~~

</blockquote></details>
<details><summary> 📂 02 </summary><blockquote>

~~~
🖼 0001.tif
🖼 0002.tif
~~~

</blockquote></details>
<details><summary> 📂 03 </summary><blockquote>

~~~
🖼 0001.tif
🖼 0002.tif
~~~

</blockquote></details>
</blockquote></details></blockquote></details></blockquote></details>



### Digitization Standards
BDRC accepts images meeting the following requirements:

The images of a work are presented in at least three folders: 
1) the source folder containing the original files, 
2) the archival images and 
3) the web images. If other folders are presents, they're also stored in our archives but are not ignored by our processing pipeline.

The web images are the images that will appear on the website and should be derivable from the archival images automatically.

### Standard Source Folder
The source images should come as they are originally, organized by volume (one per folder) if relevant. Original files should undergo no processing, except in the case of RAW images that should be converted to TIFF with:
* compression by order of preference: zip, lzw (only for 8-bit cases, please do not use lzw for 16 bit), no compression
* 16bit /canal
* sRGB color space, or Adobe RGB or ProRGB for remarkable artefacts


### **Standard Archive Images**
We should document the following options:

* definition of remarkable artefact: manuscript or remarkably beautiful edition (xylo or modern)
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


### **Standard Web Images**
images should be encoded as:

* grayscale when the original is grayscale (ex: scan of a microfilm that is in grayscale, or scan of a xerox reproduction)
* grayscale for a non-illustrated page of a remarkable modern edition printed in black ink
* binary (black and white) for a non-illustrated page of an unremarkable modern edition printed in black ink 


| Feature | Standard | 
| ------------ | ------------- | 
| File format | <ul><li>JPEG for color and grayscale images</li><li>TIFF G4 compression for binary images</li></ul> 
| Color Profile | <ul><li>sRGB (color)/Grey Gamma 2.2</li></ul>
| File size | Color images: <ul><li>smaller than 900 KB for remarkable or difficult to read artefacts</li><li>smaller than 600 KB otherwise</li></ul> grayscale:<ul><li>smaller than 400 KB for remarkable or difficult to read artefacts</li><li>smaller than 200 KB otherwise</li></ul>Binary (black and white):<ul><li>smaller than 100 KB</li></ul>|
| Processing that should be applied at this stage | <ul><li>jpeg encoding and optimization (see tutorial)</li><li>tiff G4 encoding (see tutorial)</li><li>resizing, with dpi conservation (see tutorial)</li></ul> </li></ul></li> 
