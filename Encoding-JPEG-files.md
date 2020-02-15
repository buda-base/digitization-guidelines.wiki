# Encoding JPEG files

This page is a summary of advises for encoding JPEG files for the web folder. It is in no way a complete guide and self experimentation is necessary.

## General guidelines


#### Re-encoding

Note that under normal conditions, opening a JPEG and reencoding it (even with higher quality) is a lossy operation and should be avoided at all cost.

## Options

##### [Subsampling](https://en.wikipedia.org/wiki/Chroma_subsampling)

- for remarkable or difficult to read artefacts, choose `4:4:4 (1x1, 1x1, 1x1)` 
- for unremarkable readable artefacts, check if `4:2:2 (2x2, 1x1, 1x1)` (lesser quality but smaller size) makes a noticeable difference

#### [Progressive/Interlacing](https://en.wikipedia.org/wiki/Interlacing_(bitmaps))

This feature is not important for images served by BDRC per se, but it makes images (above 10kB) smaller and thus it is necessary to apply it.

#### pixel dimensions

Having a pixel size that is a multiple of 16 in both directions can help rotate, resize, etc. in a more efficient and lossless way. This is not a requirement but it can help. (TODO: put that in the archive images stuff.)

## optimization


