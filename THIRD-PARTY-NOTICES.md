# Other software and data inside the app

The full licence texts are in the folder [licenses](licenses). They come from the installed packages on the PC where the app was built, those of LibTomMath and Intel ITT from the pages of these projects.

| What | Version | Licence | Text |
|---|---|---|---|
| Python | 3.15.2 | PSF License 2 | `Python.txt` |
| Inside Python: OpenSSL 3.5.9, bzip2, libffi, zlib, expat, libmpdec, Zstandard and others | | see the texts | `Python.txt`, `Python-software-inside.txt` |
| Tcl and Tk | 9.0.4 | Tcl/Tk licence | end of `Python.txt` |
| LibTomMath, used by Tcl | | public domain | `libtommath.txt` |
| Microsoft Visual C++ runtime | 14 | Microsoft Distributable Code | "Additional Conditions" in `Python.txt` |
| opencv-python-headless | 5.1.0.95 | MIT | `opencv-python.txt` |
| OpenCV and what it carries | 5.1.0 | Apache 2.0 and others | `OpenCV-and-what-it-carries.txt` |
| Intel ITT, inside OpenCV | 3.25.4 | BSD 3-Clause | `Intel-ITT.txt` |
| NumPy and what it carries (OpenBLAS, LAPACK, GCC runtime) | 2.5.5 | BSD 3-Clause and others | folder `NumPy-and-what-it-carries` |
| Pillow and what it carries (FreeType, HarfBuzz, libjpeg-turbo, libpng, libtiff, libwebp, libavif and others) | 13.0.0 | see the text | `Pillow-and-what-it-carries.txt` |
| pystray | 0.19.5 | LGPL 3 | `pystray-LGPL-3.txt`, `pystray-GPL-3.txt` |
| six | 1.17.0 | MIT | `six.txt` |
| PyInstaller's start program | 6.22.3 | GPL 2 or later, with an exception that allows its use in any app | `PyInstaller.txt` |

This software is based in part on the work of the Independent JPEG Group. Portions of this software are copyright The FreeType Project (www.freetype.org). All rights reserved.

## pystray (LGPL 3)

This app uses the library **pystray**, copyright (C) 2016-2022 Moses Palmér. The library and its use are covered by the GNU Lesser General Public License, version 3. It is used unchanged. Its source: <https://github.com/moses-palmer/pystray> (version 0.19.5).

You may change pystray for your own use of this app, and take the app apart to find mistakes in such a change. It is not packed inside the exe: the app loads it from the files in `_internal\pystray`. To use your own version, close the app and put your files there. An update of the app puts the original files back. If your version has files that the original does not have, the app stops updating itself.

## Rune recipes

`rune_recipes.json` is made from data of [poe2db.tw](https://poe2db.tw/us/Runeshape_Combinations), licence [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/). Changed: only runes, reward and count kept, item ids added. This file has the same licence.

## Path of Exile 2

Item names, pictures and one small cut-out of a game button belong to Grinding Gear Games. This app is not affiliated with or endorsed by Grinding Gear Games.
