# Sensor Pixel Fix Support

**Sensor Pixel Fix** is a Photoshop plugin by WENTZ. It helps you find and repair hot, stuck, and dead pixels in photographs while keeping the original image layer intact.

[Report a bug](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues/new?template=bug_report.md) · [Request a feature](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues/new?template=feature_request.md) · [Browse issues](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues)

This repository contains support documentation and issue templates. For help in English or Japanese, see [Contact and GitHub Issues](#contact-and-github-issues).

## Quick start for v1.1.8

Use **Photoshop 26.11 or later** with an **8-bit or 16-bit RGB** document.

**2K Free** supports documents up to **2,048 × 2,048 px**. Both dimensions of the canvas must fit within this limit, even if the selected layer is smaller.

1. **Select one image layer.** Open **Sensor Pixel Fix** from the **Plugins** menu. For most images, start with **Detection** set to **Normal** and **Defect Size (max)** set to **1px**. Click **1. Preview Defects** to scan the selected layer.
2. **Check the red markers at 100% zoom or closer.** All candidates appear in red on one layer. For example, **Detected Pixels (12)** means the scan found 12 candidate pixels. Look for real details such as hair, fine lines, or small highlights that may have been marked by mistake.
3. **Apply the repairs.** Click **2. FIX** to repair all candidates. The plugin hides the preview layer and adds a **Sensor Pixel Fix** layer above it. Toggle the repair layer to compare the result with the original. Paint black on its mask to hide an unwanted repair.

**Direct FIX** scans and repairs in one step. It skips the preview and adds only the repair layer above the source. It processes one source layer in the current document at a time.

The panel uses English. Open **Help** in the panel menu for instructions in English or Japanese.

## Choosing detection settings

| What you see | What to try |
| --- | --- |
| A single bright, dark, or colored pixel | Start with **Normal** and **1px**. |
| Hair, texture, or highlights marked as defects | Try **Safe** and preview again. Check the red markers before applying FIX. |
| A faint dot is missed | Try **Aggressive**, then **Extreme** if needed. Higher sensitivity can also pick up more real detail. |
| Several pixels form a small spot | Increase **Defect Size (max)** to match the spot. The options are **1px**, **2×2**, **3×3**, **4×4**, **6×6**, and **8×8**. |
| A bright center fades into a halo | Choose **3×3** or larger to enable halo detection, then preview again. |

**Defect Size (max)** sets the largest spot the detector looks for. FIX changes only detected pixels. For example, with **6×6** selected, an isolated dot may still receive a one-pixel repair.

## FAQ

### What changed in v1.1.8?

All candidates now appear on one red preview layer. Its name shows the total number of candidate pixels. The detection settings and the set of pixels that FIX processes are unchanged from v1.1.7.

### Can I switch layers after previewing?

FIX uses the source layer from the preview. To work on a different layer, select it and run **Preview Defects** again. Also preview again after editing the source or changing the settings so you can check the updated results.

### Can I exclude spots by hiding or editing the preview layer?

No. FIX uses the scan results. The red markers help you inspect those results. To restore a detail, paint black on the repair layer’s mask.

### Where do the new layers appear?

Preview and repair layers appear above the source in the same group. If the source is clipped or serves as the base of a clipping stack, the plugin keeps the new layers in that stack. The original image layer stays intact.

### Why didn’t a repair layer appear?

Check the status message in the panel. If the scan finds no candidates, the plugin creates no preview or repair layer. If you see an error, check the document requirements above, select the intended image layer, and run **Preview Defects** again.

### Does the plugin change my camera or use a saved sensor map?

It scans the selected image layer each time you preview. It does not change camera hardware or require a saved map of sensor coordinates.

### Do I need a GitHub account to get help?

You can read public issues and contact support by email without an account. Sign in to GitHub to open or comment on an issue. English and Japanese inquiries are welcome.

## Known issues and limitations

- Automatic detection can miss defects or mark real texture, noise, and small highlights. Inspect the red markers and adjust the repair mask where needed.
- Large images and 16-bit documents can take longer to process. Speed depends on image size, bit depth, detection settings, and the Photoshop environment. Include these details when reporting slow processing.
- If an old preview remains after a plugin reload, remove only the obsolete preview layers created by Sensor Pixel Fix, select the intended source layer, and run **Preview Defects** again.
- CMYK, grayscale, and 32-bit documents are unsupported. Use an 8-bit or 16-bit RGB document.

See [open bug reports](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues?q=is%3Aissue%20is%3Aopen%20label%3Abug) for reported problems and updates. Reports may require reproduction before they are confirmed.

## Contact and GitHub Issues

- **Bug reports:** use the [Bug report template](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues/new?template=bug_report.md).
- **Feature requests:** use the [Feature request template](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues/new?template=feature_request.md).
- **General questions or private support:** email [wen2@me.com](mailto:wen2@me.com) with the subject **Sensor Pixel Fix Support**.

Before opening a new issue, search [existing issues](https://github.com/wentzinc-dev/SensorPixelFix-Support/issues) to see whether the same problem has already been reported. For a bug, include your plugin version, Photoshop version, operating system, image dimensions, color mode/bit depth, detection settings, reproduction steps, and any error message.

**GitHub Issues and attachments are public.** Share only screenshots or small sample crops that you are allowed to publish. Remove personal information and confidential client material. For a private case, contact support by email first to arrange an appropriate way to share an example.

---

Adobe and Photoshop are trademarks of Adobe. Sensor Pixel Fix is a third-party plugin by WENTZ.
