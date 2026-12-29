# Shapewise

<p align="center"><img src="Resources/AppIcon-1024.png" width="160" alt="Shapewise 아이콘"></p>

[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-후원하기-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/samheuk7)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-커피%20한%20잔%20후원-ffdd00?logo=buymeacoffee&logoColor=000)](https://buymeacoffee.com/sanbeom)

파일을 꾹 눌러 끌면 바꿀 수 있는 형식이 커서 옆에 나타나는 앱입니다. 원하는 형식 위에 놓으면 바로 바뀝니다. 설정에서 `제자리에서 꾹 누르기`를 고르면 끌지 않고 누르고만 있어도 나타나며, 원하는 형식을 눌러 고릅니다. Mac판은 macOS 15 이상, Intel과 Apple Silicon을 지원합니다. Windows판은 Windows 10과 11(64비트)에서 실행하며, 바꿀 수 있는 형식은 [아래](#windows판)와 같습니다.

## 바꿀 수 있는 형식

| 원본 | 결과 |
|---|---|
| 사진 (JPG, PNG, HEIC, TIFF, GIF, BMP, WebP, AVIF, RAW) | JPG, PNG, HEIC, WebP, AVIF, TIFF, GIF, PDF 하나로 묶기 |
| JPG, PNG, HEIC, PDF, 영상, 소리, DOCX, XLSX, PPTX, HWPX | 용량 줄이기 |
| PDF | JPG, PNG, TXT |
| PDF 여러 개, PDF와 사진 | PDF 하나로 묶기 |
| 영상 (MP4, M4V, MOV, MKV, AVI, WebM, WMV, FLV, MPG, MTS, OGV) | MP4, MOV, WebM, GIF(30초 이하), MP3, M4A, OGG |
| 소리 (MP3, M4A, AAC, WAV, AIFF, FLAC, CAF, OGG, Opus, WMA, AC3) | MP3, M4A, OGG, WAV, FLAC |
| 한글(HWP, HWPX), Word(DOCX), Excel(XLSX), PowerPoint(PPTX) | PDF, JPG, PNG, TXT |
| 한글(HWP, HWPX) | DOCX |
| Word(DOCX) | HWPX |
| Excel(XLSX) | CSV |
| ZIP | 압축 풀기 |
| 모든 파일과 폴더 | ZIP으로 묶기 |

- 결과는 원본과 같은 폴더에 저장하고, 원본은 바꾸지 않습니다. 이름이 겹치면 번호를 붙입니다.
- 용량 줄이기는 원본을 두고 `이름 (압축)`을 새로 만듭니다. 더 작아지지 않으면 저장하지 않습니다.
  - PNG는 색을 256개로 줄입니다. 투명도와 크기는 그대로입니다. 움직이는 PNG는 줄이지 않습니다.
  - 영상은 10MB 이하의 MP4로 만듭니다. 필요하면 화면 크기도 줄이고, 아주 긴 영상은 10MB를 넘을 수 있습니다.
  - 소리는 96kbps로 줄입니다. MP3는 MP3로, 나머지는 M4A로 저장합니다.
  - PDF는 안에 든 사진만 줄입니다. 글자뿐인 PDF는 거의 줄지 않습니다.
  - Office와 HWPX 문서는 안에 든 JPG와 PNG 사진만 줄입니다. 긴 변이 1920픽셀을 넘으면 크기도 줄입니다. 전자 서명이 있는 문서는 서명이 무효가 됩니다.
- CSV는 표시 형식이 아니라 저장된 값을 담습니다. 내용이 있는 시트가 여러 개면 폴더에 시트마다 저장합니다.
- WebM 저장은 다른 영상 형식보다 오래 걸립니다.
- PDF로 묶을 때는 파일을 받은 순서대로 넣습니다.
- 쪽이 여러 개인 PDF를 그림으로 바꾸면 폴더에 한 쪽씩 저장합니다.
- 움직이는 GIF를 사진 형식으로 바꾸면 첫 장면만 저장합니다.
- ZIP은 원본 옆에 풀고, 있던 파일은 덮어쓰지 않습니다. 고른 폴더 밖에 쓰려는 ZIP과 암호가 걸린 ZIP은 풀지 않습니다.
- ZIP으로 묶을 때 Finder 태그 같은 macOS 전용 정보는 담지 않습니다.
- MKV의 영상이 Mac에서 바로 재생되는 형식이면 다시 압축하지 않고 옮겨 담아 화질이 그대로입니다. 자막은 옮기지 않습니다.
- 한글과 Office가 없어도 문서를 바꿉니다. 문서에 쓴 글꼴이 Mac에 없으면 비슷한 글꼴로 바꾸므로 글자 모양, 줄바꿈, 쪽수가 원본과 다를 수 있습니다. 중요한 문서는 결과를 확인해 주세요.
- 한글과 Word를 서로 바꾸는 기능은 내용을 옮겨 다시 편집하는 용도입니다. 글, 글자와 문단 모양, 번호, 표, 그림, 수식, 각주, 머리말과 꼬리말을 옮깁니다.
  - 줄바꿈과 쪽 나눔은 원본과 다를 수 있습니다. 모양이 그대로여야 하는 문서는 PDF로 바꿔 주세요.
  - Word의 차트와 SmartArt는 도형으로 그리므로 모양은 고칠 수 있지만 값을 바꿔도 차트가 따라 바뀌지 않습니다. 주식형, 표면형, 거품형 차트는 값만 글로 옮깁니다.
  - 여러 단에 글상자가 많은 시험지 같은 문서는 배치가 달라질 수 있습니다.
  - 한글 문서는 HWP가 아니라 HWPX로 저장합니다.
- 옛 형식인 DOC, XLS, PPT와 암호가 걸린 문서는 바꾸지 못합니다.
- WebP와 AVIF에는 촬영 정보를 담지 않습니다.
- 모든 변환은 Mac 안에서 처리합니다. 네트워크를 쓰지 않습니다.

## Windows판

| 원본 | 결과 |
|---|---|
| 사진 (JPG, PNG, TIFF, GIF, BMP, WebP) | JPG, PNG, TIFF, PDF 하나로 묶기 |
| JPG | 용량 줄이기 |
| PDF | JPG, PNG, TXT |
| PDF 여러 개, PDF와 사진 | PDF 하나로 묶기 |

파일 탐색기나 바탕 화면에서 파일을 꾹 누르면 변환 창이 나타납니다. WebP는 Windows에 WebP 이미지 확장이 있어야 읽습니다.

## 설치

### Mac

1. `Shapewise-<버전>.dmg`를 열고 Shapewise를 응용 프로그램 폴더로 끌어다 놓습니다.
2. 응용 프로그램 폴더에서 Shapewise를 엽니다. macOS가 열기를 막으면 시스템 설정 > 개인정보 보호 및 보안에서 `그래도 열기`를 누릅니다.

### Windows

1. `Shapewise-<버전>-windows-x64.zip`의 압축을 모두 풉니다.
2. `Shapewise.exe`를 엽니다. `Windows의 PC 보호` 창이 나오면 추가 정보 > 실행을 누릅니다.

## 제자리에서 꾹 누르기

설정의 `변환 창 여는 방법`에서 고릅니다. 누른 자리에 어떤 파일이 있는지 Finder에 물어봐야 하므로 손쉬운 사용 권한이 필요합니다. 시스템 설정 > 개인정보 보호 및 보안 > 손쉬운 사용에서 Shapewise를 켭니다. 다른 방법을 쓸 때는 이 권한이 필요 없습니다.

- 파일을 여러 개 고른 뒤 그중 하나를 꾹 누르면 고른 파일을 모두 바꿉니다.
- 창 바깥을 누르거나 Esc를 누르면 닫힙니다.
- 이름보다 아이콘을 누르는 편이 좋습니다. 이름을 누르면 Finder가 이름 바꾸기를 시작할 수 있습니다.

## 빌드

Xcode가 필요합니다. 처음 빌드할 때는 `scripts/build-engine.sh`가 FFmpeg, LAME, libvpx, Vorbis, libwebp의 소스를 받아 컴파일하고, `scripts/build-docs.sh`가 문서 엔진을, `scripts/build-tools.sh`가 AVIF와 CSV를 저장하는 프로그램을 컴파일합니다. 문서 엔진은 오래 걸리며 디스크 공간도 몇 GB 필요합니다. 컴파일에 쓰는 Rust는 `vendor` 폴더 안에만 받습니다.

```
./build.sh
build/Shapewise.app/Contents/MacOS/Shapewise --self-test
swift test
```

`--self-test`는 임시 파일로 모든 변환을 실제로 해 봅니다. 시험 문서를 읽으므로 소스 폴더에서 실행합니다.

앱 이름, 번들 ID, 버전은 `app.conf`에서 정합니다.

## 배포

1. `app.conf`의 버전을 올리고 `CHANGELOG.md`에 `## <버전>` 항목을 적은 뒤 커밋합니다.
2. `v<버전>` 태그를 만들어 푸시합니다. 태그만 올려서는 배포되지 않습니다.
3. 시험을 마친 Windows용 `Shapewise-<버전>-windows-x64.zip`을 `dist` 폴더에 넣습니다.
4. `scripts/release-local.sh --check`로 올릴 파일과 설명을 확인합니다. 아무것도 올리지 않습니다.
5. `scripts/release-local.sh v<버전>`을 실행합니다. 빌드하고 시험한 뒤 dmg와 엔진 소스 묶음을 공개 저장소(`app.conf`의 `RELEASE_REPO`)의 릴리스에 올립니다. `windows` 폴더가 있으면 Windows용 파일도 함께 올립니다.

소스는 비공개 저장소에만 둡니다. 배포한 앱의 오류 기록을 읽으려면 `build/symbols/<버전>`을 보관합니다.

## 라이선스

Shapewise의 코드는 [MIT](LICENSE)입니다. 앱에는 아래 프로그램이 함께 들어 있고, 라이선스 전문은 앱 안의 `Contents/Resources/licenses`에 있습니다.

| 이름 | 쓰는 곳 | 라이선스 |
|---|---|---|
| FFmpeg 8.1.4 | 영상과 소리 읽기 | LGPL 2.1 이상 |
| LAME 3.100 | MP3 저장 | LGPL 2 이상 |
| libvpx 1.17.0 | WebM 저장 | BSD 3-Clause |
| Ogg 1.3.6, Vorbis 1.3.7 | OGG 저장 | BSD 3-Clause |
| libwebp 1.6.0 | WebP 저장 | BSD 3-Clause |
| office2pdf 0.12.1 | Word, Excel, PowerPoint 읽기 | Apache 2.0 |
| rhwp 0.9.3 | 한글 읽기, HWPX 저장 | MIT |
| ravif 0.13.0 | AVIF 저장 | BSD 3-Clause |
| calamine 0.41.0 | CSV 저장 | MIT |

FFmpeg와 LAME은 앱과 연결하지 않은 별도 프로그램 `shapewise-media`로 들어 있습니다. 고친 부분은 없습니다. 소스 주소와 만드는 방법은 앱 안의 `licenses/build-engine.sh`에 있고, 소스는 릴리스의 `Shapewise-<버전>-engine-source.tar.gz`에도 들어 있습니다. 직접 만든 프로그램으로 바꿔 넣을 수 있습니다.

office2pdf와 rhwp는 별도 프로그램 `shapewise-docs`에 들어 있습니다. 함께 쓰는 라이브러리의 이름, 소스 주소, 라이선스 전문은 `licenses/DocumentEngine.txt`에 있습니다. ravif와 calamine은 별도 프로그램 `shapewise-tools`에 들어 있고, 같은 내용이 `licenses/Tools.txt`에 있습니다.

## 후원하기 (Support)

Shapewise가 도움이 되셨다면 아래 링크를 통해 개발을 응원해 주세요.

후원금은 Apple Developer Program 연간 멤버십($99/년)과 Windows 11 앱의 실제 환경 테스트·오류 재현을 위한 Windows 테스트 PC 마련, 지속적인 기능 개선에 사용합니다.

- [GitHub Sponsors](https://github.com/sponsors/samheuk7)
- [Buy Me a Coffee](https://buymeacoffee.com/sanbeom)
