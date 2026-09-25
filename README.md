# Sensor Pixel Fix Support

Official support for **Sensor Pixel Fix**, an Adobe Photoshop plugin by WENTZ that helps detect and repair small sensor-related pixel defects in photographs, including isolated hot, stuck, and dead pixels.

[Report a bug](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues/new?template=bug_report.md) · [Request a feature](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues/new?template=feature_request.md) · [Browse issues](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues)

This repository contains support documentation and issue templates only. The plugin's source code and installation package are not included.

## How to use

**Detect → Review red/yellow markers → Fix**

1. Open your photograph in Photoshop and select the image layer you want to scan. Detection uses the selected source layer, rather than all visible layers combined.
2. Open **Sensor Pixel Fix** from Photoshop's **Plugins** menu.
3. Click **Detect** (called **Preview Defects** in some builds) to scan for suspicious pixels.
4. Inspect the red and yellow markers at 100% zoom or closer:
   - **Red — Detected:** pixels identified as repair candidates.
   - **Yellow — Review:** candidates that deserve closer visual inspection.
   Both colors indicate automatically detected candidates, not confirmed sensor defects.
5. Click **Fix / FIX** after reviewing the results. **Fix repairs both red and yellow candidate groups.** Yellow markers are not excluded automatically.
6. Compare the repaired result with the original. Repairs appear on a separate layer with an editable mask. Toggle the repair layer to compare, or paint black on its mask to hide an unwanted repair.

Keep your original image and review the result before saving or exporting. If you edit the source image or switch to another image layer, run Detect again for the intended source.

## FAQ

### Does this repair the camera sensor itself?

No. Sensor Pixel Fix repairs pixel artifacts in an image. It does not change your camera or repair physical sensor hardware.

### Does it use a saved map of defective sensor coordinates?

The workflow scans the current source layer for suspicious pixels. You do not need to register a fixed coordinate map before scanning.

### Are red markers guaranteed defects? Are yellow markers skipped?

No. Both groups are automatic candidates and may include real image detail. Red does not mean a repair is guaranteed to be correct. **Fix processes both groups**, including yellow candidates. Review the image and use the resulting repair mask to hide unwanted corrections.

### Is my original layer overwritten?

Repairs are placed on a separate pixel layer with an editable mask. You can hide that layer to compare with the original or adjust the mask to restore individual details.

### What does Direct Fix do?

If available in your version, **Direct Fix** scans and repairs without creating the red/yellow confirmation overlays. It operates on one source layer; it is not a built-in multi-file batch runner. Use the Detect → Review → Fix workflow when you want to inspect candidates first.

### Which image formats should I use?

Use an **8-bit or 16-bit RGB** Photoshop document. Non-RGB color modes and 32-bit floating-point documents are not supported by the current workflow. Check your installed plugin's Marketplace listing for its Photoshop and operating-system requirements.

### Why were real details detected, or some defects missed?

Automatic detection cannot always distinguish sensor defects from fine detail, texture, noise, or tiny highlights. Results depend on the image and detection settings. Review candidates before applying Fix and inspect the repaired result afterward. If you report a detection problem, include the detection mode and a small example crop you have permission to share.

### Do I need a GitHub account to get help?

A GitHub account is needed to open or comment on an issue. You can read this guide and public issues without an account, or contact support by email below. English and Japanese inquiries are welcome.

## Known Issues and limitations

- **False positives and missed defects:** textured areas, noise, and small highlights can be difficult to classify. Inspect both marker groups and adjust the repair mask where needed.
- **Large and 16-bit images can take longer:** processing time depends on image size, bit depth, detection settings, and the Photoshop environment. Include these details when reporting slow processing.
- **Old preview overlays may remain after a plugin reload:** if this happens, remove only the obsolete preview layers created by Sensor Pixel Fix, select the intended source layer, and run Detect again.
- **Color mode limitations:** use 8-bit or 16-bit RGB documents; non-RGB and 32-bit documents are unsupported by the current workflow.

See [open bug reports](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues?q=is%3Aissue%20is%3Aopen%20label%3Abug) for reported problems and updates. Reports may require reproduction before they are confirmed.

## Contact and GitHub Issues

- **Bug reports:** use the [Bug report template](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues/new?template=bug_report.md).
- **Feature requests:** use the [Feature request template](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues/new?template=feature_request.md).
- **General questions or private support:** email [wen2@me.com](mailto:wen2@me.com) with the subject **Sensor Pixel Fix Support**.

Before opening a new issue, search [existing issues](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues) to see whether the same problem has already been reported. For a bug, include your plugin version, Photoshop version, operating system, image dimensions, color mode/bit depth, detection settings, reproduction steps, and any error message.

**GitHub Issues and attachments are public.** Share only screenshots or small sample crops that you are allowed to publish. Remove personal information and confidential client material. For a private case, contact support by email first to arrange an appropriate way to share an example.

---

Adobe and Photoshop are trademarks of Adobe. Sensor Pixel Fix is a third-party plugin by WENTZ.
