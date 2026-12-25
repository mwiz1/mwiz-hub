MWIZ Hub
========

البرنامج مجاني. وداخله برامج ومكتبات مفتوحة المصدر، كل وحدة لأصحابها وبترخيصها. نشكرهم، وهذه أسماؤهم.
MWIZ Hub is free to use. It includes the open source software listed below. Each part belongs to its authors and keeps its own license.


FFmpeg 9.1                                                    GPL-3.0
  ffmpeg.exe is a separate program. MWIZ Hub starts it as its own process and does not link to it.
  Build:    https://www.gyan.dev/ffmpeg/builds/  (9.1-full_build, unmodified)
  Source:   https://github.com/FFmpeg/FFmpeg/commit/74e4393595
  Also:     https://ffmpeg.org/releases/
  License:  FFmpeg.txt
  You can replace ffmpeg.exe in the MWIZ Hub folder with any other build.

Qt 6 and Qt for Python (PySide6, Shiboken6)                   LGPL-3.0
  Loaded as separate DLL files in _internal\PySide6 and _internal\shiboken6. You can replace them with your own build of the same version.
  Source:   https://download.qt.io/official_releases/
  License:  Qt.txt, LGPL-3.0.txt, and GPL-3.0 (the same text as in FFmpeg.txt)

Deno                                                          MIT
  deno.exe is a separate program, used by yt-dlp to read YouTube pages.
  Source:   https://github.com/denoland/deno
  License:  Deno.txt

Battery Hub                                                   MIT
  Device ids and battery protocols for wireless mice and headsets.
  License:  battery-hub.txt

Speech models by OpenAI Whisper (converted by SYSTRAN)        MIT
  Not included. Downloaded only when you ask for captions of a video without captions.

Sounds
  takbir.wav: "The Adhan - Muslim Call to Prayer" by Aaqib Azeez, Wikimedia Commons, CC0 1.0 (public domain). Shortened.
  The other sounds were made for MWIZ Hub.

Python and libraries (full texts in Libraries.txt)
  anyio 4.16.0  (MIT)
  beautifulsoup4 4.15.0  (MIT License)
  brotli 1.2.1  (MIT)
  certifi 2026.11.20  (MPL-2.0)
  cffi 2.1.1  (MIT-0)
  charset-normalizer 3.5.3  (MIT)
  click 8.5.1  (BSD-3-Clause)
  colorama 0.4.6  (BSD License)
  comtypes 1.5.0  (MIT)
  cryptography 51.0.1  (Apache-2.0 OR BSD-3-Clause)
  ctranslate2 4.9.4  (MIT)
  curl_cffi 0.17.1  (MIT)
  deep-translator 1.11.4  (MIT)
  et_xmlfile 2.0.0  (MIT)
  faster-whisper 1.2.1  (MIT)
  filelock 4.7.0  (MIT)
  fsspec 2026.9.0  (BSD-3-Clause)
  h11 0.16.0  (MIT)
  httpcore2 2.18.1  (BSD-3-Clause)
  httpx2 2.18.1  (BSD-3-Clause)
  huggingface_hub 2.8.0  (Apache-2.0)
  idna 3.22  (BSD-3-Clause)
  lxml 6.2.1  (BSD-3-Clause)
  numpy 2.5.5  (BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0)
  onnxruntime 1.32.0  (MIT License)
  openpyxl 3.1.5  (MIT)
  packaging 26.4  (Apache-2.0 OR BSD-2-Clause)
  pdfminer.six 20260107  (MIT)
  pdfplumber 0.11.11  (MIT License)
  pikepdf 10.18.5  (MPL-2.0)
  pillow 13.0.0  (MIT-CMU)
  psutil 7.2.2  (BSD-3-Clause)
  pycparser 3.12  (BSD-3-Clause)
  pycryptodomex 3.24.2  (BSD, Public Domain)
  pypdfium2 5.16.0  (BSD-3-Clause, Apache-2.0, dependency licenses)
  PySide6_Essentials 6.12.1  (LGPL-3.0-only)
  python-docx 1.2.0  (MIT)
  python-pptx 1.0.2  (MIT)
  PyYAML 6.0.5  (MIT)
  requests 2.34.2  (Apache-2.0)
  segno 1.6.6  (BSD License)
  shiboken6 6.12.1  (LGPL-3.0-only)
  sounddevice 0.5.6  (MIT)
  soupsieve 4.1.6  (MIT)
  tokenizers 0.23.3  (Apache-2.0)
  tqdm 4.70.2  (MPL-2.0 AND MIT)
  truststore 0.10.5  (MIT)
  typing_extensions 4.16.0  (PSF-2.0)
  uiautomation 2.0.29  (Apache 2.0)
  urllib3 2.8.1  (MIT)
  websockets 17.4  (BSD-3-Clause)
  winrt-runtime 4.2.1  (MIT)
  winrt-Windows.Foundation 10.0.28000.3231  (MIT)
  winrt-Windows.Foundation.Collections 10.0.28000.3231  (MIT)
  winrt-Windows.Globalization 10.0.28000.3231  (MIT)
  winrt-Windows.Graphics.Imaging 10.0.28000.3231  (MIT)
  winrt-Windows.Media.Ocr 10.0.28000.3231  (MIT)
  winrt-Windows.Networking 10.0.28000.3231  (MIT)
  winrt-Windows.Networking.Connectivity 10.0.28000.3231  (MIT)
  winrt-Windows.Storage.Streams 10.0.28000.3231  (MIT)
  xlsxwriter 3.3.7  (BSD-2-Clause)
  yt-dlp 2026.12.12  (Unlicense)
  yt-dlp-ejs 0.9.0  (Unlicense AND MIT AND ISC)


None of these projects made, reviewed or endorse MWIZ Hub.
