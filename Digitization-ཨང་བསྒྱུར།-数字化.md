## **File Formats**
[བོད་ཡིག](https://github.com/buda-base/digitization-guidelines/wiki/Digitization--%E0%BD%A8%E0%BD%84%E0%BC%8B%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BC%8D#%E0%BD%A8%E0%BD%84%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2)  [中文](https://github.com/buda-base/digitization-guidelines/wiki/Digitization--%E0%BD%A8%E0%BD%84%E0%BC%8B%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BC%8D#%E6%95%B0%E5%AD%97%E5%8C%96)

Files on the computer come in many different **formats**. File formats are different ways of encoding bits to be read by software. Some file formats are "proprietary"—for use by specific, paid-for software. Others are “free,” and thus more widely accessible and more widely used. To keep data accessible and useful, it is best *not* to use proprietary file formats.

It is standard for file formats to be given a "file extension:" This is the three or four-letter code you’ll often see following the file name. Some computers hide this information from the user. If you **right-click** on a file you can select **“Properties”** to view its properties, one of which is **“File type.”** Here we can see an image file that is a PNG file (.png), along with the file metadata the computer automatically tracks (like location, size, date created, etc.):

| Type of File | Other Metadata |
| --- | --- |
 | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_888.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_999.png) |

Not all digital images have the same file format. There are many different formats for encoding image information. Different formats have different strengths and weaknesses; which one is used will depend on what you want to do with the file. Some file formats are good for making a really high quality image; others are good for making images that don’t need to be high quality (because they will be viewed on a small screen, or uploaded online).

## **Common File Formats for Digital Images**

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

## **File Size**

No digital object captures *all* the information of its analog. It can only *approximate* it. Digital information is stored in "bits"—strings of 1s and 0s. More information requires more bits (more 1s and 0s). There are typically 8 bits to 1 byte (8 bits-per-byte is based on the number of 0s and 1s needed to encode characters). For example, ‘a’ is encoded as the 8-bit string 01100001:

<table>
  <tr>
    <td>Letter</td>
    <td>Binary Code</td>
    <td>Letter</td>
    <td>Binary Code</td>
  </tr>
  <tr>
    <td>a</td>
    <td>01100001</td>
    <td>A</td>
    <td>01000001</td>
  </tr>
  <tr>
    <td>b</td>
    <td>01100010</td>
    <td>B</td>
    <td>01000010</td>
  </tr>
  <tr>
    <td>c</td>
    <td>01100011</td>
    <td>C</td>
    <td>01000011</td>
  </tr>
  <tr>
    <td>d</td>
    <td>01100100</td>
    <td>D</td>
    <td>01000100</td>
  </tr>
  <tr>
    <td>e</td>
    <td>01100101</td>
    <td>E</td>
    <td>01000101</td>
  </tr>
  <tr>
    <td>...</td>
    <td>...</td>
    <td>...</td>
    <td>...</td>
  </tr>
</table>


That’s why **bytes** are a standard way to measure file size. File size is measured in: KB, which stands for kilobytes (1,000 bytes); MB stands for megabytes (1 million bytes); and GB for gigabyte (1 billion bytes). A file size of 100KB is twice as big as a file size of 50KB—it has twice as many bytes, or twice as much information.

## **Image Size & Resolution**

It is tempting to think that "real world" size (analog size) and digital file size are directly related somehow: That a big, real-world object means a big digital file, and a small object means a small one. This *isn’t* the case. As we said above, all digital objects are only *approximations* of an analog. They are only *some* of the real-world information. **Digital file size** depends on *how much* information you are recording, not how big or small the real-world object is!

Let’s take an example. I have here a real-world *pecha*. It’s printed on a paper, and its real-world size is 3 1/4 inches by 12 inches:

![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_36.png)

The computer, of course, can’t hold a real-world paper page. There is no "place" to put it, and no 3 1/4” x 12” drawer to put it in. It doesn’t store paper, and it doesn’t store image information in "inches." *But* it can represent the page in **bytes** instead of inches of paper and ink.

To do this, the computer uses **pixels**. A pixel is just a tiny square of a single color. For Black & White images, one pixel is recorded in just one byte (8 bits)—the computer just needs to know, for each pixel, to either "display white" or “display black.” For a color image, the computer needs 24 bits (3 bytes).

So it makes no sense to ask the computer to store "inches;" instead, we must ask the computer to store “bytes.” And, in these bytes, we encode pixel data. This is what we mean when we talk about **scanning quality**, or **resolution**. This is measured in **ppi**, pixels per inch, or **dpi**, dots per inch (*these terms mean the same thing*). One pixel is one solid square of color. A single black pixel looks something like this: ¦. Thousands of very small squares like this make up every digital image we see!

A plain B&W image is made up of two kinds of pixels or dots: black pixels and white pixels. Every little square is either black or it’s white; those are the only two options. A computer can encode this information very easily by only assigning one number: 1 for black or 0 for white. It only takes a single bit to store black or white information for each pixel. This is why the file size for a B&W image is smaller than a grayscale or color image.

Again, in 8-bits (1-byte) data, there are 256 possible combinations of 0s and 1s. That’s why a grayscale image is made up of 256 different shades of gray. Each shade of gray is given a single-byte code from pure black to pure white. For color, each pixel also needs 3 bytes for each of Red, Blue, and Yellow (the primary colors). In other words, each pixel has a 0-7 value for how much Red, Blue, and Yellow make up the pixel:

| 256 Color Palette | 256 Grayscale Palette |
| --- | --- |
| ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_3.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_111.jpg) |

In other words, color data is ‘more expensive,’ and requires more bits, and takes up more space, than grayscale data; and, B&W is the ‘cheapest’ kind of data we can encode. It is also the simplest, and takes the least amount of space. Again, our file size doesn’t depend on the analog, physical, real-world object: It depends on how detailed our pixel-set is (is it B&W, grayscale, or color?). It also depends on how many pixels we use in total...

![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_4.png)

When we set the scanning quality to 300ppi, for example, what it really means is the computer is capturing 300 pixels high and 300 pixels wide (90,000 pixels total) for every square inch. If it is set to a low quality, like 150ppi, we are capturing less than half as much data (only 22,500 pixels per inch total!). Our file will be much smaller, and of much poorer quality. On the other hand, 600ppi will have much more than twice as much information (360,000 total pixels per inch): The more pixels we use per inch gets us a closer and closer approximation of our real-world image.

| 150 pixels per inch | 300 pixels per inch | 600 pixels per inch |
| --- | --- | --- |
| ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_5.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_6.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_7.png) |

Think: at 1x1, an image only has one pixel. At 2x2, it has four. At 4x4, it has 16! So the difference between 150ppi and 300ppi isn’t 50% ("twice" or “half”), it’s much more. And moving from 300ppi up to 400ppi is actually a big deal! What does this mean for our real-world *pecha*? For one, a move from 300ppi to 400ppi represents a move from 3.5 million to 6.2 million total pixels, nearly doubling the image resolution:

<table>
  <tr>
    <td>Resolution</td>
    <td>3.25 inches high</td>
    <td>12 inches wide</td>
    <td>Total Pixels</td>
  </tr>
  <tr>
    <td>@150ppi</td>
    <td>487 pixels high</td>
    <td>1,800 pixels wide</td>
    <td>876,600</td>
  </tr>
  <tr>
    <td>@300ppi</td>
    <td>975 pixels high</td>
    <td>3,600 pixels wide</td>
    <td>3,510,000</td>
  </tr>
  <tr>
    <td>@400ppi</td>
    <td>1,300 pixels high</td>
    <td>4,800 pixels wide</td>
    <td>6,240,000</td>
  </tr>
  <tr>
    <td>@600ppi</td>
    <td>1,950 pixels high</td>
    <td>7,200 pixels wide</td>
    <td>14,040,000</td>
  </tr>
</table>

We can briefly note here that "ppi"—pixels per inch—technically refers to display images while “dpi”—dots per inch—technically refers to physical dots printed by a printer. However, these terms have come to be used pretty much interchangeably. Whether you see “ppi” or “dpi” they mean the same thing. Here is what our scan looks like at these resolutions (magnified to show the difference in quality): Note the pixelation on the left, and the detail on the right:

| 150 pixels per inch | 300 pixels per inch | 600 pixels per inch |
| --- | --- | --- | 
| ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_8.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_9.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_10.png) |

If you click on the "details" tab in the file’s properties, you can find more details about the file. This includes the dimensions like the height and the width—how many pixels high and wide the image is. It’s important to know how to find this information, since standards require that these dimensions remain consistent across image files in a single work. Pixel dimension is also related to file size: the more pixels in an image, the more space it takes to store.

A digital image submitted to BDRC should be 600ppi / 600dpi to ensure it is archival quality and OCR-able (highly **usable**). The number of pixels that is will depend on the size of the page you are scanning and the file format (.tif for B&W or .jpg for color). All this information is tracked in the "Properties" metadata automatically. Anyone who has the file can access size information (like dpi, bytes, pixels, and more) by right-clicking the file, choosing “Properties”, and clicking the “Details” tab:

![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_11.png)

If we don’t follow these standards, we end up with digital images that are **unusable**—scanned at a low dpi, or in a lossy format. If a user searches for a text to use it (to access its meaning), our work has been wasted if the quality is poor. A digital image in the wrong format, or at a low resolution, cannot be easily read; it also cannot be OCRed.

To learn more about *how* to make highly **usable** images that benefit the **community** the BDRC Digital Library serves, please continue to the next section:

**1. Selecting ****Digital**** Objects**

First, new objects for the collection must be **selected**. One important way in which BDRC differs from other libraries is in **scope**. The potential acquisitions are thus generally **Buddhist** (or otherwise significant to a Buddhist culture) and **textual** in nature. In the past, this has meant Tibetan language texts specifically; that has expanded to include Pali, Sanskrit, and Chinese in addition to Tibetan. This expanded scope has prompted the change from TBRC (Tibetan Buddhist Resource Center) to BDRC (Buddhist Digital Resource Center). 

Because most of the texts that fall within BDRC’s scope are non-digital texts that need to be scanned or otherwise imaged or inputted, BDRC outsources this digitization work to **Digital Acquisitions Freelancers**—DPEs in BDRC-speak—who are independent contractors who perform the digitization work. 

These freelancers also assist in the selection process by making a list of those texts they have access to; the Digital Librarians then approve (or deny) those potential acquisitions by creating a scan request. The freelancers otherwise attempt to fill any of the Board of Advisors’ or Digital Librarians’ **standing orders** for important collections (what BDRC terms scan requests). 

**2. Acquiring Digital Objects**

As we already mentioned, digital collections require digital objects. For BDRC this means either: 1) finding digital images or texts that already exist, and meet quality control standards, or 2) finding analog sources and creating the digital version by scanning, taking pictures, or automated (OCR) or manual input. 

In BDRC-speak, the** Digital ****Acquisitions**** Manager** is called an FR—a "Field Representative." The** Digital Acquisitions Manager **is the person who manages digitization projects by coordinating staff and equipment resources and undertaking quality control to help ensure the acquisition process goes smoothly, and that the digital objects acquired are up to standard. 

**3. Organizing Digital Objects**

Once the digital objects have been acquired, they must be properly organized. This work includes naming, storing, cataloging, and classifying the objects, and is done by the **Digital Librarians**—simply "Librarians" in BDRC-speak—along with help from the information provided by what BDRC calls the “Bibliographical Information Sheet.” 

**4. Circulating & Archiving Digital Objects**

Digital objects, after having been organized, then branch into two streams—**circulation** and the **archives**. Archival Quality Objects are preserved in high-quality, while Web Quality Objects that are easier to access (by having quicker load speeds) are meant for circulation. With digital objects, this "circulation" of objects in the collection that are accessed by users is generally done non-locally (online rather than in-person). 

**5. Maintaining & Providing Tech Support**

The final step for digital objects in a digital collection is **maintaining** them, while providing customer service—user-end tech support—for people who access and use the collection. Maintaining a digital collection requires keeping the data safe, well-organized, and, occasionally, re-locating, re-organizing, or converting the digital objects into new formats (when an old format becomes outdated). Tech support includes website maintenance and design, along with direct contact with users to identify support issues or potential improvements. 

## ཨང་བསྒྱུར།
[English](https://github.com/buda-base/digitization-guidelines/wiki/Digitization--%E0%BD%A8%E0%BD%84%E0%BC%8B%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BC%8D#file-formats) [中文](https://github.com/buda-base/digitization-guidelines/wiki/Digitization--%E0%BD%A8%E0%BD%84%E0%BC%8B%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BC%8D#%E6%95%B0%E5%AD%97%E5%8C%96)

[ཨང་བསྒྱུར་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#digitization)ཟེར་བ་ནི་རྩིས་འཕྲུལ་གྱིས་དངོས་རིགས་གང་ཞིག དཔེར་ན། ཡིག་རིགས་དང་འདྲ་རིས། སྒྲ་དང་རོལ་མོ། བརྙན་དང་ཉར་ཚགས་རིགས། བརྡ་འཕྲིན་ཕར་གཏོང་ཚུར་ལེན་སོགས་ཀྱིས་མཚོན་བའི་བྱ་བའི་འགུལ་སྐྱོད་ཡོངས་རྫོགས་ཨང་གྲངས་ཁོ་ནའི་ངོ་བོར་བསྒྱུར་ཏེ་མཁོ་སྤྲོད་དང་བརྒྱུད་གཏོང་། ཉར་ཚགས་བཅས་བྱེད་བཞིན་བའི་རྣམ་པའམ་ལམ་ལུགས་ཤིག་རེད།། ཨང་གྲངས་དེ་ཡང་གཅིག་དང་ཀླད་ཀོར་གཉིས་ཀྱི་ངོ་བོ་ཁོ་ནར་སྒྱུར་བཞིན་ཡོད། ཨིན་ཡིག་ནང་དེ་ལ་Byte དང་Bit ཟེར། འདི་ནི་དེའི་ནང་གི་འགུལ་སྐྱོད་ཀྱི་ཚད་ཤིང་ལྟ་བུ་ཡིན། དེའི་མང་ཉུང་ལ་རྟེན་ནས་དངོས་རིགས་ཀྱི་རྣམ་པ་དང་ཆེ་ཆུང་། དག་གཙང་དང་སྤུས་ཚད་། བརྒྱུད་གཏོང་གི་མྱུར་ཚད་སོགས་ཀྱི་ཚོད་འཛིན་བྱེད་བཞིན་ཡོད། 

དེའི་ཕྱིར་གློག་ཀླད་ནང་ནང་འཇུག་བྱས་པའི་དངོས་རིགས་ཡོངས་ལ་[ཨང་ཅན་དངོས་པོ་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#digital-object)(Digital object)ཟེར། ང་ཚོས་དགོས་པ་དང་རྒྱུ་མཚན་དུ་མ་ཞིག་ལ་དམིགས་ཏེ་དུས་རབས་ཀྱི་ལག་རྩལ་དང་བསྟུན་ཏེ་བོད་བརྒྱུད་ནང་བསྟན་གྱི་གནའ་དེང་གི་གཙུག་ལག་དཔེ་ཆ་རྣམས་དང་དེ་བཞིན་སྐད་རིགས་སྣ་ཚོགས་ནང་བཞུགས་པའི་ནང་བསྟན་གསུང་རབ་རྣམས་འཚོལ་བསྡུ་དང་[ཨང་བསྒྱུར་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#digitization)བྱས་ཏེ་ཉར་ཚགས་
 དང་རྒྱ་ཆེའི་ནང་བསྟན་རྗེས་འཇུག་པ་དང་ཞིབ་འཇུག་པ། དེ་བཞིན་ཀློག་པ་པོ་བཅས་ལ་གལ་ཆེའི་མཐུན་རྐྱེན་ཅ་ནོམ་པ་ཞིག་བསྐྲུན་ཕྱིར། ལས་རིགས་འདི་སྤུས་ལེགས་ཚགས་ཚུད་ཅིག་ཡོང་ཐབས་ལ་འབད་བཞིན་ཡོད། 

## ཨང་ཅན་དཔེ་མཛོད།

འདིར་ང་ཚོས་བཤད་པའི་[ཨང་ཅན་དཔེ་མཛོད་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#digital-library)ནི་དྲ་ཐོག་གི་དཔེ་མཛོད་ཅིག་སྟེ་གཙོ་བོ་རྩ་ཆེ་བའི་བོད་བརྒྱུད་ནང་བསྟན་གྱི་གནའ་དེང་གི་དཔེ་ཆ་ཁག་དང་དེ་འབྲེལ་གྱི་རྩོམ་རིག་བརྩམས་ཆོས་ཁག་གི་མ་ཕྱི་རྣམས་མི་ཉམས་རྟག་གནས་དང་དོ་སྣང་ཅན་ཚོར་བཀོལ་སྤྱོད་བདེ་བ་དང་ཉར་ཚགས་བདེ་བའི་ཕྱིར། དེང་རབས་ཅན་གྱི་རྩིས་འཕྲུལ་ཐབས་ལམ་སྤྱད་ནས་ཨང་བསྒྱུར་བྱས་ཏེ་སྲུང་སྐྱོབས་ཉར་ཚགས་བྱེད་ས་ཞིག་ཡིན། མི་ལོ་དུ་མའི་ཡར་སྔོན་དུ་དཔེ་མཛོད་ནི་མིས་བཟོས་ཁང་བརྩེགས་རིགས་ཡིན་མོད། དུས་རབས་ཀྱི་འགྱུར་འགྲོས་དང་བསྟུན་ནས་ཚན་རྩལ་ཡར་རྒྱས་ཕྱིན་པ་དང་དྲ་ཐོག་དཔེ་མཛོད་ཡང་ཇེ་མང་ཇེ་རྒྱས་སུ་འགྲོ་བཞིན་ཡོད། དེར་བརྟེན་བོད་མི་རིགས་ཀྱིས་ཀྱང་རང་གི་ཕུན་སུམ་ཚོགས་པའི་རིག་གནས་དེའི་སྤྱོད་སྒོ་དེང་རབས་ཅན་
དུ་གཏོང་རྒྱུ་གལ་ཆེན་དུ་མཐོང་ནས་ངེད་ཚོགས་པས་ལས་གཞི་འདི་ལ་འབད་བཞིན་ཡོད་པ་བཅས་སོ།།

**དག་སྒྲིག**

དག་སྒྲིག་གི་འགན་ནི་གཙོ་བོ་[ཨང་ཅན་དཔེ་མཛོད་དོ་དམ་པ](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#digital-librarian)ས་འཁུར་དགོས། [འབྲེལ་མཐུད་པ](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#fr-fr)ས་མཁོ་སྒྲུབ་བྱས་པའི་དངོས་རིགས་དང་ཨང་བསྒྱུར་བྱས་ཟིན་པ་རྣམས་ལ་མིང་འདོགས་པ། རིགས་དབྱེ་བ། སྡེ་ཚན་དགར་བ། དཀར་ཆགས་བཟོ་བ། ཉར་ཚགས་དང་སྒྲིག་གཤོམ་ལེགས་པོ་བྱེད་པ་བཅས་སོ།།

**དྲ་སྤེལ།**

འགྲེམ་སྤེལ་ལའང་ལས་འགན་གཉིས་ཡོད་དེ། ཉར་ཚགས་དང་འགྲེམ་སྤེལ་གཉིས། ཉར་ཚགས་ཆེད་ཨང་བསྒྱུར་བྱས་ཟིན་པའི་དངོས་རིགས་ཡོངས་ལ་པར་ཆེ་ཆུང་གཉིས་རེ་དགོས། བཤེར་པར་ཆེ་བ་དེ་གཙོ་བོ་ཉར་ཚགས་བྱེད་རྒྱུ་དང་ཆུང་བ་དེ་ཀློག་པ་པོར་ལྟ་བདེ་དང་ཕབ་བདེ་ཡོང་སླད་དྲ་ཐོག་སྤེལ་རྒྱུ་བཅས།

**བདག་ཉར་དང་ཀློག་པ་པོར་རམ་འདེགས།**

བདག་ཉར་དང་རམ་འདེགས། སྐབས་འདིའི་བདག་ཉར་ནི་ང་ཚོར་ཡོད་པའི་བཤེར་པར་རྣམས་ཉར་ཚགས་ཀྱི་ཐབས་ལམ་ཐོན་གསར་བ་རེ་བྱུང་ཚེ་དགོས་ངེས་རིགས་དྲ་ཐོག་བསྐྱར་འཇུག་བྱེད་རྒྱུ། མཚམས་རེར་ཀློག་པ་པོས་ལྟ་ཀློག་བྱས་པའི་བརྒྱུད་རིམ་ཁྲོད་ཀྱི་བསམ་ཚུལ་བསྡུ་ལེན་དང་ལྟ་ཀློག་དང་ཕབ་ལེན་
སོགས་ཀྱི་ལམ་སྟོན་བློ་སྣ་འདོན་པ། ངོ་སྤྲོད་ཟབ་སྦྱོང་སྤྲོད་རྒྱུ་བཅས་སོ།།

## ཨང་ཅན་ཡིག་ཆའི་རྣམ་སྒྲིག

རྩིས་འཕྲུལ་ནང་ནང་འཇུག་བྱས་པའི་ཡིག་ཆ་རྣམས་ལ་[རྣམ་སྒྲིག་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#format)འདྲ་མིན་སྣ་ཚོགས་ཤིག་ཡོད། དེ་ལྟར་མ་འདྲ་བར་འགྱུར་བའི་རྒྱུ་རྐྱེན་ནི་པར་འཇུག་མ་ལག་གི་སྙི་ཆས་ཀྱི་ཁྱད་པར་ལས་འབྱུང་བཞིན་ཡོད། ཡིག་ཆ་འགའ་རེ་བཟོ་སའི་སྙི་ཆས་ནི་ཚོང་བསྒྱུར་རིགས་ཡིན་སྟབས་(proprietary) སྟེ་དམིགས་བསལ་[བདག་དབང་ཅན་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#proprietary)ཏུ་འགྱུར་འགྲོ། འོན་ཀྱང་། འགའ་རེ་བདག་དབང་མེད་པའི་རིགས་སམ་རིན་མེད་ཡིན་སྟབས་ཐུན་མོང་གིས་བལྟ་ཀློག་དང་བཀོལ་སྤྱོད་བྱེད་ཐུབ་པ་ཡིན། ཐུན་མོང་གིས་དན་གྲངས་བལྟ་ཀློག་ཐུབ་པ་དང་བཀོལ་སྤྱོད་བདེ་བ་ཞིག་དགོས་ན་[བདག་དབང་ཅན](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#proprietary)་གྱི་ཡིག་ཆའི་རིགས་བཟོ་མི་རུང་བ་ཡིན། རྒྱལ་སྤྱི་རང་བཞིན་གྱི་ཡིག་ཆ་སོ་སོའི་[རྣམ་སྒྲིག](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#format)་གང་ཡིན་གྱི་མཚོན་བྱེད་ཚད་གཞི་ཞིག་འགོད་རྒྱུ་ (file extension) [རྣམ་སྒྲིག་བྱང་བུ](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#file-extension)ཡོད། དེ་ནི་ཡིག་འབྲི་གསུམ་དང་ཡང་ན་བཞི་གང་རུང་གིས་གྲུབ་ཡོད། 

ཡིག་ཆ་སོ་སོའི་གཤམ་དུ་དེའི་མིང་དང་[རྣམ་སྒྲིག](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#file-extension)་བྱང་བུ་བཅས་ལ་བལྟ་ཐུབ་མོད། རྩིས་འཕྲུལ་འགའ་རེས་དེའི་སྐོར་གྱི་གནས་ཚུལ་རྣམས་ཐུན་མོང་ལ་མངོན་གསལ་མེད་པར་སྦས་ཡོད། མདའ་རྩེ་དེ་བརྟག་བྱའི་ཡིག་ཆ་དེའི་སྟེང་གཏད་དེ་ཙི་ཙི་གཡས་གནོན་བྱས་ན་(property) སྟེ་ཁྱད་ཆོས་ཟེར་བའི་སྟེང་བསྣུན་ན་དེའི་གནས་ཚུལ་ཞིབ་ཕྲ་ལ་བལྟ་ཐུབ་པ་ཡིན། འདིར་དཔེར་བརྗོད་ལམ་ནས་རྣམ་སྒྲིག་དང་དེའི་གནས་ཚུལ་ལ་རྒྱུས་ལོན་ཞིག་བྱེད། (PNG/png)འདིའི་རིགས་ནི་དམིགས་བསལ་དྲ་འགོད་བྱེད་བདེ་བ་ཡིན། རྒྱུ་མཚན་ས་ཆ་བསྡུ་ཆུང་བ་དང་ཡང་བའི་ཁྱད་པར་ཡོད། དེ་འབྲེལ་གྱི་[དན་གྲངས་གོང་མ](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#metadata)་དཔེར་ན་ཉར་ཚགས་ས་ཆ་དང་དེའི་ཆེ་ཆུང་། དུས་ཚོད་སོགས་རང་འགུལ་གྱིས་མིག་སྔར་སྟོན་ཡོང་། 

| ཡིག་ཆའི་རྣམ་སྒྲིག | དན་གྲངས་གོང་མ་གཞན། |
| --- | --- |
| ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_888.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_999.png) |

[ཨང་བསྒྱུར་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#digitization)བྱས་པའི་དངོས་རིགས་ཡོངས་ཀྱི་[རྣམ་སྒྲིག་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#file-extension)གཅིག་མཚུངས་མ་ཡིན་ཏེ། [བཤེར་པར](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#scanned-imagedigital-image)་རིགས་ཨང་བསྒྱུར་བྱེད་སྐབས་དེའི་རིགས་འདྲ་མིན་སྣ་ཚོགས་ཤིག་ཡོད་ལ། རྣམ་སྒྲིག་སོ་སོ་ལའང་དེའི་བཟང་ཆ་དང་ཞན་ཆ་གཉིས་རེ་ཡོད། གང་ཞིག་འདེམ་དགོས་མིན་ཡིག་ཆའི་རིགས་ཇི་ཞིག་དགོས་མིན་ལ་ལྟོས་ཏེ་འདེམ་དགོས། [རྣམ་སྒྲིག](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#file-extension)་འགའ་རེས་[ཨང་བསྒྱུར་ཡིག་ཆ](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/#glossary/#digital-file)འི་སྤུས་ཀ་ཧ་ཅང་གིས་བཟང་རུ་གཏོང་ལ། ཡང་འགའ་རེ་འདྲ་པར་རིགས་ལ་བཟང་རུང་འཆར་པང་ངོས་སུ་དེའི་འཆར་ཚད་ཧ་ཅང་ཆུང་ཆུང་དགོས་པ་དང་ཡང་ན་དྲ་སྤེལ་བྱ་དགོས་པས་སྤུས་ཀ་དེ་ཙམ་མེད།

## རྒྱུན་ལྡན་ཨང་ཅན་ཡིག་ཆའི་རྣམ་སྒྲིག

  <table>
  <tr>
    <td>ཡིག་ཆའི་རྣམ་སྒྲིག</td>
    <td>ཡིག་ཆའི་རིགས་བྱང་།</td>
    <td>རིགས་བསྡུས་ཚད་གཞི།</td>
    <td>འཕྲི་སྣོན།</td>
  </tr>
  <tr>
    <td>Tagged Image File Format</td>
    <td>.tiff / .tif</td>
    <td>(འགྱུར་བ་ཅན།) / G4 (འགྱུར་བ་མེད་པ།)</td>
    <td>ཧ་ཅང་ཞིབ་ཕྲ་ཡིན། འོན་ཀྱང། ཡིག་ཆའི་རྒྱ་ཧ་ཅང་ཆེ། དམིགས་བསལ་གྱིས་[ཚོན་ལྡན་རིགས](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#color-image)།</td>
  </tr>
  <tr>
    <td>Joint Photographic Experts Group</td>
    <td>.jpeg / .jpg</td>
    <td>(འགྱུར་བ།)</td>
    <td>ཚོན་གྱི་རིམ་པ་ཆ་ཚང་ལྡན། འོན་ཀྱང་། གནས་ཚུལ་[འགྱུར་བ་ཅན](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#lossy)་ཡིན། (by various proprietary algorithms)</td>
  </tr>
  <tr>
    <td>Graphic Interchange Format</td>
    <td>.gif</td>
    <td>(འགྱུར་བ་མེད་པ།)
( [འགྱུར་བ་མེད་པ།](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#lossless))</td>
    <td>འགྱུར་བ་མེད་པ་ཡིན། འོན་ཀྱང་། ཚོན་གྱི་རིམ་པ་
ཚད་བཅད་དང་བདག་དབང་ཅན་ཡིན།</td>
  </tr>
  <tr>
    <td>Portable Network Graphics</td>
    <td>.png</td>
    <td>(འགྱུར་བ་ཅན།)
འགྱུར་བ་ཡིན།</td>
    <td>སྟབས་བདེ་དང་ཚོན་གྱི་རིམ་པ་ཆ་ཚང་ལྡན། འོན་ཀྱང་། ཡིག་ཆའི་རྒྱ་ཧ་ཅང་ཆེ། </td>
  </tr>
</table>

གཤམ་དུ་རྒྱལ་སྤྱིའི་གཏན་འབེབས་བྱས་པའི་ཚད་གཞི་དང་ལག་ལེན་ཡག་ཤོས་རིགས་འགོད་རྒྱུ་དང་། ངེད་ནང་བསྟན་དཔེ་ཚོགས་ལྟེ་གནས་ཀྱི་མཁོ་སྒྲུབ་གཏན་འབེབས་ནི། སྐྱ་པར་རིགས་དང་གཏགས་མའི་ཡིག་ཆའི་རིགས་ཡིན་ན་རྣམ་སྒྲིག་tiff ཡིན་དགོས་པ་དང་། ཚོན་ལྡན་བཤེར་པར་རིགས་ཡིན་ན་རྣམ་སྒྲིག་jpg ངེས་པར་ཡིན་དགོས། གལ་ཏེ་བཤེར་འབེབས་སྐབས་པར་སྐྱའི་ངོ་བོའི་ཐོག་བཤེར་འབེབས་བྱས་པའི་པར་རིགས་དང་ཡིག་རྐྱང་རིགས་གང་ཡིན་རུང་རྣམ་སྒྲིག་jpg དང་འཚམས་པོ་མེད། དེ་མཚུངས་རིགས་མི་མཐུན་པ་གང་ཡིན་རུང་ངེད་ཚོགས་པས་ངོས་ལེན་མི་བྱེད་པ་ཡིན། 

## ཨང་ཅན་ཡིག་ཆའི་ཆེ་ཆུང་།

བཤེར་འབེབས་སྐབས་གོང་ཞུས་ལྟར་མ་ཕྱི་དཔེ་ཆའི་རོབ་ཚད་ཙམ་ལས་མ་ཕྱི་ཇི་བཞིན་བཤེར་འབེབས་བྱེད་མི་ཐུབ་པ་ཡིན། ཨང་བསྒྱུར་གྱི་གནས་ཚུལ་རྣམས་ ("bit"-strings) [པེས་ཐི་ཨང་སྒྲིག](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#bit-strings)་1དང་0 གི་རྣམ་པ་ཁོ་ནར་ཉར་ཚགས་བྱེད། གནས་ཚུལ་ག་ཚོད་མང་ན་པེས་ཐི་(1 དང་0)དེ་ཚོད་ཀྱིས་མང་བ་བསྡུ་འགྲོ་བ་དང་། རྒྱུན་ལྡན་གྱི་byte གཅིག་པེས་ཐི་༨ གྱི་ཚད་གཞི་ཡིན། ཨང་བསྒྱུར་ཡིག་ཆའི་ངོ་བོ་འམ་གནས་ཚུལ་རྣམས་byte 1 པེས་ཐི་8 ཅན་གྱི་ཨང་གི 1་དང་ 0 གཉིས་ཀྱི་རྣམ་བར་བསྒྱུར་ནས་རྩིས་འཕྲུལ་ཀླད་པའི་ནང་ཉར་ཚགས་བྱེད་འགྲོ་བ་ཡིན། དཔེར་ན། ཡིག་འབྲུ་“a”གཅིག་བུ་རྩིས་འཕྲུལ་ནང་ཉར་ཚགས་བྱེད་པར་པེས་ཐི་ཨང་སྒྲིག་      01100001འདི་འདྲའི་ངོ་བོར་ཨང་བསྒྱུར་བྱས་ཏེ་ཉར་ཚགས་བྱེད་འགྲོ་བ་ཡིན། 

<table>
  <tr>
    <td>ཡིག་འབྲུ།</td>
    <td>ཟུང་ལྡན་ཨང་བརྡ།</td>
    <td>ཡིག་འབྲུ།</td>
    <td>ཟུང་ལྡན་ཨང་བརྡ།</td>
  </tr>
  <tr>
    <td>a</td>
    <td>01100001</td>
    <td>A</td>
    <td>01000001</td>
  </tr>
  <tr>
    <td>b</td>
    <td>01100010</td>
    <td>B</td>
    <td>01000010</td>
  </tr>
  <tr>
    <td>c</td>
    <td>01100011</td>
    <td>C</td>
    <td>01000011</td>
  </tr>
  <tr>
    <td>d</td>
    <td>01100100</td>
    <td>D</td>
    <td>01000100</td>
  </tr>
  <tr>
    <td>e</td>
    <td>01100101</td>
    <td>E</td>
    <td>01000101</td>
  </tr>
  <tr>
    <td>...</td>
    <td>...</td>
    <td></td>
    <td></td>
  </tr>
</table>


རྒྱུ་མཚན་དེ་ལ་བསྟེན་ནས་Bytes རྣམས་ཡིག་ཆའི་ཚད་འཇལ་བའི་ཐབས་ལམ་ཞིག་རེད། ཡིག་ཆའི་ཚད་གཞི་ནི་KB ཅི་ཙམ་ཡོད་མེད་ཐད་ནས་འཇལ་དགོས། KB ཟེར་བ་ནི་ཨིན་ཡིག་ནང་Kilobytes ཡི་བསྡུས་ཚིག་རེད། KB གཅིག་གི་ཚད་
ནི་Bytes གཅིག་སྟོང་རེད། MB ནི་megabytes ཡི་བསྡུས་ཚིག་དང་། MB གཅིག་གི་ཚད་ནི་bytesས་ཡ་གཅིག་གི་ཚད་རེད། GB ནི་Gigabytes ཡི་བསྡུས་ཚིག་དང་། GB གཅིག་ནི་ཚད་ནི་bytes དུང་ཕྱིར་གཅིག་གི་ཚད་རེད། KB བརྒྱ་ཅན་གྱི་ཡིག་ཆ་ཞིག་ཡིན་ན་KB ལྔ་བཅུ་ཅན་གྱི་ཆེ་ཆུང་ལས་ལྡབ་གཉིས་ཀྱི་ཆེ་བ་ཡོད་སྟབས་དེའི་Bytes དང་གནས་ཚུལ་ཡང་ལྡབ་ཀྱིས་མང་རུ་འགྲོ་བ་ཡིན།

## བཤེར་པར་གྱི་ཆེ་ཆུང་དང་གསལ་ཆ།

འགའ་ཤས་ཀྱིས་འདི་ལྟར་བསམ་སྲིད་དེ་བཤེར་པར་གྱི་ཆེ་ཆུང་ནི་བཤེར་བྱའི་དཔེ་ཆའི་མ་ཕྱི་དངོས་ཀྱི་ཆེ་ཆུང་གང་ཡིན་ལ་རྟེན་ནས་འབྱུང་བའི་འབྲེལ་བ་ཡོད་པར་འདོད་སྲིད། དེ་ནི་མ་ཡིན་ཏེ་[བཤེར་པར](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#scanned-imagedigital-image)་ནི་མ་ཕྱི་དཔེ་ཆའི་འདྲ་བཤུས་དང་དེའི་རོབ་ཚད་ཅིག་བླངས་པ་ཙམ་ལས། བཤེར་པར་མ་ཕྱིའི་ཆེ་ཆུང་ཅི་ཙམ་ཡོད་མེད་དང་འབེྲལ་བ་མེད། བཤེར་པར་གྱི་ཆེ་ཆུང་ནི་ཁྱེད་ཀྱིས་དེའི་གནས་ཚུལ་ཅི་ཙམ་བསྡུ་སྒྲིག་བྱས་མིན་ལ་ལྟོས་ནས་གྲུབ་པ་ཁོ་ན་ཞིག་ཡིན། འདིར་དཔེ་ཆ་ཞིག་གི་དཔེར་བརྗོད་ལམ་ནས་བཤད་ན། འདི་ནི་ཤོག་གུའི་ཐོག་པར་བའི་དཔེ་ཆ་ཞིག་རེད། དེའི་ཆེ་ཆུང་ལ་ཨིན་ཅི་31/4x12  ཨིན་ཅི་ཡོད། 

![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_36.png)

རྩིས་འཕྲུལ་ནང་ནང་འཇུག་དངོས་རིགས་རྣམས་[ཨང་བསྒྱུར་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#digitization)སམ་ཨང་གྲངས་ཀྱི་ངོ་བོར་(Bytes)ཉར་ཚགས་བྱེད་པ་ཙམ་ལས་འདི་ལྟ་བུའི་ཤོག་གུ་རིང་ཐུང་དང་ཆེ་ཆུང་ཨིན་ཅི་3 1/4" x 12 ཅན་ཞིག་དང་དེའི་ངོས་ཀྱི་སྣག་ཚ་བཅས་ཉར་སའི་ས་ཆ་མེད་པས་རྩིས་འཕྲུལ་གྱིས་དངོས་རིགས་ཡོད་དོ་ཅོག་
ཨང་བསྒྱུར་བྱས་ཏེ་ཉར་ཚགས་བྱེད་པ་གོང་ཞུས་ལྟར་དང་། ཨང་བསྒྱུར་འདིའི་ཐད་ལའང་དེའི་ལུགས་ཀྱི་བརྒྱུད་རིམ་ངེས་ཅན་ཞིག་ཡོད་དེ། རྩིས་འཕྲུལ་གྱིས་[པིག་ཟེལ་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#pixel)(pixel) ལ་རྟེན་ནས་དངོས་རིགས་ཀྱི་ངོ་བོ་སོ་སོར་ངོས་འཛིན་བྱེད་ཀྱིན་ཡོད། པིག་ཟེལ་ནི་ཧ་ཅང་ཕྲ་བའི་ཚོན་ལྡན་གྲུ་བཞི་མ་གཅིག་ཡིན། སྐྱ་པར་རིགས་ལ་མཚོན་ན་རྩིས་འཕྲུལ་གྱིས་ངོས་འཛིན་བྱེད་པར་པིག་ཟེལ་གཅིག་byte-1 (bits 8) ཅན་གྱི་ནང་ཉར་ཚགས་བྱེད་པ་དང་། པིག་ཟེལ་རེ་རེར་མཚོན་ནའང་ནག་པོ་དང་དཀར་པོ་གཉིས་ཁོ་ནའི་ནང་འཆར་སྟོན་བྱེད། ཚོན་ལྡན་པར་རིགས་ལ་མཚོན་ན་རྩིས་འཕྲུལ་གྱིས་ངོས་འཛིན་བྱེད་པར་bytes 3-(bits 24) དགོས། 

དེ་ལ་རྟེན་ནས་རྩིས་འཕྲུལ་ནང་དཔེ་ཆའི་མ་ཕྱི་ཇི་བཞིན་རིང་ཐུང་སོགས་ཉར་ཐབས་མེད་པར་རྟེན། རྩིས་འཕྲུལ་ནང་Byte ཡང་ན་ཨང་ཅན་གྱི་ངོ་བོ་ཁོ་ནར་བསྒྱུར་ནས་ཉར་ཚགས་བྱེད། དེའི་ཕྱིར་པིག་ཟེལ་[དན་གྲངས་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#data)རྣམས་byte ནང་ཨང་བསྒྱུར་བྱེད་དགོས་པ་ཡིན། འདི་ནི་ང་ཚོས་བཤད་བྱ་གཙོ་བོ་བཤེར་འབེབས་སྤུས་ཀ་དང་
པར་གྱི་གསལ་ཆའི་སྐོར་རེད། འདིར་ppi དང་dpi གཉིས་ཀྱི་ཚད་འཇལ་དགོས་པ་ཡིན། ppi (pixel per Inch)་ནི་ཨིན་ཅི་རེ་རེའི་ནང་གི་པིག་ཟེལ་དང་ཡང་ན་ dpi (dots per Inch) ཨིན་ཅི་རེ་རེའི་ནང་གི་ཀོར་ཐིག མདོར་ན་འདི་གཉིས་ཀྱི་ནང་དོན་གཅིག་ཡིན་ཟེར་ཆོག། པིག་ཟེལ་གཅིག་ནི་ཚོན་གྱི་ཆེས་ཕྲ་བའི་གྲུ་
བཞི་མ་གཅིག་རེད། དཔེར་ན། པིག་ཟེལ་ནག་པོ་གཅིག་ནི་■. འདི་ལྟ་བུ་རེད། འདི་འདྲའི་ཕྲ་མོའི་གྲུ་བཞི་མ་ཁྲི་ཕྲག་མང་བོ་མཉམ་འདུས་བྱས་ཏེ་བཤེར་པར་རིགས་ང་ཚོས་འཐོང་ཐུབ་པའི་རྣམ་པར་གྲུབ་པ་རེད། 

སྐྱ་པར་རྐྱང་བ་ཞིག་ཡིན་ན་པིག་ཟེལ་རིགས་གཉིས་ཁོ་ན་སྟེ་པིག་ཟེལ་ཡང་ན་ཀོར་ཐིག་དཀར་པོ་དང་ནག་པོ་གཉིས་ཀྱིས་གྲུབ་ཡོད། ཀོར་ཐིག་གྲི་བཞི་མ་རེ་རེ་ཡང་དཀར་ནག་གཉིས་ཁོ་ནས་གྲུབ་ཡོད་པས་རྩིས་འཕྲུལ་ལ་འདེམ་གསེས་གཉིས་ཁོ་ན་ལས་མེད་པས་རྩིས་འཕྲུལ་ཀྱིས་གནས་ཚུལ་མཁོ་སྒྲུབ་དང་ཨང་བསྒྱུར་
བྱེད་པར་ཨང་གྲངས་གཉིས་ཁོ་ན་སྟེ་ནག་པོའི་རིགས་ལ་1 དང་དཀར་པོའི་རིགས་ལ་0 གཉིས་བཀོལ་བས་ཧ་ཅང་སྟབས་བདེ་དང་མགྱོགས་ག་ཡོད། དེའི་ཕྱིར་གློག་ཀླད་ཀྱིས་སྐྱ་པར་རིགས་ཀྱི་གནས་ཚུལ་དང་འདྲ་བཤུས་ཉར་ཚགས་བྱེད་སྐབས་པིག་ཟེལ་རེ་རེ་ལ་པེས་ཐི་(bit) གཅིག་རེ་མ་གཏོགས་མི་དགོས་པས་
སྐྱ་པར་རིགས་ཀྱི་ཆེ་ཆུང་ཚོན་ལྡན་རིགས་ལས་ཆུང་བ་ཡོད། 

འདི་ནི་རྩིས་འཕྲུལ་གྱིས་དངོས་རིགས་ཉར་ཚགས་ཇི་ལྟར་བྱེད་ཚུལ་གྱི་དཔེ་མཚོན་དང་། དམིགས་བསལ་སྐྱ་པར་གྱི་"ཀ"་གཅིག་བུ་མཚོན་བྱེད་ལ་པེས་ཐི་དང་ཨང་ཀི་1 དང་0 ག་ཚོད་བཀོལ་ཡོད་མེད་ཀྱི་དཔེ་མཚོན་ཡང་ཡིན། G4 གྱི་པར་རྣམས་ཧ་ཅང་ཆུང་བས་དྲ་འཇུག་བྱེད་བདེ་བ་དང་འཕྲུལ་ཆས་གང་ཡིན་
ནང་ཐོགས་འགོག་མེད་པའི་ཁྱད་ཆོས་ལྡན། སྐྱ་པར་དང་G4 གཉིས་ཀྱི་པེས་ཐི་མང་ཉུང་གི་ཁྱད་པར། 

| སྐྱ་པར་གྱི་ཀ་མཚོན་བྱེད། | འདིའི་གཡས་ཀྱི་ཀླད་ཀོར་རྣམས་G4 ནང་གི་ཀ་མཚོན་བྱེད|
| --- | --- |
| ![/img/p1.png](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/p1.png) | ![/img/p.png](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/p.png) |

བསྐྱར་བཤད་ཞིག་ལ། དན་གྲངས་byte 1པེས་ཐི་8 (bit8) ཅན་རིགས་ལ་ཨང་རྟགས་ 1s དང་0s མཉམ་སྡེབ་ཀྱི་ཨང་256 ཡོང་སྲིད་པ་རེད།  དེའི་ཕྱིར་ཚོན་ལྡན་སྐྱ་པར་རིགས་ནི་ཚོན་སྐྱའི་གྲིབ་གཟུགས་རིགས་མ་འདྲ་བ་256 ཀྱིས་གྲུབ་ཡོད་ལ། ཚོན་སྐྱའི་གྲིབ་གཟུགས་རེ་རེ་ལའང་དཀར་རྐྱང་དང་ནག་རྐྱང་གི་byte གྱི་ཨང་བརྡ་རེ་སྤྲད་ཡོད། ཚོན་ལྡན་རིགས་ལ་མཚོན་ན། རྩ་བའི་ཚོན་མདོག་ལྗང་ཁུ་དང་སེར་པོ། དམར་པོ་རེ་རེལའང་པིག་ཟེལ་byte གསུམ་ཅན་རེ་ཡོད། གཤམ་གྱི་དཔེར་བརྗོད་ལ་གཟིགས།

| 256 ཚོན་ལྡན་གྱི་དཔེ་རིས། | 256 ཚོན་ལྡན་སྐྱ་པར་གྱི་དཔེ་རིས། |
| --- | --- |
| ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_3.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_111.jpg) |

ཕྱོགས་གཞན་ཞིག་ནས་ཚོན་ལྡན་གྱི་དན་གྲངས་གོང་ཆེ་བ་དང་པེས་ཐི་ཡང་ཆེས་མང་བ། ས་ཆ་བཅས་ཚོན་ལྡན་སྐྱ་པར་གྱི་དན་གྲངས་ལས་མང་བ་དང་རྒྱ་ཆེ་བ་བསྡུ་འགྲོ་བ་ཡིན། སྐྱ་པར་ནི་དན་གྲངས་རིགས་ཀྱི་རིན་གོང་ཆུང་ཤོས་དང་ཨང་བསྒྱུར་བྱེད་སླ་བ། སྟབས་བདེ་ཤོས། ས་རྒྱ་ཡང་ཆུང་ཤོས་ཟ་མཁན་ཡིན། ནན་བཤད་ཞིག་ནི། བཤེར་པར་རིགས་གསུམ་པོ་གང་ལ་མཚོན་ནའང་། ཡིག་ཆའི་ཆེ་ཆུང་ནི་བཤེར་པར་མ་ཕྱིའི་དཔེ་ཆའི་ཆེ་ཆུང་ལ་མ་ལྟོས་པར་པིག་ཟེལ་གྱི་གནས་ཚུལ་ཞིབ་ཕྲ་དང་ཆ་སྙོམས་ཀྱིས་ག་ཚོད་བཀོལ་མིན་ལ་ལྟོས་པ་ཁོ་ན་ཡིན།

![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_4.png)

དཔེར་ན། ང་ཚོས་བཤེར་འབེབས་སྤུས་ཚད་ppi 300 ལ་བསྒྲིག་དུས་ཨིན་ཅི་གྲུ་བཞི་མ་རེ་རེ་ལ་གཙོ་བོ་རྩིས་འཕྲུལ་གྱིས་ཡིག་ཆ་དེའི་མཐོ་ཚད་པིག་ཟེལ་300་དང་ཞེང་ཚད་པིག་ཟེལ་300 ཁྱོན་བསྡོམས་པའི་པིག་ཟེལ་90,00 འཇུས་འགྲོ་བ་དེ་རེད། གལ་ཏེ་བཤེར་འབེབས་སྤུས་ཚད་ཞན་པོ་ppi 150 ལ་བསྒྲིག་ན་རྩིས་འཕྲུལ་གྱིས་ཁྱོན་བསྡོམས་ཨིན་ཅི་རེ་རེའི་ནང་པིག་ཟེལ་ཆེས་ཉུང་མཐར་22,500 འཇུས་པས་སྔ་མ་ལས་ལྡབ་གཅིག་གིས་ཆུང་བ་ཡོད། དེའི་ཕྱིར་ཡིག་ཆ་ཧ་ཅང་གིས་ཆུང་རུ་འགྲོ་བར་མ་ཟད། སྤུས་ཁ་ཡང་དེ་བཞིན་ཧ་ཅང་གིས་ཞན་པོར་ཆགས་འགྲོ་བ་ཡིན། གལ་ཏེ་ppi 600 ལ་བསྒྲིག་ན་དེའི་ཆེ་ཆུང་སྔ་མ་དེ་ལས་ལྡབ་འགྱུར་གྱིས་ཆེ་རུ་འགྲོ་བས་ཨིན་ཅི་རེ་རེའི་པིག་ཟེལ་ཁྱོན་བསྡོམས་360,000 ཙམ་འཕར་འགྲོ་བ་ཡིན། གལ་ཏེ་ཨིན་ཅི་རེ་རེའི་པིག་ཟེལ་ཆེ་རུ་སོང་ན་ཡིག་ཆ་དེ་ཧ་ལམ་མ་ཕྱིའི་དཔེ་ཆའི་ཆེ་ཆུང་དང་མཉམ་འགྲོ་བ་ཡིན། 

| 150 ཨིན་ཅི་རེ་རེའི་ནང་གི་པིག་ཟེལ། | 300ཨིན་ཅི་རེ་རེའི་ནང་གི་པིག་ཟེལ། | 600  ཨིན་ཅི་རེ་རེའི་ནང་གི་པིག་ཟེལ། |
| --- | --- | --- |
| ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_5.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_6.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_7.png) |

ཞིབ་བརྗོད། འཆར་ཚད་1x1, པར་གཅིག་ལ་པིག་ཟེལ་གཅིག 2x2 འདིར་པར་གཅིག་ལ་པིག་ཟེལ་བཞི། 4x4 པར་གཅིག་ལ་པིག་ཟེལ་བཅུ་དྲུག་ཡོད། དེའི་ཕྱིར་ppi 150  དང་ ppi 300 བར་ལྡབ་གཅིག་གི་ཁྱད་པར་འབྱུང་གིན་ཡོད། 
དོན་དམ་པར་ ppi 300 ནས་ppi 400 ལ་སྤོ་བ་ནི་གནད་དོན་ཆེན་པོ་ཞིག་རེད། མ་ཕྱིའི་དཔེ་ཆ་ལ་མཚོན་ན་གནད་དོན་འདི་ཇི་ཞིག་ཡིན་ཟེར་ན། ppi 300 ནས་ppi 400ལ་སྤོ་བ་ནི་ཁྱོན་བསྡོམས་པའི་པིག་ཟེལ་ས་ཡ་3.5 ནས་པིག་ཟེལ་ས་ཡ་6.2 ལ་སྤོས་པ་ཞིག་རེད། པར་གྱི་གསལ་ཆ་ཧ་ལམ་ལྡབ་འགྱུར་ཆགས་འགྲོ་བ་ཡིན། 

<table>
  <tr>
    <td>གསལ་ཆ།</td>
    <td>མཐོ་ཚད་ཨིན་ཅི།3.25</td>
    <td>ཞེང་ཚད་ཨིན་ཅི།12 </td>
    <td>ཁྱོན་བསྡོམས་པའི་པིག་ཟེལ།</td>
  </tr>
  <tr>
    <td>@150ppi</td>
    <td>487པིག་ཟེལ་མཐོ་ཚད།</td>
    <td>1,800 ཞེང་ཚད་ཀྱི་པིག་ཟེལ།</td>
    <td>876,600</td>
  </tr>
  <tr>
    <td>@300ppi</td>
    <td>975 པིག་ཟེལ་མཐོ་ཚད།</td>
    <td>3,600ཞེང་ཚད་ཀྱི་པིག་ཟེལ།</td>
    <td>3,510,000</td>
  </tr>
  <tr>
    <td>@400ppi</td>
    <td>1,300 པིག་ཟེལ་མཐོ་ཚད།</td>
    <td>4,800 ཞེང་ཚད་ཀྱི་པིག་ཟེལ།</td>
    <td>6,240,000</td>
  </tr>
  <tr>
    <td>@600ppi</td>
    <td>1,950 པིག་ཟེལ་མཐོ་ཚད།</td>
    <td>7,200 ཞེང་ཚད་ཀྱི་པིག་ཟེལ།</td>
    <td>14,040,000</td>
  </tr>
</table>


འདིར་མདོར་བསྡུས་ནས་བཤད་ན་ "ppi"-ནི་[བཤེར་པར](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#scanned-imagedigital-image)་འཆར་སྟོན་སྐབས་[ཨིན་ཅི](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#inch)་རེ་རེའི་ནང་གི་པིག་ཟེལ་ག་ཚོད་ཡོད་མེད་དང་འབྲེལ་བ་ཡོད་ལ། “dpi”-ནི་བཤེར་འབེབས་བཏང་བའི་དཔེ་ཆའི་ངོས་ཀྱི་[ཨིན་ཅི](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#inch)་རེ་རེའི་ནང་གི་ཀོར་ཐིག་དང་འབྲེལ་བ་ཡོད་པ་རེད། གང་ལྟར་བརྡ་ཆད་དེ་དག་ཕན་ཚུན་འགྱུར་རུང་བའི་རང་བཞིན་ཞིག་ཡིན་ཕྱིན། ppi དང་dpi གང་ཡིན་རུང་ནང་དོན་གཅིག་ཡིན་ཞེས་བརྗོད་ཆོག འདིར་ང་ཚོས་[པིག་ཟེལ](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#pixel)་སྒྲིག་འགོད་མ་འདྲ་བ་སྣ་ཚོགས་ནང་བཤེར་འབེབས་བྱས་པའི་བཤེར་པར་འགའ་གཤིབ་བསྡུར་ཞིག་བྱེད། 

| ཨིན་ཅི་རེ་རེའི་ནང་པིག་ཟེལ150 | ཨིན་ཅི་རེ་རེའི་ནང་པིག་ཟེལ།300 | ཨིན་ཅི་རེ་རེའི་ནང་པིག་ཟེལ། 600 |
| --- | --- | --- | 
| ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_8.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_9.png) | ![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_10.png) |

གལ་ཏེ་ཁྱེད་ཀྱིས་གནས་ཚུལ་ཞིབ་ཕྲ་ཤེས་འདོད་ན་ཁྱད་ཆོས་(property)ཟེར་བ་དེའི་སྟེང་བསྣུན་ན་ཡིག་ཆ་དེའི་གནས་ཚུལ་ཞིབ་ཕྲ་ལ་གཟིགས་ཐུབ་པ་ཡིན། དཔེར་ན་པར་གྱི་མཐོ་དམའ་དང་ཞེང་ཁ།[མཐོ་ཚད](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#height)་དང་[ཞེང་ཚད་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/#glossary/#height)ལ་[པིག་ཟེལ](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#pixel)་ག་ཚོད་ཡོད་པ་བཅས་འདུས་ཡོད། འདི་ནི་ཚད་གཞི་གཏན་འབེབས་བྱས་པའི་བརྩམས་ཆོས་གཅིག་གི་གནས་ཚུལ་རྟོག་ཞིབ་བྱེད་པར་ཧ་ཅང་མཁོ་གལ་ཆེ་བ་ཞིག་ཀྱང་ཡིན། པིག་ཟེལ་གྱི་གསལ་ཚད་ནི་ཡིག་ཆའི་ཆེ་ཆུང་དང་འབྲེལ་བ་ཡོད་ལ་པིག་ཟེལ་ག་ཚོད་ཆེ་ན་དེ་ཚོད་ཀྱིས་ས་ཆ་ཡང་རྒྱ་ཆེ་ཙམ་ཟ་འགྲོ་བ་ཡིན། 

ནང་བསྟན་དཔེ་ཚོགས་ལྟེ་གནས་ལ་སྤྲོད་རྒྱུའི་[བཤེར་པར](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#scanned-imagedigital-image)་ཞིག་ཡིན་ན་ཉར་ཚགས་དང་[ཡིག་འཛིན་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#ocr-ocr)གྱི་སྤུས་ཚད་ལོན་པ་དང་བཀོལ་བདེའི་ཕྱིར་བཤེར་པར་དེའི་ ppi དང་dpi 600 ངེས་པར་ཡིན་དགོས། པིག་ཟེལ་གྱི་མང་ཉུང་ནི་བཤེར་བཞིན་བའི་ཤོག་ངོས་དང་ཡིག་ཆ་དེའི་རྣམ་སྒྲིག་གི་ཆེ་ཆུང་ག་ཚོད་ཡོད་མེད་ལ་རྟེན་ནས་འབྱུང་། (སྐྱ་པར་རིགས་ལ་tiff. ཚོན་ལྡན་རིགས་ལ་jpg) འདིའི་གནས་ཚུལ་ཆ་ཚང་པར་གྱི་ཁྱད་ཆོས་(property)ནས་རྟོག་ཞིབ་བྱེད་དགོས་པ་ཡིན། དངོས་རིགས་འདིའི་གནས་ཚུལ་དཔེར་ན་ཆེ་ཆུང་སོགས་རྟོག་ཞིབ་བྱེད་པར་དང་པོ་ཡིག་ཆའི་སྟེང་ནས་གཡས་གནོན་བྱས་ཏེ་ཁྱད་ཆོས་property ཟེར་བ་དེའི་སྟེང་བསྣུན་ན་ཡིག་ཆའི་གནས་ཚུལ་རྣམས་ལ་ཞིབ་གཟིགས་བྱེད་ཐུབ། 

![image alt text](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/image_11.png)

གལ་ཏེ་ང་ཚོས་གཏན་འབེབས་ཚད་གཞིའོ་ཟིན་བྲིས་ལྟར་ལག་ལེན་བྱེད་མ་ཐུབ་ཚེ་རྗེས་སུ་dpi ཞན་དྲག་པ་ཡང་ན་རྣམ་སྒྲིག་འགྱུར་བ་ཅན་གྱི་ཨང་བསྒྱུར་ཡིག་ཆའི་རིགས་བྱུང་ཚེ་སྤྱོད་སྒོ་མེད་པར་ཆགས་ངེས། གལ་སྲིད་མི་ཞིག་གིས་སློབ་དེབ་ཀྱི་ཆེད་དཔེ་དེབ་འཚོལ་ཞིབ་བྱེད་སྐབས་དེའི་སྤྱོད་སྒོའི་སྤུས་ཀ་ཞན་
དྲག་ན་ང་ཚོའི་བརྩམས་ཆོས་དེ་བེད་མེད་ཆགས་པ་རེད། ཨང་བསྒྱུར་ཡིག་ཆའི་གསལ་ཆ་ཞན་དྲག་པ་དང་རྣམ་སྒྲིག་ནོར་འཁྲུལ་ཅན་གྱི་རིགས་ཀློག་མི་ཐུབ་པར་མ་ཟད་[ཡིག་འཛིན་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#ocr-ocr)OCR ཡང་བྱེད་མི་ཐུབ་པ་ཡིན། 
ནང་བསྟན་དཔེ་ཚོགས་ལྟེ་གནས་ཀྱི་དཔེ་མཛོད་ཞབས་ཞུ་དང་ཚོགས་པའི་ཁེ་ཕན་ཆེད་ཨང་བསྒྱུར་ཡིག་ཆ་ཚད་ལྡན་ཞིག་ཡོང་ཐབས་སྐོར་ལ་ཡག་ཙམ་མཁྱེན་འདོད་ན་སྡེ་ཚན་རྗེས་མར་མུ་མཐུད་ནས་གཟིགས་རོགས་ཞུ།


## 数字化

[Back to top](https://github.com/buda-base/digitization-guidelines/wiki/Digitization--%E0%BD%A8%E0%BD%84%E0%BC%8B%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BC%8D#file-formats)    [བོད་ཡིག](https://github.com/buda-base/digitization-guidelines/wiki/Digitization--%E0%BD%A8%E0%BD%84%E0%BC%8B%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BC%8D#%E0%BD%A8%E0%BD%84%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2)

[test](https://github.com/buda-base/digitization-guidelines/wiki/Digitization--%E0%BD%A8%E0%BD%84%E0%BC%8B%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BC%8D#common-file-formats-for-digital-images)