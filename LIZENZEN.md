# Lizenzen
Inoffizielles Fan-Projekt. Nicht verbunden mit Electronic Arts oder Westwood, nicht von ihnen unterstützt. „Lands of Lore“ gehört den jeweiligen Rechteinhabern.
Das Spiel selbst ist nicht enthalten. Nötig ist eine eigene, gekaufte Fassung (GOG, deutsch oder englisch). Hochgerechnete Texturen entstehen nur auf dem eigenen PC und dürfen nicht weitergegeben werden.

## In diesem Paket
| Was | Herkunft | Lizenz |
|---|---|---|
| Programme, Setup und Renderer | dieses Projekt | MIT, siehe LICENSE im Repository |
| Fotos und Modelle für Stein, Holz, Boden, Pflanzen | Poly Haven und ambientCG, Liste in QUELLEN.tsv | CC0 1.0 |
| Fotos für Mauern, Böden und Fels (`Stoffe/Flaechen`), Buchrücken | Poly Haven und ambientCG, Liste in QUELLEN.tsv | CC0 1.0 |
| Zwei Gemälde: Bronzino „Bildnis eines jungen Mannes“, Géricault „Offizier der Gardejäger“ | Metropolitan Museum of Art (Open Access); Foto von Wilfredo Rafael Rodriguez Hernandez, Wikimedia Commons | CC0 1.0 |
| Foto der Erde, Raumsonde Galileo, 1990 (ARC-1990-AC91-2008) | NASA. Die NASA unterstützt dieses Projekt nicht. | kein Urheberrecht nach den Bildregeln der NASA, nicht CC0 |
| Gemalte Seiten neben dem Menübild (`menue_rand.bin`) | dieses Projekt, mit dem Bildmodell RealVisXL V5.0 gemalt, in Farbe und Stimmung an das Menü des Spiels angelehnt. Enthält kein Originalbild | kein CC0; das Modell steht unter CreativeML OpenRAIL++-M, dessen Hersteller an den Ergebnissen keine Rechte beansprucht |
| Modelle zum Hochrechnen (4x-PBRify), hier im ONNX-Format | PBRify_Remix von Kim2091 | CC0 1.0 |
| Videodekoder dav1d 1.5.5, fest im Renderer (`glide2x.dll`). Spielt nur Filme im Ordner `HDFilme` ab, die diese Fassung nicht enthält | VideoLAN und dav1d-Autoren, downloads.videolan.org | BSD-2-Clause, Text unten |
| Wissen über die Dateiformate des Spiels | KForestland/Lands-of-lore-3-re | MIT, Text unten |

Das Material heißt im Paket wie seine CC0-Quelle. Wo im Programmcode noch das Wort „fab“ steht, ist das nur ein alter interner Name für „mit neuem Material ersetzt“. Material aus dem Fab-Marktplatz ist nicht enthalten.

## Lädt das Setup beim jeweiligen Hersteller
| Was | Von | Lizenz |
|---|---|---|
| Python | python.org (Windows), python-build-standalone (Linux) | PSF-Lizenz und Lizenzen der enthaltenen Bibliotheken |
| ONNX Runtime | PyPI, Microsoft | MIT |
| NumPy | PyPI | BSD-3-Clause |
| Pillow | PyPI | MIT-CMU |
| OpenCV (headless) | PyPI | Apache-2.0, enthält FFmpeg unter LGPL-2.1 |
| FlatBuffers, Packaging, Protobuf | PyPI | Apache-2.0, Apache-2.0 oder BSD, BSD-3-Clause |

## KForestland/Lands-of-lore-3-re
```
MIT License

Copyright (c) 2026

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

## dav1d
```
Copyright © 2018-2025, VideoLAN and dav1d authors
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
