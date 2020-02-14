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

Source Folder Requirements
The source images should come as they are originally, organized by volume (one per folder) if relevant. Original files should undergo no processing, except in the case of RAW images that should be converted to TIFF with:
* compression by order of preference: zip, lzw (only for 8-bit cases, please do not use lzw for 16 bit), no compression
* 16bit /canal
* sRGB color space, or Adobe RGB or ProRGB for remarkable artefacts


### **Standard Archive Images**
<details>
 <summary>We should document the following options:</summary>

* definition of remarkable artefact: manuscript or remarkably beautiful edition (xylo or modern)
* images should be encoded as grayscale in the following two cases:
   1. when the original is grayscale (ex: scan of a microfilm that is in grayscale, or scan of a xerox reproduction)
   1. scan of an unillustrated page of an unremarkable modern edition printed in black ink </details>


| Feature | Standard | 
| ------------ | ------------- | 
| File format |
* TIFF with the following compression in order of preference: 
* Zip (most compressed, different from LZW) 
* LZW (except in 16 bit case, as this makes the files larger than uncompressed ones) 
* no compression 

| Color profile |                |
| consistent width |
| Quality |                       |
 ### **Standard Web Images**

| Feature | Standard | 
| ------------ | ------------- | 
| File Format | JPEG (**.jpg**) for color pages, TIFF G4 compression (**.tif**) for text only pages 
| Resolution | consistent ppi/[dpi](https://github.com/buda-base/digitization-guidelines/wiki/12.-Terminology-%E0%BD%96%E0%BD%A2%E0%BE%A1%E0%BC%8B%E0%BD%86%E0%BD%91%E0%BC%8D-%E6%9C%AF%E8%AF%AD#dpi-%E0%BD%82%E0%BD%A6%E0%BD%A3%E0%BD%86%E0%BD%A0%E0%BD%B2%E0%BD%9A%E0%BD%91%E0%BD%82%E0%BD%9E%E0%BD%B2-dpi) |
| Color Profile | RGB 24-bits for JPEG, BW 1-bit for TIFF |
| Pixel dimensions | consistent width |
| File size | smaller than 400 KB | 



# Concepts (General Knowledge)
1. [Format](https://github.com/buda-base/digitization-guidelines/wiki/01.-Digitization-%E0%BD%A8%E0%BD%84%E0%BC%8B%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BC%8D-%E6%95%B0%E5%AD%97%E5%8C%96#file-size)
1. [Compression](https://github.com/buda-base/digitization-guidelines/wiki/01.-Digitization-%E0%BD%A8%E0%BD%84%E0%BC%8B%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BC%8D-%E6%95%B0%E5%AD%97%E5%8C%96#common-file-formats-for-digital-images)
1. [Accession number](https://github.com/buda-base/digitization-guidelines/wiki/03.-Digitization-Workflow--%E0%BD%A8%E0%BD%84%E0%BC%8B%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BC%8B%E0%BD%A3%E0%BD%A6%E0%BC%8B%E0%BD%A2%E0%BD%B2%E0%BD%98%E0%BC%8D%EF%BC%88%E6%95%B0%E5%AD%97%E5%8C%96%EF%BC%89%E5%B7%A5%E4%BD%9C%E6%B5%81%E7%A8%8B%E7%9A%84%E5%BB%BA%E8%AE%AE#3-cataloging)
1. [Folder structure](https://github.com/buda-base/digitization-guidelines/wiki/02.-Standards-%E0%BD%9A%E0%BD%91%E0%BC%8B%E0%BD%82%E0%BD%9E%E0%BD%B2%E0%BC%8D-%E6%95%B0%E5%AD%97%E5%8C%96%E6%A0%87#folder-structure)

# Procedure
