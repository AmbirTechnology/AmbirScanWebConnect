# Third-Party Notices

The AmbirScan Web Connect installers incorporate third-party open source software. The
following notices are provided in accordance with the license terms of these components.

The Windows and macOS clients use different imaging engines, so they ship different
components. The JavaScript SDK and sample code in this repository contain no third-party code.

| Component | License | Windows client | macOS client |
|-----------|---------|:--------------:|:------------:|
| [DTWAIN](#dtwain-dynarithmic-twain-library) | Apache 2.0 | ✓ | |
| [ZXing.Net](#zxingnet) | Apache 2.0 | ✓ | |
| [Tesseract OCR](#tesseract-ocr) | Apache 2.0 | ✓ | |
| [TesseractOCR for .NET](#tesseractocr-for-net) | Apache 2.0 | ✓ | |
| [Leptonica](#leptonica) | BSD 2-Clause | ✓ | |
| [OpenCV](#opencv) | Apache 2.0 | ✓ | |
| [OpenCvSharp](#opencvsharp) | Apache 2.0 | ✓ | |
| [Serilog](#serilog) | Apache 2.0 | ✓ | ✓ |
| [.NET runtime and libraries](#net-runtime-and-libraries) | MIT | ✓ | ✓ |
| [IdParser](#idparser) | MIT | ✓ | ✓ |

---

## DTWAIN (Dynarithmic TWAIN Library)

- **Project:** https://github.com/dynarithmic/twain_library
- **License:** Apache License 2.0 — see [Apache License 2.0](#apache-license-20)
- **Copyright:** Copyright (c) Dynarithmic Software
- **Shipped in:** Windows client (`dtwain32u.dll`)

Used for TWAIN scanner communication and image acquisition.

---

## ZXing.Net

- **Project:** https://github.com/micjahn/ZXing.Net
- **License:** Apache License 2.0 — see [Apache License 2.0](#apache-license-20)
- **Copyright:** Copyright (c) Michael Jahn
- **Shipped in:** Windows client (`zxing.dll`, `ZXing.Windows.Compatibility.dll`)

.NET port of the ZXing barcode image processing library. Used for barcode detection and
decoding in scanned images.

---

## Tesseract OCR

- **Project:** https://github.com/tesseract-ocr/tesseract
- **License:** Apache License 2.0 — see [Apache License 2.0](#apache-license-20)
- **Copyright:** Copyright (c) Google LLC
- **Shipped in:** Windows client (`x86\tesseract55.dll`, `x64\tesseract55.dll`, `tessdata\`)

Open source OCR engine. Used for optical character recognition on scanned images.

---

## TesseractOCR for .NET

- **Project:** https://github.com/Sicos1977/TesseractOCR
- **License:** Apache License 2.0 — see [Apache License 2.0](#apache-license-20)
- **Copyright:** Copyright 2012-2021 Charles Weld - Copyright 2021-2023 Kees van Spelde
- **Shipped in:** Windows client (`TesseractOCR.dll`)

.NET wrapper used to call the Tesseract OCR engine.

---

## Leptonica

- **Project:** https://github.com/DanBloomberg/leptonica
- **License:** BSD 2-Clause (text below)
- **Shipped in:** Windows client (`x86\leptonica-1.85.0.dll`, `x64\leptonica-1.85.0.dll`)

Image processing library used by Tesseract OCR.

```
Copyright (C) 2001-2020 Leptonica.  All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:
1. Redistributions of source code must retain the above copyright
   notice, this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above
   copyright notice, this list of conditions and the following
   disclaimer in the documentation and/or other materials
   provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
``AS IS'' AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED.  IN NO EVENT SHALL ANY
CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO,
PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY
OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

## OpenCV

- **Project:** https://github.com/opencv/opencv
- **License:** Apache License 2.0 — see [Apache License 2.0](#apache-license-20)
- **Copyright:** Copyright (c) OpenCV contributors
- **Shipped in:** Windows client (compiled into `OpenCvSharpExtern.dll`)

Computer vision library (version 4.9.0) used for image preprocessing before barcode decoding.

---

## OpenCvSharp

- **Project:** https://github.com/shimat/opencvsharp
- **License:** Apache License 2.0 — see [Apache License 2.0](#apache-license-20)
- **Copyright:** Copyright 2008-2020 shimat
- **Shipped in:** Windows client (`OpenCvSharp.dll`, `OpenCvSharp.Extensions.dll`, `OpenCvSharpExtern.dll`)

.NET wrapper for OpenCV.

---

## Serilog

- **Project:** https://serilog.net
- **License:** Apache License 2.0 — see [Apache License 2.0](#apache-license-20)
- **Copyright:** Copyright © Serilog Contributors
- **Shipped in:** Windows client and macOS client (`Serilog.dll` and `Serilog.*.dll`)

Structured logging library, including its hosting, configuration, formatting and sink
packages. `Serilog.Sinks.EventLog` (Windows client) is by Jeremy Clarke and Fabian Wetzel.

---

## .NET Runtime and Libraries

- **Project:** https://github.com/dotnet/runtime
- **License:** MIT License (text below)
- **Shipped in:** Windows client and macOS client (the self-contained .NET runtime and
  `Microsoft.*` / `System.*` libraries)

```
The MIT License (MIT)

Copyright (c) .NET Foundation and Contributors

All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## IdParser

- **Project:** https://github.com/c0shea/IdParser
- **License:** MIT License (text below)
- **Shipped in:** Windows client and macOS client (compiled into `ASWCN.ScannerBridge.IDCard.dll`)

Parses AAMVA-compliant driver's license and ID card barcodes.

```
MIT License

Copyright (c) 2016 Connor O'Shea

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## License Texts

### Apache License 2.0

```
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```
