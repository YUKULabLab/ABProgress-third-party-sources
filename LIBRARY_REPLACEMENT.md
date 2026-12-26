# ABProgress — Library replacement / ライブラリの置き換え

Windows x64 library replacement guide. The development test record below describes the verified and unverified environments.

Publisher: YUKU Works

## English

ABProgress includes third-party libraries subject to their own licenses. You may exercise the rights granted by those licenses, including replacing compatible modified LGPL-covered libraries and reverse engineering necessary to debug such modifications. The proprietary application itself is not being offered under the LGPL.

### Obtain the corresponding sources

Third-party source archives, build records, dependencies and notices can be found in the release materials of the following repository:
https://github.com/YUKULabLab/ABProgress-third-party-sources

Use the files corresponding to your actual installed version. The reference configuration tested during development was Windows x64, Python 3.11.18, Qt/PySide6/Shiboken6 6.12.1, and FFmpeg 9.1 (revision c04ebf51dcbb8beff62a6e8d2d7b309522a4bdf8). Use compatible shared release builds with coherent ABI, dependencies, filenames and plugin layout. Modified libraries are executable code; use only files you have built or otherwise trust.

### Prepare the external folder

Close ABProgress, including any running export, before changing files. Open PowerShell (no administrator privileges normally needed):

```powershell
$root = Join-Path $env:LOCALAPPDATA "ABProgress\LibraryOverrides"
New-Item -ItemType Directory -Force "$root\qt","$root\ffmpeg\bin"
```

Do not edit WindowsApps, change filesystem permissions or disable Windows security features.

### Qt, PySide6 and Shiboken6

A complete compatible set of Python packages is needed, not just a single DLL. Example for an empty test folder, using a matching Windows x64 Python 3.11 installation:

```powershell
python -m pip install --target "$root\qt" "PySide6==6.12.1"
```

This command obtains the unmodified reference packages. Build your modified Qt/PySide6/Shiboken6 components using the corresponding sources and build information, then place the compatible components in their appropriate locations within the external packages. Preserve the package structure, native dependency filenames and plugin hierarchy. The DLL and extension locations include:

- qt/PySide6/Qt6Core.dll, Qt6Gui.dll and other Qt6 DLLs
- qt/PySide6/QtCore.pyd, QtGui.pyd, QtWidgets.pyd, pyside6.abi3.dll
- qt/shiboken6/Shiboken.pyd and shiboken6.abi3.dll
- qt/PySide6/plugins/platforms/qwindows.dll and other compatible plugins

Do not mix incompatible debug/release, architecture, versions or ABI configurations. The updated local test launcher records Qt/PySide6 versions for diagnostics rather than enforcing an exact version string. The reference version is 6.12.1; a different version string alone does not establish compatibility. Required files, compatible ABI and load origins still matter. Confirm this behavior against the final distributed package.

Enable external Qt packages:

```powershell
Set-Content -Encoding ASCII "$root\ENABLE_QT.txt" "ABPROGRESS_QT_OVERRIDE_V1"
```

Start ABProgress. The opt-in launcher selects the external packages before importing Qt, and records selected Python modules and principal native DLLs. The Windows process must also be inspected for any dynamically loaded components not covered by this diagnostic.

### FFmpeg

Build FFmpeg from the corresponding source with the documented shared LGPL configuration. Preserve the compatible dependency set. Place the external ffmpeg.exe and its compatible DLLs in:
`%LOCALAPPDATA%\ABProgress\LibraryOverrides\ffmpeg\bin`

The tested ABI included avcodec-63.dll, avdevice-63.dll, avfilter-12.dll, avformat-63.dll, avutil-61.dll, swresample-7.dll and swscale-10.dll, plus the applicable runtime dependencies (including libgcc_s_seh-1.dll, libwinpthread-1.dll, libmp3lame-0.dll, libvorbis-0.dll, libvorbisenc-2.dll, libogg-0.dll, libmpg123-0.dll). Keep the supplied compatibility set together or replace it with an interface-compatible build using the corresponding build instructions.

```powershell
Set-Content -Encoding ASCII "$root\ENABLE_FFMPEG.txt" "ABPROGRESS_FFMPEG_OVERRIDE_V1"
```

Start ABProgress. Test reading and exporting audio that uses FFmpeg (for example MP3). Some WAV operations do not call FFmpeg. The Qt and FFmpeg switches are independent. The app uses the explicitly selected FFmpeg executable, not an arbitrary PATH binary.

### Diagnostics and restoring the bundled libraries

The diagnostic record is normally:
`%LOCALAPPDATA%\ABProgress\LibraryOverrides\diagnostics.json`

Packaged Windows installations may redirect some writes to a package-specific local cache. The record includes local file paths and selected native module paths. Do not publish it without checking for personal information. In PowerShell, Get-Process ABProgress and its Modules property can help you verify the actual loading paths.

To disable either or both overrides, close ABProgress and remove the corresponding marker files:

```powershell
Remove-Item "$root\ENABLE_QT.txt" -ErrorAction SilentlyContinue
Remove-Item "$root\ENABLE_FFMPEG.txt" -ErrorAction SilentlyContinue
```

Restart ABProgress. The bundled libraries are selected again. External library files are left intact. If a modified set is incomplete or incompatible, restore the bundled mode before further debugging.

Windows code integrity, Smart App Control and organizational security policies can restrict locally modified binaries. ABProgress does not bypass those protections. The development test described below was not performed with Smart App Control in enforcement mode. Do not disable system protections for this test.

### Development test record (not release certification)

On a Windows 11 development PC, a separately identified local unsigned MSIX was observed loading Qt, PySide6 and Shiboken6 from the external folder and launching external FFmpeg. The user compiled a modified Qt6Core.dll from Qt 6.12.1 source and a modified avutil-61.dll from the specified FFmpeg revision, verified unique test markers, and reported successful application operation. Modified PySide6 and Shiboken6 Python initialization code also executed. C++ recompilation of PySide6/Shiboken6, all other compatible module combinations, Store-signed release behavior, and Smart App Control enforcement were not verified. This does not establish compliance with all license obligations or Store policies.

## 日本語

ABProgressは、それぞれ個別のライセンスが適用される第三者ライブラリを使用しています。LGPL対象ライブラリの互換性のある改変版への置き換えや、その改変のデバッグに必要なリバースエンジニアリングなど、適用されるライセンスによる権利を行使できます。アプリ本体をLGPLで提供することを意味するものではありません。

### 対応するソースコードの入手

第三者ソース、ビルド情報、依存関係および関連文書は、以下のソースリポジトリのリリース資料を参照してください。
https://github.com/YUKULabLab/ABProgress-third-party-sources

開発時の参考構成は Windows x64、Python 3.11.18、Qt/PySide6/Shiboken6 6.12.1、FFmpeg 9.1（上記リビジョン）です。インストールした版に対応するソースと、ABI・ファイル名・依存関係が整合するリリース版の共有ライブラリを利用してください。自分でビルドしたものなど、信頼できるライブラリのみ読み込んでください。

### 外部フォルダの準備

ABProgressを完全に終了してから、上記英語手順と同じPowerShellコマンドで外部フォルダを作成します。WindowsAppsの変更、アクセス権限の変更、セキュリティ機能の無効化は不要です。

- Qt/PySide6/Shiboken6：`%LOCALAPPDATA%\ABProgress\LibraryOverrides\qt` に、対応する完全なPythonパッケージを配置します。英語手順の pip コマンドは未改変の参照パッケージを取得する例です。改変したライブラリは対応ソースからビルドし、パッケージ内の適切な位置に配置します。
- FFmpeg：`%LOCALAPPDATA%\ABProgress\LibraryOverrides\ffmpeg\bin` に、互換性のあるFFmpeg本体・DLL・依存関係をそろえて配置します。上記英語手順のABIと依存ファイル一覧は開発時の参照構成です。

有効化するには上記英語手順の ENABLE_QT.txt または ENABLE_FFMPEG.txt 作成コマンドを実行し、ABProgressを再起動します。両方を独立して切り替えられます。更新後のローカル試験版では、Qt/PySide6のバージョンを診断情報に記録し、バージョン文字列だけで拒否しない構成に変更しました。参照版は6.12.1です。必要ファイル、ABIおよび実際の読み込み元の確認は引き続き必要です。最終配布版でもこの動作を確認してください。

### 診断・復旧

診断ファイルは通常 `%LOCALAPPDATA%\ABProgress\LibraryOverrides\diagnostics.json` です。MSIXではWindowsによってパッケージ固有の保存先に転送される場合があります。診断にはローカルファイルパスが含まれるため公開前に個人情報を確認してください。

ABProgressを終了し、上記英語手順の Remove-Item コマンドで該当する有効化ファイルを削除して再起動すると、同梱版に戻ります。外部ファイルは自動削除されません。

Smart App Controlや組織のポリシーが改変バイナリの実行を制限する場合があります。ABProgressはこれらの保護を迂回しません。本開発試験はSmart App Controlがオフの環境で行われました。セキュリティ設定の無効化を求めるものではありません。

### 開発試験の範囲

ローカルの未署名MSIXで外部Qt/PySide6/Shiboken6の読み込みと外部FFmpegの起動を確認しました。QtCoreとFFmpegのavutilをソースから改変・再ビルドして識別文字列を確認し、利用者から正常動作の報告がありました。PySide6とShiboken6はPython初期化コードを改変して実行を確認しました。両者のC++部分の再ビルド、すべての互換ライブラリの組み合わせ、Store署名済み配布版、Smart App Controlがオンの環境は未確認です。これらの結果はライセンスやStore認定の最終的な適合保証ではありません。

## References / 参考

- Qt LGPL obligations: https://www.qt.io/development/open-source-lgpl-obligations
- LGPLv3: https://www.gnu.org/licenses/lgpl-3.0.html
- Microsoft Store policies: https://learn.microsoft.com/windows/apps/publish/store-policies
- Smart App Control: https://learn.microsoft.com/windows/apps/develop/smart-app-control/overview

