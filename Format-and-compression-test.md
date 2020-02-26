### Format tests for TIFF, JPEG, J2K

Here are a few tests illustrating the quality variations occurring as a result of different format settings at scanning time and after conversion. The aim of this test is to determine if JPEG2000 is a good archive quality choice, and whether scanning should be done at 400 DPI or at 600 DPI.

Using JPEG2000, color, 600 DPI as a single scan-time format could spare us a lot of downstream image processing work. The distribution quality binary G4 TIFF images for text, and the JPEG for color could be derived from these images with scripts.

The test were done using a Fujitsu fi-7160 scanner, and [XNView MP](https://www.xnview.com/en/xnviewmp/) for conversion. Although cameras don’t usually create j2k or jp2 files, it makes sense to take the fi scanner as a reference, since the bulk of the scanning will and should be done with it.

### Final Recommendation

* Archival Format = JPG2K 600DPI
* Web Derivative = TIFF G4 for 1-bit and JPG for 24-bit

### References
* [Technical Guidelines for Digitizing Cultural Heritage Materials](http://www.digitizationguidelines.gov/guidelines/FADGI%20Federal%20%20Agencies%20Digital%20Guidelines%20Initiative-2016%20Final_rev1.pdf)
* [Discover Digital Libraries](https://drive.google.com/file/d/0B4ij7D6BeYdKWkF4T1VQQXpkcGM/view)


### A) Scan-time TIFF (JPEG compression) after Conversion to B&W, TIFF(G4 compression)
<table>
<tr>
    <td colspan="2">Scan-time TIFF (JPEG compression)</td>
    <td colspan="2">After Conversion to B&W, TIFF(G4 compression)</td>
  </tr>
  <tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/018.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/046.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/039.png" height="170" width="220" > </td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/058.png" height="170" width="220" ></td>
  </tr>
  <tr>
    <td>Tiff; rgb; 600; 3.77 MB</td>
    <td>Tiff; rgb; 400; 1.60 MB</td>
    <td>Tiff; B&W; 600; 241.02 KB</td>
    <td>Tiff; B&W; 400; 212.12 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/071.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/033.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/069.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/025.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>Tiff; rgb; 600; 1.41 MB</td>
    <td>Tiff; rgb; 400; 814.26 KB</td>
    <td>Tiff; B&W; 600; 241.02 KB</td>
    <td>Tiff; B&W; 400; 212.12 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/05.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/021.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/026.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/044.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>Tiff; grey; 600; 4.23 MB</td>
    <td>Tiff; grey; 400; 1.7 MB</td>
    <td>Tiff; B&W; 600; 241.02 KB</td>
    <td>Tiff; B&W; 400; 124.48 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/030.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/010.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/017.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/054.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>Tiff; grey; 600; 1.45 MB</td>
    <td>Tiff; grey; 400; 835.72 KB</td>
    <td>Tiff; B&W; 600; 108.77 KB</td>
    <td>Tiff; B&W; 400; 64.90 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/079.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/062.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/060.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/059.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>Tiff; B&W; 600; 1.69 MB</td>
    <td>Tiff; B&W; 400; 1.33 MB</td>
    <td>Tiff; B&W; 600; 207.65 KB</td>
    <td>Tiff; B&W; 600; 260.46 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/065.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/016.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/051.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/078.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>Tiff; B&W; 600; 1.67 MB</td>
    <td>Tiff;&nbsp;B&W; 400; 973.45 KB</td>
    <td>Tiff; B&W; 600; 108.77 KB</td>
    <td>Tiff; B&W; 600; 64.90 KB</td>
  </tr>
<table>



### B) Scan-time JPEG after Conversion to B&W, TIFF (G4 compression)

<table>
<tr>
    <td colspan="2">Scan-time JPEG </td>
    <td colspan="2">After Conversion to B&W, TIFF (G4 compression)</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/029.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/041.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/070.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/031.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>JPEG; rgb; 600; 3.77 MB</td>
    <td>JPEG; rgb; 400; 3.77 MB</td>
    <td>Tiff; B&W; 600; 501.92 KB</td>
    <td>Tiff; B&W; 600; 215.27 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/056.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/047.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/014.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/074.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>JPEG; rgb; 600; 3.47 MB</td>
    <td>JPEG; rgb; 400; 2.15 MB</td>
    <td>Tiff; B&W; 600; 71.95 KB</td>
    <td>Tiff; B&W; 400; 43.77 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/040.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/07.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/063.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/012.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>JPEG; GS; 600; 10.40 MB</td>
    <td>JPEG; GS; 400; 4.0 5 MB</td>
    <td>Tiff; B&W; 600; 501.92 KB</td>
    <td>Tiff; B&W; 400; 117.68 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/038.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/050.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/020.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/019.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>JPEG; GS; 600; 4.14 MB</td>
    <td>Tiff; GS; 400; 2.15 MB</td>
    <td>Tiff; B&W; 600; 71.95 KB</td>
    <td>Tiff; B&W; 400; 44.90 KB</td>
  </tr>
</table>


### C) Scan-time J2K (JPEG 2000), after Conversion to B&W, TIFF (G4 compression)

<table>
<tr>
    <td colspan="2">Scan-time J2K (JPEG 2000) </td>
    <td colspan="2">After Conversion to B&W, TIFF (G4 compression)</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/052.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/049.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/045.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/032.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; &nbsp;rgb; 600; 2.33 MB</td>
    <td>J2K; rgb; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 432.49 KB</td>
    <td>Tiff; B&W; 600; 105.12 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/06.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/03.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/015.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/01.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; rgb; 600; 2.33 MB</td>
    <td>J2K; rgb; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 71.48 KB</td>
    <td>Tiff; B&W; 400; 43.51 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/04.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/043.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/075.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/023.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; GS; 600; 2.33 MB</td>
    <td>J2K; GS; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 228.17 KB</td>
    <td>Tiff; B&W; 400; 205.12 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/061.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/09.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/035.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/022.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; GS; 600; 2.33 MB</td>
    <td>J2K; GS; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 72.54 KB</td>
    <td>Tiff; B&W; 400; 44.25 KB</td>
  </tr>
</table>

### D) Scan-time TIFF (packbit compression), After Conversion to B&W, TIFF (G4 compression)

<table>
<tr>
    <td colspan="2">Scan-time TIFF (packbit compression) </td>
    <td colspan="2">After Conversion to B&W, TIFF (G4 compression)</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/067.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/064.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/066.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/073.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>Tiff; &nbsp;rgb; 600; 46.47 MB</td>
    <td>Tiff; rgb; 400; 20.07 MB</td>
    <td>Tiff; B&W; 600; 486.84 KB</td>
    <td>Tiff; B&W; 600; 213.53 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/068.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/036.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/013.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/034.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>Tiff; rgb; 600; 24.91 MB</td>
    <td>Tiff; rgb; 400; 11.91 MB</td>
    <td>Tiff; B&W; 600; 72.40 KB</td>
    <td>Tiff; B&W; 400; 43.78 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/028.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/055.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/08.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/076.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>Tiff; GS; 600; 28.90 MB</td>
    <td>Tiff; GS; 400; 10.95 MB</td>
    <td>Tiff; B&W; 600; 230.59 KB</td>
    <td>Tiff; B&W; 400; 123.30 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/042.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/080.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/057.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/053.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>Tiff; GS; 600; 16.85 MB </td>
    <td>Tiff; GS; 400; 7.05 MB</td>
    <td>Tiff; B&W; 600; 73.54 KB</td>
    <td>Tiff; B&W; 400; 44.75 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/048.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/027.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/077.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/037.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>Tiff; rgb; 600; 10.95 &nbsp;MB</td>
    <td>Tiff; GS; 400; 1.42 MB</td>
    <td>Tiff; B&W; 600; 73.54 KB</td>
    <td>Tiff; B&W; 400; 33.18 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/02.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/24.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/072.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/011.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>Tiff; rgb; 600; 1.53 MB</td>
    <td>Tiff; GS; 400; 785.71 KB</td>
    <td>Tiff; B&W; 600; 74.62 KB</td>
    <td>Tiff; B&W; 400; 33.18 KB</td>
  </tr>
</table>

### E) Scan-time TIFF(JPEG Compression) after Conversion to B&W, TIFF (G4 compression)

<table>
<tr>
    <td colspan="2">Scan-time་JPEG </td>
    <td colspan="2">After Conversion to B&W, TIFF (G4 compression)</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/052.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/049.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/045.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/032.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; &nbsp;rgb; 600; 2.33 MB</td>
    <td>J2K; rgb; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 432.49 KB</td>
    <td>Tiff; B&W; 600; 105.12 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/06.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/03.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/015.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/01.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; rgb; 600; 2.33 MB</td>
    <td>J2K; rgb; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 71.48 KB</td>
    <td>Tiff; B&W; 400; 43.51 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/04.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/043.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/075.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/023.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; GS; 600; 2.33 MB</td>
    <td>J2K; GS; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 228.17 KB</td>
    <td>Tiff; B&W; 400; 205.12 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/061.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/09.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/035.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/022.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; GS; 600; 2.33 MB</td>
    <td>J2K; GS; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 72.54 KB</td>
    <td>Tiff; B&W; 400; 44.25 KB</td>
  </tr>
</table>

### E) Scan-time TIFF(JPEG Compression) after Conversion to B&W, TIFF (G4 compression)

<table>
<tr>
    <td colspan="2">Scan-time TIFF(JPEG Compression) 24bit </td>
    <td colspan="2">After Conversion to B&W, TIFF (G4 compression)</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression%20test/BW01.tif" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/049.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/045.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/032.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; &nbsp;rgb; 600; 2.33 MB</td>
    <td>J2K; rgb; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 432.49 KB</td>
    <td>Tiff; B&W; 600; 105.12 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/06.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/03.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/015.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/01.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; rgb; 600; 2.33 MB</td>
    <td>J2K; rgb; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 71.48 KB</td>
    <td>Tiff; B&W; 400; 43.51 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/04.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/043.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/075.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/023.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; GS; 600; 2.33 MB</td>
    <td>J2K; GS; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 228.17 KB</td>
    <td>Tiff; B&W; 400; 205.12 KB</td>
  </tr>
<tr>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/061.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/09.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/035.png" height="170" width="220" ></td>
    <td><img src="https://github.com/buda-base/digitization-guidelines/blob/master/docs/img/Format%20and%20compression/022.png" height="170" width="220" ></td>
  </tr>
<tr>
    <td>J2K; GS; 600; 2.33 MB</td>
    <td>J2K; GS; 400; 1.04 MB</td>
    <td>Tiff; B&W; 600; 72.54 KB</td>
    <td>Tiff; B&W; 400; 44.25 KB</td>
  </tr>
</table>