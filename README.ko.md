# xXx Studio

[English](README.md) | **한국어**

화면 캡처부터 이미지 편집, 보기, 스티커 제작, 배경 지우기까지 한 번에 설치하는 Windows 용 작업 도구 모음입니다.

## 다운로드

**[xXxStudio-Setup-x64.exe 내려받기](https://github.com/kaljake70/xxx-studio-pro/releases/latest/download/xXxStudio-Setup-x64.exe)**

위 주소는 항상 최신 버전을 가리킵니다. 지난 버전과 버전별 파일은 [Releases](https://github.com/kaljake70/xxx-studio-pro/releases) 에서 받을 수 있습니다.

소개 페이지: <https://kaljake70.github.io/xxx-studio-pro/ko/>

## 들어 있는 앱

설치할 때 필요한 앱만 골라 넣을 수 있습니다.

| 앱 | 하는 일 |
|---|---|
| **xXx Studio** | 그림과 문서를 만들고 편집하는 본 편집기입니다. 인터넷에 연결되어 있어야 편집 화면이 열립니다. |
| **xXx Capture** | 화면 캡처, 주석, 글자 인식(OCR), 화면 녹화와 GIF, 색 추출 도구, 화면 눈금자, 돋보기를 제공합니다. |
| **xXx Viewer** | 이미지를 빠르게 넘겨 보는 보기 프로그램입니다. |
| **xXx Sticker** | 애니메이션 스티커를 만드는 편집기입니다. |
| **xXx 배경 분리 (Background Remover)** | 이미지의 배경을 지웁니다. 처리는 내 PC 안에서 이루어집니다. |
| **xXx 간편 편집기 (Quick Editor)** | 이미지에 빠르게 주석을 달고 모자이크를 넣습니다. |
| **PromptDeck** | 프롬프트와 메모를 모아 두고 단축키로 바로 불러 쓰는 도구입니다. "사용자 지정 설치"에서 선택해야 설치됩니다. |

## 시스템 요구 사항

- Windows 10 또는 Windows 11, 64비트(x64)
- 설치 공간 약 1.2 GB (모든 앱을 설치할 때)
- .NET 런타임은 따로 설치하지 않아도 됩니다. 설치 파일에 들어 있습니다.
- Microsoft Edge WebView2 런타임이 없으면 설치 중에 함께 설치됩니다. 설치 프로그램이 들어 있습니다.

## 설치 방법

1. 위 링크에서 `xXxStudio-Setup-x64.exe` 를 내려받습니다.
2. 파일을 실행합니다. Windows 가 "Windows의 PC 보호" 화면을 띄우면 **추가 정보 → 실행** 을 누릅니다(아래 안내 참고).
3. 언어와 설치할 앱을 고르고 "설치"를 누릅니다. 관리자 권한은 필요하지 않습니다. 현재 사용자 계정에만 설치됩니다.

### SmartScreen 경고에 대하여

이 설치 파일에는 코드 서명이 없습니다. 그래서 Windows SmartScreen 이 "알 수 없는 게시자"라고 경고할 수 있습니다. **추가 정보** 를 누른 뒤 **실행** 을 누르면 설치가 진행됩니다. 내려받은 파일이 원본과 같은지는 아래 SHA-256 값으로 확인할 수 있습니다.

## 파일 확인 (SHA-256)

| 버전 | 파일 | 크기 | SHA-256 |
|---|---|---|---|
| 1.1.36 | `xXxStudio-Setup-x64.exe` (= `xXxStudio-Setup-1.1.36-x64.exe`) | 336,855,686 바이트 | `8F41572CF7003D7AE91FB2331C0978B900F73CACAE07A287128AFB3C24565B77` |

PowerShell 에서 다음 명령으로 확인합니다.

```powershell
Get-FileHash .\xXxStudio-Setup-x64.exe -Algorithm SHA256
```

## 제거 방법

- **설정 → 앱 → 설치된 앱** 에서 "xXx Studio"를 찾아 **제거** 를 누릅니다.
- 또는 시작 메뉴의 xXx Studio 폴더에 있는 제거 항목을 실행합니다.

## 변경 이력

[CHANGELOG.ko.md](CHANGELOG.ko.md) 를 참고하십시오.

## 오픈소스 라이선스

이 프로그램에 포함된 오픈소스 구성 요소와 라이선스는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 에 정리되어 있습니다. 설치 후에는 각 앱 폴더의 `licenses` 폴더에서 라이선스 원문을 볼 수 있습니다.

이 저장소는 설치 파일 배포용입니다. 앱 소스 코드는 들어 있지 않습니다.
