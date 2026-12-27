# QuickCapture 1.8.1

The app runs in the Windows notification area. Right-click for capture modes, Settings or Exit. Closing Settings does not exit the tray app.

| Default shortcut | Action |
| --- | --- |
| Ctrl+Alt+A | Select, adjust and annotate, then confirm |
| Ctrl+Alt+S | Select a recording region, explicitly start, stop and preview |
| Ctrl+Alt+Q | Release selection to save in Downloads and copy |
| Ctrl+Alt+D | Read QR codes; copy one result or choose among several |

Ordinary captures are not saved automatically unless enabled. Quick capture always also saves in Windows Downloads. QR decoding is local, does not save scan images and never opens decoded links automatically. Hover and click to select a window, or drag for a custom region; this works in screenshot, recording and scrolling modes.

Image filenames start with `QuickCapture-Image-` (with Quick/Long variants), videos with `QuickCapture-Video-`, and GIFs with `QuickCapture-Animation-`. Timestamps and independent identifiers distinguish captures even when a receiving app ignores cache folders or extensions. Existing media and recording caches are not renamed or deleted. Manual Save As still accepts a name of your choice.

The region tool only adjusts the capture area. Edit annotations selects existing arrows, shapes, text, pen strokes and mosaic areas. Drag to move; use handles to resize or adjust arrow endpoints. Click shape outlines, pen strokes or the interior of text/mosaic areas. Drawing tools always draw new annotations instead of dragging the capture or old objects. Delete removes a selected mark; arrow keys move it, or use Shift for 10-pixel steps. Undo and redo include moving, resizing, styling and deleting.

Text supports multiple lines, font, size, bold, italic, underline and alignment. Formatting applies to the entire text object, not mixed character ranges. The editor uses a light background and dark text; neither the editor background nor its handles appear in exported images. Enter inserts a line break; Ctrl+Enter applies text; Esc cancels this text edit. Double-click selected text to edit it again. Side handles change wrapping width; vertical/corner handles also change font size. Text that cannot fit blocks confirmation rather than being silently truncated. Annotations remain editable before capture confirmation; exported PNGs do not contain editable layers.

For scrolling, select content inside one window, excluding fixed sidebars where possible. Scroll down manually or enable auto-scroll. Version 1.7.0 accepts aligned continuous frames rather than waiting for two identical frames. Temporary occlusion and failed alignment keep valid content. If overlap is lost, scroll up a little. Missing content is not guessed. Some apps ignore background wheel messages and require manual scrolling.

Capture uses the display-owning graphics adapter through DirectX when available. Direct2D scales the preview, with buffered compatibility paths. Stitching still runs on the CPU. No OpenCV or lossy video compression is introduced. The raw image limit is 128 MiB and 32760 pixels in height, with bounded working caches. Protected video, HDR and unusual displays have limitations.

Selecting a recording region does not start recording. Click Start recording and wait for the countdown. System audio and microphone are separate, both initially off. Stop opens a preview. Playback, seeking, copying, exporting and trimming are separate actions. Closing the preview keeps its working file; Discard removes that session's cache.

First launch follows the Windows UI language or the installation choice. Change it in Settings and save. Reopen panels that were already open. Windows-generated errors may still use the system language. Updates retain shortcuts, folders, startup preferences and media. Use Windows Installed apps to uninstall; settings and recordings are kept by default.

Captures and QR data are not uploaded. Windows clipboard history/cloud sync and destination apps are outside QuickCapture's control. Clipboard-first does not mean zero memory use: the active capture, last image and recording cache consume resources.

AI leads implementation; the owner supplies requirements, direction and real-world tests. Installers are public; application source remains private. Third-party licenses are included. Current installers are unsigned, so verify the published SHA-256 and expect Windows publisher warnings.
