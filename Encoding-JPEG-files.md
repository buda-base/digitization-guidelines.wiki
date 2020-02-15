This page is a summary of advises for encoding JPEG files for the web folder. It is in no way a complete guide and self experimentation is necessary.

## General guidelines

The main goal of this operation is to compress the archival image so that it fits the size of the images in the web folder according to the standards. To accomplish this, two aspects are important:
- tuning the *quality*, *subsampling* (see below) and *smoothing* (if available) values when saving the image
- downsize the image dimensions (see [below](#pixel-dimensions-downsizing) for dpi caveat)
- choosing the right compression mechanisms (which are described in further sections)

There is no rule that can be applied in all cases, but a reasonable workflow can be:
- experiment with the *quality*, *smoothing* and *sub-sampling* values until you find a point where the quality is visibly affected
- at this point, export the image with full optimization (see below) and see if it fits the standard value of size (in kB)
- if it does not, downsize the image dimensions and try again from the beginning

##### [SSIM evaluation](https://en.wikipedia.org/wiki/Structural_similarity)

In case you want to evaluate how much lossy your settings are, some automatic evaluations mechanisms can be used, such as [SSIM](https://en.wikipedia.org/wiki/Structural_similarity). These standards are criticized for not representing the human experience correctly, but can be a starting point nonetheless, and can help automatize the process. These measures are very easy to get in different ways (Python, imagemagick, etc.). It's impossible to give a standard of SSIM value, but 0.95 can be an example of target to have in mind.

##### Re-encoding

Note that under normal conditions, opening a JPEG and re-encoding it (even with higher quality) is a lossy operation and should be avoided at all cost. One exception is the optimization encoding which is lossless.

## Options

##### [Subsampling](https://en.wikipedia.org/wiki/Chroma_subsampling)

- for remarkable or difficult to read artefacts, choose `4:4:4 (1x1, 1x1, 1x1)` 
- for unremarkable readable artefacts, check if `4:2:2 (2x2, 1x1, 1x1)` (lesser quality but smaller size) makes a noticeable difference

##### [Progressive/Interlacing](https://en.wikipedia.org/wiki/Interlacing_(bitmaps))

This feature is not important for images served by BDRC per se, but it makes images (above 10kB) smaller and thus it is necessary to apply it.

#### pixel dimensions (downsizing)

When downsizing you need to make sure that the software you are using also downsizes the dpi, so that it continues to correspond to the [artefactual dpi](https://github.com/buda-base/digitization-guidelines/wiki/Including-Original-DPI). Some software might do it automatically but not all, so great attention must be given to this important detail.

Note that you should downscale all the images in a volume by the same factor (if possible), so that the experience is coherent in an image viewer.

Finally, having a pixel size that is a multiple of 16 in both directions can help future operations. This is an optional requirement.

#### color profile conversion

If the image is not in the final color profile for web images (`sRGB` for color images, `Gray Gamma 2.2` for grayscale images), convert it using the intent:
- `Perceptual` if the artefact contains very strong colors
- `Relative colorimetry` otherwise

This has the consequence of making the image size significantly (50%) larger in some cases. If your project falls in one of these cases, it's probably not worth converting unless the difference in quality is worth.

#### simple options
- do not use arithmetic encoding (not supported by web browsers)
- do not record a thumbnail in the metadata
- keep all metadata of the original (including EXIF, XMP and IPTC), except the thumbnail
- use the *Floating* DCT method
- do not save restart markers
- embed the color profile

## Optimization

Optimization is a matter than can be complex. In its most simple form, it is an option in a software that exports JPG. It basically makes the JPG smaller in a lossless way, at the cost of some processing time during encoding. Web images must be optimized.

The main issue is that not all software use the same libraries and thus have varying optimization performances. The best of them at the time when this article is written is the [mozjpeg library](https://github.com/mozilla/mozjpeg). It has a `jpegtrans` command line tool that can re-encode any jpg with better optimization (note that unlike regular encoding discussed earlier, this operation can be done several times without any loss). If you're sending images to BDRC, please use mozjpeg, it will save about 5 to 10% size, and will:
- improve the user experience in places where internet connection (or peering to the US) is not good
- save BDRC some architecture expenses
- save some electricity in the cloud, and thus generate more eco-friendy images
