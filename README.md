# sabiluna-content

Downloadable content files for the Sabiluna app. The app bundles only an index (`manifest.json`); it downloads the
files listed there on request and checks each file's size and SHA-256 before using it.

## Mushaf page images (release `mushaf-v1`)

Scanned Indo-Pak mushafs, read page by page in the app's Quran reader.

| Edition | Publisher, as printed on the scan | Pages | Files |
| --- | --- | --- | --- |
| 16 line | Taj Company Limited, Lahore, Karachi, Rawalpindi, Peshawar | 1–558 (Quran 2–549) | `16_line-01.sbpk`, `16_line-02.sbpk` |
| 9 line | Gaba Sons, Urdu Manzil, Urdu Bazar, Karachi | 1–1891 (Quran 1–1890) | `9_line-01.sbpk` to `9_line-05.sbpk` |

All rights in the printed editions remain with their publishers.

Each `.sbpk` file is a page pack: the 8 bytes `SBPAGES1`, the first page and the page count (unsigned 32-bit
little-endian), then each page's offset and length (the same), then the pages as lossless black-and-white WebP
images at the scans' own resolution. Page numbers are the ones printed on the pages.
