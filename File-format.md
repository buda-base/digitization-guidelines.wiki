
<p align="center">
  <a href="https://github.com/buda-base/digitization-guidelines/wiki/%E0%BD%A8%E0%BD%84%E0%BC%8B%E0%BD%85%E0%BD%93%E0%BC%8B%E0%BD%A1%E0%BD%B2%E0%BD%82%E0%BC%8B%E0%BD%86%E0%BD%A0%E0%BD%B2%E0%BC%8B%E0%BD%A2%E0%BE%A3%E0%BD%98%E0%BC%8B%E0%BD%A6%E0%BE%92%E0%BE%B2%E0%BD%B2%E0%BD%82">བོད་ཡིག</a> |
  <span>English</span> |
  <a href="https://github.com/Esukhia/derge-tengyur/blob/master/README.zh-cn.md">简体中文</a> |
</p>

# **File Formats**

Key Concepts: **format**, **extension**, **compression**

Files on the computer come in many different **formats**. File formats are different ways of encoding bits to be read by software. Some file formats are "proprietary"—for use by specific, paid-for software. Others are “free,” and thus more widely accessible and more widely used. To keep data accessible and useful, it is best *not* to use proprietary file formats.

It is standard for file formats to be given a "file extension:" This is the three or four-letter code you’ll often see following the file name. Some computers hide this information from the user. If you **right-click** on a file you can select **“Properties”** to view its properties, one of which is **“File type.”** Here we can see an image file that is a PNG file (.png), along with the file metadata the computer automatically tracks (like location, size, date created, etc.):

| Type of File | Other Metadata |
| --- | --- |
 | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_888.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_999.png) |

Not all digital images have the same file format. There are many different formats for encoding image information. Different formats have different strengths and weaknesses; which one is used will depend on what you want to do with the file. Some file formats are good for making a really high quality image; others are good for making images that don’t need to be high quality (because they will be viewed on a small screen, or uploaded online).

### **Common File Formats for Digital Images**

<table>
  <tr>
    <td>File Format</td>
    <td>File Extension(s)</td>
    <td>Compression?</td>
    <td>Pluses/Minuses</td>
  </tr>
  <tr>
    <td>Tagged Image File Format</td>
    <td>.tiff / .tif</td>
    <td>No (lossless) / G4 (lossless)</td>
    <td>High detail, but large file size (esp. for color)</td>
  </tr>
  <tr>
    <td>Joint Photographic Experts Group</td>
    <td>.jpeg / .jpg</td>
    <td>Yes (lossy)</td>
    <td>Full color range, but lossy compression (by various proprietary algorithms)</td>
  </tr>
  <tr>
    <td>Graphic Interchange Format</td>
    <td>.gif</td>
    <td>Yes (lossless)</td>
    <td>Lossless compression, but limited color range & proprietary</td>
  </tr>
  <tr>
    <td>Portable Network Graphics</td>
    <td>.png</td>
    <td>Yes (lossy)</td>
    <td>Free & full color range, but large file size</td>
  </tr>
</table>


Following international standards and best practices, BDRC collects only black and white .tiff format (for plain text and black and white images) and, *only for color images*, accepts .jpg file format. If the image is of black and white printed text or a B&W image, .jpg is **not** a suitable format, and the image will **not** be accepted. Other image formats are also not accepted.