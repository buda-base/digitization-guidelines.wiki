
## Digitization Standards
[བོད་ཡིག](https://github.com/buda-base/digitization-guidelines/wiki/Standards-%E0%BD%9A%E0%BD%91%E0%BC%8B%E0%BD%82%E0%BD%9E%E0%BD%B2%E0%BC%8D-%E6%95%B0%E5%AD%97%E5%8C%96%E6%A0%87#%E0%BD%A8%E0%BD%84%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BD%9A%E0%BD%91%E0%BD%82%E0%BD%9E%E0%BD%B2)  [中文](https://github.com/buda-base/digitization-guidelines/wiki/Standards-%E0%BD%9A%E0%BD%91%E0%BC%8B%E0%BD%82%E0%BD%9E%E0%BD%B2%E0%BC%8D-%E6%95%B0%E5%AD%97%E5%8C%96%E6%A0%87#%E6%95%B0%E5%AD%97%E5%8C%96%E6%A0%87%E5%87%86)

The **BUDA** project currently purchases Buddhist digital texts meeting the following requirements: 

The images of a work are presented in two formats: 1) the archival images and 2) the web images. The web images are derived from the archival images, and both sets of images are kept within a "work folder". Image names, cropping, and orientation should match in both image sets; whole file size, format, color depth, DPI, and compression may be different. Check out the sample files here: [single volume](haha.jpg), [multiple volume](haha.jpg)).


**Archive Image Requirements**

| Feature | Standard | 
| ------------ | ------------- | 
| File format | JPEG 2000 (**.j2k**), wavelets compression, highest data size
| Resolution | 600 ppi/dpi |
| Color profile | RGB, 24-bits |
| Pixel dimensions | consistent width |
| Quality | 1 page per image, no borders, no scan lines, no artifacts

**Web Images Requirements**

| Feature | Standard | 
| ------------ | ------------- | 
| File Format | JPEG (**.jpg**) for color pages, TIFF G4 compression (**.tif**) for text only pages 
| Resolution | consistent ppi/dpi |
| Color Profile | RGB 24-bits for JPEG, BW 1-bit for TIFF |
| Pixel dimensions | consistent width |
| File size | smaller than 400 KB | 

**Folder Structure** 

📂 **AB0001** *- work folder named with the current text's Accession Number*

* 📄 **AB0001.xlsx** *- ["Bibbliographic Info Sheet" ](https://github.com/BuddhistDigitalResourceCenter/digitization-guidelines/files/1620906/Biblio_en_2017.1.xlsx)in Excel format*
* 📂 **archive** *- large size images for long term archival*
    * 📂 **01** *- volume 1 folder. One folder per volume*
        * 🖼 **0001.j2k** *- cover image in JPEG2000, RGB, wavelets compression*
        * 🖼 **0002.j2k** *- text image in JPEG2000, RGB, wavelets compression*
        * 🖼 **0003.j2k** *- ...*
    * 📂 **02** *- volume 2 folder*
        * 🖼 **0001.j2k**
        * 🖼 **0002.j2k**
    * 📁 **03** *- ...*

* 📂 **images** *- small size web images for the website and the apps*
    * 📂 **01**
        * 🖼 **0001.jpg** *- cover image in JPEG, RGB, JPEG compression*
        * 🖼 **0002.tif** *- text image in TIFF, BW, G4 compression*
        * 🖼 **0003.tif** *- ...*
    * 📁 **02**
    * 📁 **03**


# ཨང་བསྒྱུར་ཚད་གཞི།
[English](https://github.com/buda-base/digitization-guidelines/wiki/Standards-%E0%BD%9A%E0%BD%91%E0%BC%8B%E0%BD%82%E0%BD%9E%E0%BD%B2%E0%BC%8D-%E6%95%B0%E5%AD%97%E5%8C%96%E6%A0%87#digitization-standards)   [中文](https://github.com/buda-base/digitization-guidelines/wiki/Standards-%E0%BD%9A%E0%BD%91%E0%BC%8B%E0%BD%82%E0%BD%9E%E0%BD%B2%E0%BC%8D-%E6%95%B0%E5%AD%97%E5%8C%96%E6%A0%87#%E6%95%B0%E5%AD%97%E5%8C%96%E6%A0%87%E5%87%86)

ངེད་ཚོགས་པས་[བུདྡྷ་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#buda)ལས་གཞི་ལྟར་ཁྱེད་ཀྱི་ཨང་ཅན་བཤེར་པར་ཁག་ལ་གཤམ་བཀོད་ཀྱི་ཆ་རྐྱེན་ནམ་མཚན་ཉིད་རྣམས་ལེགས་པར་ཚང་ན་བླུ་ངེས་ཡིན། [བཤེར་པར་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#scanned-imagedigital-image)རམ་དཔེ་ཆ་རེ་རེའི་པར་སྣོད་ནང་པར་སྣོད་རིགས་མི་འདྲ་བ་གཉིས་ཡོད་དགོས་ཏེ། དང་པོ། དྲ་སྤེལ་བྱེད་ཆེད་དྲ་སྤེལ་བཤེར་པར་གྱི་པར་སྣོད་དང་། གཉིས་པ། ཉར་ཚགས་ཆེད་ཡིག་ཚགས་པར་སྣོད་གཅིག་བཅས་ཡོད་དགོས། ཉར་ཚགས་བཤེར་པར་བཟོས་རྗེས། དེ་ལས་[དྲ་སྤེལ་བཤེར་པར་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#web-image)རྣམས་བཟོ་དགོས། བཤེར་པར་རིགས་དེ་གཉིས་པར་སྣོད་གཅིག་གི་ནང་ལྡུག་དགོས། བཤེར་པར་རིགས་དེ་གཉིས་ཀྱི་མིང་འདོགས་སྟངས་གཅིག་གྱུར་དང་། པར་མཐའ་གཏུབ་སྟངས།
ཡོ་འཁྱོག་མེད་པ་བཅས་ཆ་རྐྱེན་དེ་གསུམ་ངེས་པར་དུ་གཅིག་གྱུར་གྱིས་ཚང་དགོས། འོན་ཀྱང་། [བཤེར་པར་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#scanned-imagedigital-image)རིགས་དེ་གཉིས་ཀྱི་ཆེ་ཆུང་དང་[རྣམ་སྒྲིག](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#format) ཚོན་མདོག བསྡུས་ཚད་(DPI)བཅས་མི་འདྲ་བ་ཡོང་སྲོད་ལ་ཡོད་ཀྱང་ཆོག འདི་ནས་དཔེ་མཚོན་འགའ་ལ་གཟིགས་རོགས་་ (པོད་གཅིག་ཅན་གྱི་བརྩམས་ཆོས། པོད་དུ་མ་ཅན་གྱི་བརྩམས་ཆོས།)

## ༡ ཉར་ཚགས་བཤེར་པར་གྱི་དགོས་ངེས་ཆ་རྐྱེན།

| རྣམ་པ། |	ཚད་གཞི། |
| --- | --- |
| རྣམ་སྒྲིག | JPEG 2000 (.j2k), wavelets [རིགས་བསྡུས་ཚད་གཞི།](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#compression) དན་གྲངས་ཚད་གཞི་མཐོ་ཤོས། |
| གསལ་ཆ། |600 ppi/dpi |
| མདོག་རིགས་ཚབ་མཚོན། | RGB ཚོན་ལྡན་པར་རིགས་ཡིན་ན། 24-bits |
| [པིག་ཟེལ་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#pixel)གྱི་ཚད། | པོད་གཅིག་གི་པར་ཚང་མ་ཞེང་ཁ་གཅིག་མཚུངས། |
| སྤུས་ཚད། |	ཤོག་ངོས་གཅིག་ལ་པར་གཅིག པར་མཐའ་མེད་པ། བཤེར་ཐིག་རིགས་མེད་པ། དྲི་མ་ནག་ནོག་མེད་པ། |

## ༢ དྲ་སྤེལ་བཤེར་པར་ཁག་གི་དགོས་ངེས་ཆ་རྐྱེན།

| རྣམ་པ། | ཚད་གཞི། |
| --- | --- |
| རྣམ་སྒྲིག།| [ཚོན་ལྡན་བཤེར་པར་](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#color-image)ཁག་ལ་JPEG (.jpg)རྣམ་སྒྲིག་འདི་ཡིན་དགོས།, TIFF G4 སྐྱ་པར་ཁོ་ན་ཡིན་ན(.tif)དགོས། |
| [གསལ་ཆ།](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#resolution) | ཚང་མ་གཅིག་གྱུར་ཡིན་དགོས། ppi/dpi |
| མདོག་རིགས་ཚབ་མཚོན། | ཚོན་ལྡན་བཤེར་པར་རིགས་ཡིན་ན RGB 24-bits JPEG, སྐྱ་པར་རིགས་ཡིན་ན་ 1-bit TIFF |
| པིག་ཟེལ་གྱི་ཚད།	| པོད་གཅིག་གི་པར་ཚང་མ་ཞེང་ཁ་གཅིག་མཚུངས། |
| པར་གྱི་ཆེ་ཆུང་། |	པར་རེ་རེའི་ KB 400  ལས་ཆུང་བ་ཡིན་དགོས། |
| [dpi](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#dpi-dpi) | 300 ལ་བསྒྱུར་དགོས། |

##༣ པར་སྣོད་ཀྱི་ཚད་གཞི།

 📂 **ABC0001** *- བརྩམས་ཆོས་ཡིག་སྣོད་ཀྱི་མིང་དང་ད་ལྟའི་དཔེ་ཆའི་[མཁོ་སྒྲུབ་ཨང་གྲངས།](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#accession-numbers)Accession Number*

* 📄 **ALA0000.XLSX** *- [དཔེ་སྐྲུན་གནས་ཚུལ་གྱི་](https://github.com/BuddhistDigitalResourceCenter/digitization-guidelines/files/1966535/ALA0000.xlsx) Excelརེའུ་མིག*

* 📂 **ཡིག་ཚགས།** *-རྒྱུན་རིང་ཉར་ཚགས་ཐུབ་ཆེད་བཤེར་པར་ཆེན་པོ་བཟོ་བ།*

	* 📂 **01** *- པོད་དང་པོའི་ཡིག་སྣོད། པོ་ཏི་རེ་ལ་པར་སྣོད་རེ་ཡོད་དགོས།*
	
		* 🖼 **0001.j2k** *- དཔེ་ཆའི་རྒྱབ་ཤ ་JPEG2000, RGB, wavelets [རིགས་བསྡུས་ཚད་གཞི་ཡིན་དགོས།](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#compression)*
		
		* 🖼 **0002.j2k** *- འདྲ་པར་མེད་པར་ཡིག་རྐྱང་གི་བཤེར་པར་རྣམས་JPEG2000, RGB, wavelets རིགས་བསྡུས་ཚད་གཞི་ཡིན་དགོས།*
		
		* 🖼 **0003.j2k** *- ...*
		
	* 📂 **02** *- པོད་གཉིས་པའི་པར་སྣོད།*
	
		* 🖼 **0001.j2k**
		
		* 🖼 **0002.j2k**
		
	* 📁 **03** *- ...*

* 📂 **[དྲ་སྤེལ་བཤེར་པར་།](https://buddhistdigitalresourcecenter.github.io/digitization-guidelines/glossary/#web-image)** *- དྲ་སྤེལ་དང་མཉེན་ཆས་རིགས་ཀྱི་ཆེད་བཤེར་པར་ཆུང་བའི་རིགས་བཟོ་དགོས།*

	* 📂 **01**
	
		* 🖼 **0001.jpg** *- དེབ་ཀྱི་རྒྱབ་ཤ་JPEG, RGB, JPEG རིགས་བསྡུས་ཚད་གཞི།*
		
		* 🖼 **0002.tif** *- འདྲ་པར་མེད་སའི་ཡིག་རྐྱང་སྐྱ་པར་རྣམས་ G4 རིགས་བསྡུས་ཚད་གཞི།*
		
		* 🖼 **0003.tif** *- ...*
		
	* 📁 **02**
		
	* 📁 **03**

# 数字化标准
[English](https://github.com/buda-base/digitization-guidelines/wiki/Standards-%E0%BD%9A%E0%BD%91%E0%BC%8B%E0%BD%82%E0%BD%9E%E0%BD%B2%E0%BC%8D-%E6%95%B0%E5%AD%97%E5%8C%96%E6%A0%87#digitization-standards) [བོད་ཡིག](https://github.com/buda-base/digitization-guidelines/wiki/Standards-%E0%BD%9A%E0%BD%91%E0%BC%8B%E0%BD%82%E0%BD%9E%E0%BD%B2%E0%BC%8D-%E6%95%B0%E5%AD%97%E5%8C%96%E6%A0%87#%E0%BD%A8%E0%BD%84%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BD%9A%E0%BD%91%E0%BD%82%E0%BD%9E%E0%BD%B2)

目前，BUDA项目正在采购符合以下要求的佛教数字文本：

作品的图像以两种格式呈现：存档图像和网络图像。网页图像是从档案图像延伸出来的，两组图像都保存在“工作文件夹”中。这两组图像文件夹中的图像名称，裁剪和方向应该一致;而整个文件的大小、格式、颜色深浅、DPI和压缩方式可能不同。示例文件请点选这里:[单卷](haha.jpg), [多卷](haha.jpg)。

**档案图片要求**

|规格|标准|
| ------------ | ------------- |
|文件格式| JPEG 2000（**.j2k**），小波压缩，最高数据大小
|解析度| 600 ppi / dpi |
|色彩特性| RGB，24位|
|像素尺寸|宽度一致|
|画质|每面书一张图片，无边框，无扫描线，无伪影

**网页图片要求**

|规格|标准|
| ------------ | ------------- |
|文件格式|彩色页面用JPEG（**.jpg**），文字页面用TIFF G4压缩（**.tif**）
|解析度|一致的ppi / dpi |
|色彩特性| RGB 24位用JPEG，BW 1位用于TIFF |
|像素尺寸|宽度一致|
|文件大小|小于400 KB |

**文件夹结构**

📂 **AB0001** *- 以当前文本的登录号命名的工作文件夹*

* 📄 **AB0001.xlsx** *-  Excel格式的“[书目信息表](https://github.com/BuddhistDigitalResourceCenter/digitization-guidelines/files/1620907/Biblio_zh_2017.1.xlsx)”*
* 📂 **archive** *-为长期存档之大型图像*
    * 📂 **01** *- 第1卷文件夹。一卷一个文件夹*
        * 🖼 **0001.j2k** *- 封面图像用JPEG2000，RGB，小波压缩*
        * 🖼 **0002.j2k** *-  文字图像用JPEG2000，RGB，小波压缩*
        * 🖼 **0003.j2k** *-  ...*
    * 📂 **02** *- 第2卷文件夹*
        * 🖼 **0001.j2k**
        * 🖼 **0002.j2k**
    * 📁 **03** * -  ... *

* 📂 **images** *-网站和应用程序的小尺寸网络图像*
    * 📂 **01**
     * 🖼 **0001.jpg** *- 以JPEG，RGB，JPEG压缩封面图像*
        * 🖼 **0002.tif** *- 文字图像在TIFF，BW，G4压缩*
        * 🖼 **0003.tif** *-  ...*
    * 📁 **02**
	 * 📁 **03**

[Back to top](https://github.com/buda-base/digitization-guidelines/wiki/Standards-%E0%BD%9A%E0%BD%91%E0%BC%8B%E0%BD%82%E0%BD%9E%E0%BD%B2%E0%BC%8D-%E6%95%B0%E5%AD%97%E5%8C%96%E6%A0%87#digitization-standards)   [བོད་ཡིག](https://github.com/buda-base/digitization-guidelines/wiki/Standards-%E0%BD%9A%E0%BD%91%E0%BC%8B%E0%BD%82%E0%BD%9E%E0%BD%B2%E0%BC%8D-%E6%95%B0%E5%AD%97%E5%8C%96%E6%A0%87#%E0%BD%A8%E0%BD%84%E0%BD%96%E0%BD%A6%E0%BE%92%E0%BE%B1%E0%BD%B4%E0%BD%A2%E0%BD%9A%E0%BD%91%E0%BD%82%E0%BD%9E%E0%BD%B2)