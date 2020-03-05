#### Benchmark test on 10 pecha pages [(files)](https://github.com/buda-base/digitization-guidelines/tree/master/docs/img/file%20size%20and%20scan%20time)
| Physical Pages     | @scan time                |        |          |
|------------------|--------------------------|--------|----------|
|  | format, DPI, bits, compression | total size   | duration |
| Color content    | Tiff, 400, 24, none           | 241MB  | 23s      |
| Color content    | j2k, 400, 24, wavelets        | 60.3MB | 26s      |
| BW content       | Tiff, 400, 24, none           | 241MB  | 23s      |
| BW content       | j2k, 400, 24, wavelets        | 60.3MB | 26s      |

|  | @derivation time  |  (Archive + Web)               |          |
|---|------------------------------------|-----------------|----------|
|  | format, compression                            | total size            | duration |
| Color content    | Tiff, zip + JPEG, 60                 | 146MB + 2MB     | 7s + 3s  |
| Color content    | Tiff, zip + JPEG, 60                 | 60.3MB + 1.94MB | 0s + 13s |
| BW content    | Tiff, zip + BW, G4                   | 146MB + 970KB   | 7s + 5s  |
| BW content    | Tiff, zip + BW, G4                   | 60.3MB + 982KB  | 0s + 14s |

| |  | Final Size   | Total Time   |
|--|------------|-------------------|
| | (archive+web) | (scanning & deriving) |
| Color content    | 148MB        | 37s               |
| Color content    | 62.24MB      | 39s               |
| BW content    | 146.97MB     | 35s               |
| BW content    | 61.28MB      | 40s               |