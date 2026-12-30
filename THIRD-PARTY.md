# Third-party components

The licence of everything here allows commercial use. Check each licence again before you sell a product built on them, and read the note
on training data below: a licence on a model file does not settle every question about the pictures it learned from.

| Component | Used for | Licence |
| --- | --- | --- |
| YuNet (`models/face_detection_yunet_2023mar.onnx`) | Finding faces | MIT, (c) 2020 Shiqi Yu |
| AdaFace IR-50 (`models/face_recognition_adaface_ir50.onnx`) | Face fingerprints | MIT, (c) 2022 Minchul Kim; ONNX file from github.com/yakhyo/adaface-onnx (MIT), changed as described in `make/README.md` |
| TinyCLIP ViT-40M/32 (`models/look_tinyclip_40m32.onnx`, `tidyvault/looks.npz`) | What a picture shows | MIT, (c) Microsoft |
| open_nsfw (`models/private_open_nsfw.onnx`) | A second opinion on nude pictures | BSD 2-Clause, (c) 2016 Yahoo Inc.; weights as published with github.com/bhky/opennsfw2 (MIT) |
| Omnilingual ASR 300M CTC (`models/listen_omnilingual_300m.onnx`, `models/listen_omnilingual_tokens.txt`) | Writing down what is said in recordings | Apache 2.0, (c) Meta Platforms; ONNX file as published by the sherpa-onnx project (Apache 2.0) |
| PP-OCRv6 small (`models/PP-OCRv6_det_small.onnx`, `models/PP-OCRv6_rec_small.onnx`) | Finding and reading text | Apache 2.0, PaddlePaddle authors; ONNX files as shipped with RapidOCR 3.10.1 |
| Python 3.12.16 (`python`), built by conda-forge | Running the app | Python Software Foundation License 2, `python/LICENSE_PYTHON.txt` |
| Libraries beside it (`python`): OpenSSL 3.6.5, SQLite 3.55.0, libffi, zlib, bzip2, XZ (liblzma), Expat | Parts of Python | Apache 2.0; public domain; MIT; zlib; bzip2; 0BSD; MIT. Texts in `python/LICENCES.txt` |
| Microsoft Visual C++ runtime (`python/vcruntime140.dll` and others) | Needed by Python and the libraries | Microsoft Visual C++ Redistributable terms: may be shipped as part of an application |
| ONNX Runtime 1.32.0 (`lib312`) | Running all models on the processor | MIT, (c) Microsoft |
| ONNX Runtime DirectML 1.24.4 (`libgpu312`) | Faces, pictures and text on the graphics card | MIT, (c) Microsoft |
| DirectML (`DirectML.dll` inside `libgpu312`) | The graphics card part of the line above | Microsoft Software License Terms for DirectML, see below |
| libsndfile 1.2.2 (`lib/sound/libsndfile_x64.dll`) | Opening voice notes and recordings | LGPL 2.1 or later, loaded as a separate file. The codecs inside (FLAC, Ogg, Opus, Vorbis: BSD; LAME, mpg123: LGPL) are listed in `lib/sound/LICENCES.md` |
| GeoNames (`tidyvault/places.npz`) | Names of towns for the place notes of photos | CC BY 4.0, geonames.org. The town list is shortened and rearranged |
| OpenCV 5.1.0 | Reading and resizing pictures, video frames | Apache 2.0; its FFmpeg part is LGPL 2.1 (dynamically linked) |
| NumPy | Maths | BSD 3-Clause |
| Pillow | Opening images | MIT-CMU (HPND) |
| pillow-heif / libheif | iPhone HEIC photos | BSD 3-Clause / LGPL 3 (dynamically linked) |
| pypdf | PDF text | BSD 3-Clause |
| tinytag | Song tags | MIT |
| Manrope typeface (`tidyvault/web/fonts`) | Interface font | SIL Open Font License 1.1 |

**No longer included since 1.4:** the SFace model.

**Training data.** The face model learned from public research collections of photos of well-known people, TinyCLIP from pictures with captions
found on the web (LAION-400M). Their makers publish the finished models under the licences above, for any use. The collections themselves have
terms of their own, often for research only, and what that means for a model is not settled everywhere. Before you **sell** Organice, have a
lawyer look at these two. This is information, not legal advice.

**DirectML** is free but not open source. Its terms allow an application to ship the file as a part of itself, on Windows. They do not allow
offering the file on its own, removing Microsoft's notices or taking it apart. Terms: nuget.org/packages/Microsoft.AI.DirectML, version
1.15.4, License. To ship Organice without it, delete `libgpu312`: the processor then does all the work.

**GeoNames** asks to be named. Organice does that on the About line in Settings and here.

**Usage reports.** The official Windows builds of ONNX Runtime pass usage events to Windows unless told otherwise. Organice switches this off
as soon as the library is loaded (`tidyvault/runtime.py`).

SHA-256 of the model files:

- `face_detection_yunet_2023mar.onnx`: `8f2383e4dd3cfbb4553ea8718107fc0423210dc964f9f4280604804ed2552fa4`
- `face_recognition_adaface_ir50.onnx`: `3391b39da469849c89529781859fd5b67222a4ea9b128ecaf2982faaa19d15ea`
- `look_tinyclip_40m32.onnx`: `7f8118ae26048a6d39ba45c12a6849ffa26fad0e6a6a8e4bd0b2d471d27ae1e1`
- `private_open_nsfw.onnx`: `21f86ed711eb80ad19cb241b51ec36fb86030914a6195cde9c6f8d8d90adf262`
- `listen_omnilingual_300m.onnx`: `e3042b2f3b3ef0af2211bf99d2b4bf94a21f5ac0e9898827e7dd6d003a860e91`
- `listen_omnilingual_tokens.txt`: `7d99997ef207ff14c2cfe825f2aa037528ea250113cc3c6392bfe49326884ba6`
- `PP-OCRv6_det_small.onnx`: `090f04abcd9d9a7498bc4ebf677e4cb9bdce1fe4197ddb7e529f1ef44e1ff94f`
- `PP-OCRv6_rec_small.onnx`: `6f327246b50388f3c176ae304bd95767ea6dc0c9ae92153ef8cbe210b3c14884`
- `libsndfile_x64.dll`: `22518c16f9d13eda5ae5adf999c4740d7d16cc2d6b178b36dd4ac2f759a38559`

The InsightFace `buffalo_l` model used by some other tools is licensed for non-commercial research only, so it is deliberately not used here.
