## When to apply it

If a system is professionally calibrated, [color adjustment](https://en.wikipedia.org/wiki/Color_balance) or color balande shouldn't be necessary. For smaller projects, color adjustment can be a game changer, as exemplified by this real-life example:

![original](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/TY-tuto.jpg)

![with color compensation](https://raw.githubusercontent.com/buda-base/digitization-guidelines/master/docs/img/TY-colors-tuto.jpg)

The second version is more easily legible and will give better OCR results.

## How to apply it

To apply color adjustment, there needs to be a color target in the image (such as the one in the example above). Then a software needs to recognize it and create a color profile (`.icc` file). Then an image software can take the color profile and apply on the image.

#### Example software / targets

Possible targets for color calibration include:
- QPcard
- ColorChecker SG from x-rite, or the [OpenDICE](http://www.digitizationguidelines.gov/guidelines/digitize-OpenDice.html) version

In terms of software, the open-source [Argyll](http://www.argyllcms.com/) works well, see [this tutorial](http://webstaff.itn.liu.se/~karlu20/div/howto/qpcard201_argyll.php).

#### Applying color profile

In the end of the adventure, you should get a `.icc` color profile file. You should then assign it to the archive files. Note that at that point it's best not to convert the image in that color space, but keep the original pixels and assign the color profile.