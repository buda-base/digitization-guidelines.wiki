#### Benchmark test on 10 pecha pages [(files)](https://github.com/buda-base/digitization-guidelines/tree/master/docs/img/file%20size%20and%20scan%20time)
| Physical Pages     | @scan time                |        |          |
|------------------|--------------------------|--------|----------|
| (content) | format, DPI, bits, compression | total size   | duration |
| Color | Tiff, 400, 24, none           | 241MB  | 23s      |
| Color | j2k, 400, 24, wavelets        | 60.3MB | 26s      |
| BW | Tiff, 400, 24, none           | 241MB  | 23s      |
| BW | j2k, 400, 24, wavelets        | 60.3MB | 26s      |

|  | @derivation time  |  (Archive + Web)               |          |
|---|------------------------------------|-----------------|----------|
| (content)  | format, compression                            | total size            | duration |
| Color | Tiff, zip + JPEG, 60                 | 146MB + 2MB     | 7s + 3s  |
| Color | Tiff, zip + JPEG, 60                 | 60.3MB + 1.94MB | 0s + 13s |
| BW | Tiff, zip + BW, G4                   | 146MB + 970KB   | 7s + 5s  |
| BW | Tiff, zip + BW, G4                   | 60.3MB + 982KB  | 0s + 14s |

| | Final Size   | Total Time   |
|--|------------|-------------------|
| (content) | (archive+web) | (scanning & deriving) |
| Color | 148MB        | 37s               |
| Color | 62.24MB      | 39s               |
| BW | 146.97MB     | 35s               |
| BW | 61.28MB      | 40s               |