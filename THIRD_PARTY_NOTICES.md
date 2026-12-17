# THIRD-PARTY NOTICES — xXx Studio Desktop / xXx Capture

xXx Studio · xXx Capture 자체 코드와 로고는 xXx Studio 의 것입니다. 설치 파일에 함께 들어 있는 제3자 구성 요소는 아래와 같습니다.

## 설치 파일에 포함 (Bundled)

| Component | Version | License | Copyright | Source |
|---|---|---|---|---|
| .NET runtime, ASP.NET Core, Windows Forms | 9.0 | MIT | .NET Foundation and Contributors | https://github.com/dotnet/runtime |
| Windows SDK .NET projection (Microsoft.Windows.SDK.NET.dll) | 10.0.19041 | Microsoft Software License Terms (redistributable) | Microsoft Corporation | https://aka.ms/WinSDKLicenseURL |
| C#/WinRT (WinRT.Runtime.dll) | - | MIT | Microsoft Corporation | https://github.com/microsoft/CsWinRT |
| Microsoft Edge WebView2 SDK | 1.0.4370.26 | BSD-style (licenses/WebView2-LICENSE.txt) | Microsoft Corporation | https://aka.ms/webview |
| Fabric.js (xXx 간편 편집기 구성 요소) | 7.4.0 | MIT (QuickEditor\licenses\Fabric-LICENSE.txt) | 2008-2015 Printio; 2016-present Andrea Bogazzi, Shachar Nen and Fabric.js contributors | https://github.com/fabricjs/fabric.js |
| Microsoft.Data.Sqlite | 9.0.0 | MIT | Microsoft Corporation | https://github.com/dotnet/efcore |
| SQLitePCLRaw | 2.1.10 (xXx Capture · xXx Viewer) · lib.e_sqlite3 2.1.14 (PromptDeck) | Apache-2.0 | 2014-2024 SourceGear, LLC | https://github.com/ericsink/SQLitePCL.raw |
| SQLite (e_sqlite3.dll) | - | Public Domain | - | https://sqlite.org/copyright.html |
| PdfPig (xXx Viewer 구성 요소) | 0.1.16 | Apache-2.0 | Eliot Jones and contributors | https://github.com/UglyToad/PdfPig |
| SharpCompress | 0.50.12 | MIT | 2025 Adam Hathcock | https://github.com/adamhathcock/sharpcompress |
| ZXing.Net | 0.16.10 | Apache-2.0 | ZXing authors, Michael Jahn | https://github.com/micjahn/ZXing.Net |
| Microsoft Edge WebView2 Evergreen Bootstrapper | - | Microsoft Software License Terms (redistributable) | Microsoft Corporation | https://developer.microsoft.com/microsoft-edge/webview2/ |
| SkiaSharp, SkiaSharp.Skottie (xXx Sticker · xXx Viewer 구성 요소) | 3.119.4 | MIT | 2015-2016 Xamarin, Inc.; 2017-2018 Microsoft Corporation | https://github.com/mono/SkiaSharp |
| Skia, Skottie · libwebp 포함 (libSkiaSharp.dll, xXx Sticker · xXx Viewer 구성 요소) | SkiaSharp 3.119.4 빌드 | BSD-3-Clause 와 Skia 가 포함한 라이브러리의 라이선스 (`libwebp` BSD-3-Clause 포함) | 2011 Google Inc. | https://skia.org |
| ONNX Runtime (Microsoft.ML.OnnxRuntime.DirectML, xXx 배경 분리 구성 요소) | 1.24.4 | MIT | Microsoft Corporation | https://github.com/microsoft/onnxruntime |
| DirectML (Microsoft.AI.DirectML, xXx 배경 분리 구성 요소) | 1.15.4 | Microsoft Software License Terms — DirectML (재배포 허용, 오픈소스 아님) | Microsoft Corporation | https://github.com/microsoft/DirectML |
| System.Numerics.Tensors (xXx 배경 분리 구성 요소) | 9.0.0 | MIT | .NET Foundation and Contributors | https://github.com/dotnet/runtime |
| U²-Net 경량 모델 가중치 u2netp (xXx 배경 분리 구성 요소, rembg ONNX 변환) | - | Apache-2.0 (가중치) · MIT (rembg 변환) | Xuebin Qin et al.; Daniel Gatis | https://github.com/xuebinqin/U-2-Net |
| Markdig (PromptDeck 구성 요소) | 0.40.0 | BSD-2-Clause (licenses/Markdig-LICENSE.txt) | Alexandre Mutel | https://github.com/xoofx/markdig |
| YamlDotNet (PromptDeck 구성 요소) | 16.3.0 | MIT (licenses/YamlDotNet-LICENSE.txt) | Antoine Aubry and contributors | https://github.com/aaubry/YamlDotNet |
| HtmlSanitizer (PromptDeck 구성 요소) | 11.0.88 | MIT (licenses/HtmlSanitizer-LICENSE.txt) | 2013-2026 Michael Ganss and HtmlSanitizer contributors | https://github.com/mganss/HtmlSanitizer |
| AngleSharp (PromptDeck 구성 요소) | 1.11.1 | MIT (licenses/AngleSharp-LICENSE.txt) | 2013-2026 AngleSharp | https://github.com/AngleSharp/AngleSharp |
| AngleSharp.Css (PromptDeck 구성 요소) | 1.6.0 | MIT (licenses/AngleSharp.Css-LICENSE.txt) | 2013-2026 AngleSharp | https://github.com/AngleSharp/AngleSharp.Css |
| Inno Setup (설치 프로그램) | 6 | Inno Setup License | 1997-2026 Jordan Russell; 2000-2026 Martijn Laan | https://jrsoftware.org/ |

xXx Viewer(선택 구성 요소, `Viewer` 폴더)는 위 표의 .NET runtime, Windows SDK .NET projection, C#/WinRT, Microsoft.Data.Sqlite, SQLitePCLRaw, SQLite, PdfPig(Apache-2.0, net9.0 추가 의존성 없음), SkiaSharp(`libwebp` BSD-3-Clause 포함, WebP 인코딩용)를 씁니다(library.db, PDF 본문 추출, WebP 인코딩). 뷰어 폴더의 `THIRD_PARTY_NOTICES.md`, `Viewer\licenses\Apache-2.0.txt`, `Viewer\licenses\SkiaSharp-LICENSE.txt`, `Viewer\licenses\SkiaSharp-THIRD-PARTY-NOTICES.txt` 에 따로 적혀 있습니다.
xXx 간편 편집기(선택 구성 요소, `QuickEditor` 폴더)는 위 표의 .NET runtime, Windows SDK .NET projection, C#/WinRT, Microsoft Edge WebView2 SDK(BSD-style), Fabric.js(7.4.0, MIT)를 씁니다. 고지와 라이선스 원문은 `QuickEditor\THIRD_PARTY_NOTICES.md` 와 `QuickEditor\licenses` (`WebView2-LICENSE.txt`, `WebView2-NOTICE.txt`, `Fabric-LICENSE.txt`, `dotnet-LICENSE.txt`)에 있습니다.

PromptDeck(선택 구성 요소, `PromptDeck` 폴더, 사용자 지정 설치에서만)는 위 표의 .NET runtime, Microsoft Edge WebView2 SDK, Microsoft.Data.Sqlite, SQLitePCLRaw(`lib.e_sqlite3` 2.1.14), SQLite(Public Domain) 와 Markdig(BSD-2-Clause), YamlDotNet(MIT), HtmlSanitizer(MIT), AngleSharp(MIT), AngleSharp.Css(MIT)을 씁니다. 추가 라이선스 원문은 `licenses\Markdig-LICENSE.txt`, `licenses\YamlDotNet-LICENSE.txt`, `licenses\HtmlSanitizer-LICENSE.txt`, `licenses\AngleSharp-LICENSE.txt`, `licenses\AngleSharp.Css-LICENSE.txt` 에 있습니다.

License texts are installed in the `licenses` folder: dotnet-LICENSE.txt, dotnet-ThirdPartyNotices.txt, WebView2-LICENSE.txt, WebView2-NOTICE.txt, Apache-2.0.txt, Markdig-LICENSE.txt, YamlDotNet-LICENSE.txt, HtmlSanitizer-LICENSE.txt, AngleSharp-LICENSE.txt, AngleSharp.Css-LICENSE.txt.
MIT License: see licenses/dotnet-LICENSE.txt (same terms).
xXx Sticker 구성 요소의 고지와 라이선스 원문(SkiaSharp, Skia 와 그 안의 라이브러리)은 설치 폴더의 `Sticker\THIRD_PARTY_NOTICES.md` 와 `Sticker\licenses` 에 있습니다.
xXx 배경 분리 구성 요소의 고지와 라이선스 원문(ONNX Runtime 과 그 제3자 고지, DirectML 약관, 모델 라이선스)은 설치 폴더의 `BgRemove\THIRD_PARTY_NOTICES.md`, `BgRemove\licenses`, `BgRemove\models\licenses` 에 있습니다.

## 설치 파일에 없는 것 (사용자가 선택해서 원래 배포처에서 받는 것)

| 구성 요소 | License | 받는 방법 |
|---|---|---|
| FFmpeg (Gyan build) | GPL-3.0 | 화면 녹화에서 winget 설치 또는 직접 받기. 별도 프로그램으로 실행합니다 |
| ComfyUI | GPL-3.0 | 원클릭 설치(동의 후) 또는 직접 설치 |
| llama.cpp | MIT | 원클릭 설치(동의 후) |
| NVIDIA CUDA Runtime | NVIDIA CUDA Toolkit EULA | llama.cpp 릴리스에서 함께 받음 |
| Unlimited-SVG (Baidu) · GGUF (markldn) | MIT | 원클릭 설치(동의 후) |
| DreamShaper XL v2 Turbo, Stable Diffusion XL 1.0 | CreativeML Open RAIL++-M (사용 제한 있음) | 원클릭 설치(동의 후) |
| Ollama 와 모델 | Ollama: MIT. 모델은 각 모델의 라이선스 | 직접 설치 |
| BiRefNet · BiRefNet lite · BiRefNet 인물 (xXx 배경 분리) | MIT | 배경 분리 모델 창에서 처음 쓸 때 받음(해시 검사) |
| MODNet · U²-Net (xXx 배경 분리) | Apache-2.0 (rembg 변환본은 MIT) | 배경 분리 모델 창에서 받음(해시 검사) |
| RMBG-1.4 (xXx 배경 분리) | 제공 업체 비상업 라이선스 | 배포하지 않음. 사용자가 라이선스 전문에 동의하고 원래 배포처에서 직접 받음(BYO) |

## 색상 도구 확장의 계산식 출처 (코드를 가져오지 않고 공개된 수식·수치로 직접 구현)

| 기능 | 출처 | 비고 |
|---|---|---|
| OKLab · OKLCH 변환 | Björn Ottosson, "A perceptual color space for image processing" (2020) | 저자가 공개 도메인/MIT 로 공개한 행렬 수치 |
| 색각 이상 시뮬레이션 | Machado, Oliveira, Fernandes, "A Physiologically-based Model for Simulation of Color Vision Deficiency", IEEE TVCG 15(6), 2009 | 논문 표의 severity 1.0 행렬 |
| WCAG 대비 | W3C Web Content Accessibility Guidelines 2.x 의 relative luminance · contrast ratio 정의 | W3C 공개 표준 |
| APCA Lc (참고값) | Andrew Somers, APCA-W3 0.1.9 (0.0.98G-4g) 공개 수식과 상수 | 참고용 표시이며 공식 인증 구현이 아닙니다. APCA 는 그 소유자의 상표입니다 |
| Adobe ASE · GIMP GPL 내보내기 | 공개적으로 문서화된 파일 구조 | 파일 형식만 따름 |

## 상표

FFmpeg, ShareX, FastStone, Windows, Edge, Ollama 등 제품 이름은 각 소유자의 상표입니다. 호환 · 충돌 안내를 위해서만 적었으며 후원이나 보증을 뜻하지 않습니다.
