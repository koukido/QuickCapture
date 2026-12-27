# QuickCapture / 轻截图

QuickCapture is a Windows capture tool for selecting, marking up and sharing what is on screen. It is especially useful when explaining a problem in chat or giving an AI a precise piece of visual context.

轻截图用于截图、标注和区域录屏。选区可以反复调整，再加箭头或文字。普通截图默认只进入剪贴板，不自动留下图片文件；需要时再保存。希望少一些重复截图，也少一些临时文件。

QuickCapture は Windows 用のスクリーンショット・範囲録画ツールです。範囲を調整して注釈を加え、チャットや AI に必要な画面だけを渡せます。

## Download

Download the installer from [Releases](https://github.com/koukido/QuickCapture/releases). Version 1.8.1 fixes repeated recording filenames; images, videos and animations now use distinct prefixes and independent identifiers. Editable annotations and multiline text formatting are retained. Chinese, Japanese and English are supported, including installation and update prompts. First launch follows the Windows UI language or the installation choice. Change it later in Settings.

Installers are public. Application source is maintained separately in a private repository. This is not a claim that the whole application is open source; third-party components keep their own licenses.

## Capture Modes

| Default shortcut | Mode | Result |
| --- | --- | --- |
| Ctrl+Alt+A | Capture and annotate | Adjust, mark up, then confirm or save |
| Ctrl+Alt+S | Region recording | Select, explicitly start, stop, preview and export |
| Ctrl+Alt+Q | Quick capture | Release selection to save in Windows Downloads and copy |
| Ctrl+Alt+D | Quick QR scan | Copy one result, or choose among several |

Shortcuts are configurable. Scrolling capture is a separate mode in the tray menu and capture toolbar. Window hover selection works in screenshots, scrolling and recording. QR recognition is local, runs only when requested and does not automatically open links.

The app stays in the notification area. Right-click for Settings or Exit. Start with Windows and automatic screenshot saving are optional. System audio and microphone are separate recording choices, both initially off. Updates retain preferences and media.

[中文说明](文档/使用说明-中文.md) · [日本語](文档/使用说明-日本語.md) · [English guide](文档/使用说明-English.md)

## Privacy And Resources

Captures and QR recognition are processed locally, without accounts, uploads or usage analytics. Windows clipboard history/cloud sync and apps receiving a paste have their own behavior; QuickCapture does not change those settings.

The aim is to avoid unnecessary files and repeated large allocations, not to promise zero memory use. A frozen capture and the last confirmed image occupy memory. Long images have explicit limits. Recording keeps working files so an accidentally closed preview does not immediately lose the video.

## Development And Credits

AI leads implementation. The owner supplies requirements, guides the direction and tests real use.

The interaction draws on familiar capture tools, including QQ-style selection and annotation, and ideas reviewed in [Flameshot](https://github.com/flameshot-org/flameshot) and [ksnip](https://github.com/ksnip/ksnip). QuickCapture is not affiliated with QQ and is not a fork of those projects.

QR reading uses [ZXing-C++](https://github.com/zxing-cpp/zxing-cpp) and [quirc](https://github.com/dlbeer/quirc). Recording runs a separate [FFmpeg](https://ffmpeg.org/) process. Scrolling capture and preview use Windows DirectX/DXGI and Direct2D when supported, with buffered compatibility paths. Licenses and build provenance are included.

## Requirements And Limits

Windows 10 version 2004 or newer, x64. No account or Python runtime is required for the installed app. Current installers are unsigned; Windows may show a publisher warning. Verify the published SHA-256.

Scrolling requires overlapping content in one window. Repetitive areas, large jumps, animated video or layout changes can prevent reliable stitching. Valid content is kept instead of guessing a join. Protected video, HDR, secure desktops and unusual displays have limitations. Different graphics vendors and mixed-DPI interaction still need broader real-device testing.
