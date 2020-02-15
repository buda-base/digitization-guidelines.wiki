This page describes how to compute and include the *artefactual dpi* in an image taken by a camera. What we mean here by *artefactual dpi* is the number of dots (pixels) of the picture per inch of the original artefact.

Note that computing the original dpi of a picture only makes sense in the context of a picture of a flat artefact and, due to optical distortion, it's always an approximation because the artefactual dpi can differ slightly from one area of the picture to another. It is nonetheless a useful indication of the quality of the picture and can help assess its quality.

This is mostly irrelevant for flat scanners because they compute and record the original dpi already, but this might be relevant in some cases for microfilms. 

## Computing the artefactual dpi

The only way to accurately compute the artefactual dpi is on images that contain a length reference, for instance a ruler target. In that case the computation is relatively trivial:
- choose a measure on the length reference (if possible of a size similar to the artefact), convert it into inches
- count the number of pixels of the picture between the two points of the measure
- divide the second by the first

For example, if you have a measure of 10cm on your picture, and there are 1200 pixels between the two points of the 10cm ruler:
- `10cm` = `3,941in`
- `1200 dots` / `3.94in` = `304.56 dpi`

## recording the artefactual dpi

Once you have a value, it can be set in any image processing tool, or `imagemagick` (see the *density* chapter of the [manual](http://www.imagemagick.org/Usage/basics/#density), containing a warning for Photoshop).