# Watermark Gienie 2.0

![Watermark Gienie banner](banner.png)

I built Watermark Gienie to resize and stamp a whole shoot with a reusable logo, without repeating the same edit on every image. It runs locally and gives photographers a live placement preview or a command-line workflow for repeatable exports.

## What I built

- Nine-point placement, opacity, scale, and margins for transparent PNG logos.
- Reusable presets, drag and drop, and a live preview.
- Batch resizing, JPEG, PNG and WebP output, an optional second format, CSV logs, and optional ZIP packaging.

## What I verified

The [v2.0.0 release](https://github.com/Glenskii/watermark-gienie/releases/tag/v2.0.0) includes a Windows installer and a standalone executable. In a separate smoke test of the public Python source, I resized a generated 640 × 480 JPEG to 320 × 240. Both the JPEG and WebP outputs decoded and contained the lower-right watermark. The JPEG kept the fixture's EXIF ImageDescription. This result covers one input, one placement, and two output formats.

## Download and run

Go to the [v2.0.0 release](https://github.com/Glenskii/watermark-gienie/releases/tag/v2.0.0) and choose **WatermarkGienie_2.0.0_Setup.exe** for installation or **Watermark-Gienie-v2.0.exe** for a portable launch.

From source on Windows with Python 3.12 or newer:

~~~powershell
git clone https://github.com/Glenskii/watermark-gienie.git
Set-Location watermark-gienie
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install pillow ttkbootstrap tkinterdnd2
.\.venv\Scripts\python.exe watermark_gienie.py
~~~

## Process a folder

Choose an input folder, output folder, and PNG logo. Check the live preview and set placement, scale, and opacity before running the batch. Use a separate output folder so your originals remain available.

~~~powershell
.\.venv\Scripts\python.exe watermark_gienie.py --cli -i photos -o output -w logo.png --anchor BR --size 3200 --fmt JPG --extra WEBP
~~~

Use **--cli --help** for all options. The current source passes through existing EXIF data on the JPEG output path. Check the CSV log for files that could not be processed.

## Screenshots

![Watermark Gienie desktop interface with live preview](screenshot-v2-main.png)

[Built-in help and controls](screenshot-v2-help.png)

## Support and license

For a reproducible problem, include the application version, formats, settings, and redacted log entries in [GitHub Issues](https://github.com/Glenskii/watermark-gienie/issues).

Built by [Glen E. Grant](https://profile.glenegrant.com/) with Pillow, ttkbootstrap, and tkinterdnd2. MIT. See [LICENSE](LICENSE).
