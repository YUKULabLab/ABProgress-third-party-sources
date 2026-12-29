# ABProgress - Third-Party Sources

Publisher: YUKU Works

ABProgress is a Windows audio practice application.

This repository provides third-party source code,
build information, license documentation and
library replacement instructions.

## Downloads

### ABProgress v1.0.0 - Audio Core Sources

Third-party sources and build information for the
Windows 11 x64 release candidate.

Supported audio file extensions:
MP3, WAV, FLAC, OGG, AIFF and AIF.

AAC and M4A are not supported by this release candidate.

[Download Audio Core Sources](https://github.com/YUKULabLab/ABProgress-third-party-sources/releases/tag/v1.0.0-audio-core-review)

### Previous Source Archives

Earlier development and source review archives:

[GitHub Releases](https://github.com/YUKULabLab/ABProgress-third-party-sources/releases)

## Documentation

- [Privacy Policy](PRIVACY.md)
- [Application License Terms](TERMS.md)
- [Library Replacement Instructions](LIBRARY_REPLACEMENT.md)

## Third-Party Components

- Qt 6.12.1
- PySide6 6.12.1
- Shiboken6 6.12.1
- FFmpeg 9.1
- Other third-party dependencies

Each component remains subject to its respective
license and copyright notices.

ABProgress itself is proprietary software.
Its application source code is not included
in this repository.

## Release Status

ABProgress MSIX version 1.0.4.0 has passed
Microsoft Store certification and has been
released to a private test audience.

Verification completed on December 29, 2026:

- Microsoft Store-signed package installation
- Normal application operation
- External Qt, PySide6 and Shiboken6 library loading
- External Qt platform plugin loading
- External FFmpeg execution
- Audio playback and export

The exact original Qt wheel build configuration
and complete native rebuilds of PySide6 and
Shiboken6 remain unverified.

These results do not constitute a guarantee of
complete license compliance.

## 日本語

このリポジトリでは、ABProgressで使用する
第三者ソフトウェアのソースコード、ビルド情報、
ライセンス関連文書および置き換え手順を提供します。

### 対応音声形式

MP3 / WAV / FLAC / OGG / AIFF / AIF

AACおよびM4Aには対応していません。

### ソースコードの入手

[ABProgress v1.0.0 対応ソース](https://github.com/YUKULabLab/ABProgress-third-party-sources/releases/tag/v1.0.0-audio-core-review)

現在、Microsoft Storeでの配布に向けた
準備および確認を進めています。

ABProgress本体のソースコードは含まれていません。
