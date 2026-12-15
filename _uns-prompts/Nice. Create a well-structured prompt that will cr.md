<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Nice. Create a well-structured prompt that will create a Photoshop-like "action" in the latest 64-bit Win 11 version of XNView

Here’s a prompt you can adapt and paste into an AI / instructions field or use as a checklist when configuring XnView MP’s batch processing to mimic a Photoshop “action” for your S22 photos (Windows 11, 64‑bit):

***

## Goal

Create a reusable batch preset in XnView MP (Windows 11, 64‑bit) that processes all input photos as follows:

- Open original smartphone photos (e.g., Samsung S22 JPEGs).
- Downscale the **long edge to 2400 px** (maintaining aspect ratio).
- Convert to **8‑bit sRGB** if not already.
- Apply subtle sharpening appropriate for downsampling.
- Export as **JPEG at ~75% quality**, with embedded sRGB profile.
- Save to a designated output folder, preserving filenames or adding a suffix.

***

## Step 1 – Input and batch scope

1. Use a folder of source images as input.
2. Include all JPEGs (and optionally PNGs/TIFFs) in subfolders.
3. Ensure there is an option to preview results on at least one test image before running on the full set.

***

## Step 2 – Resize settings

1. Enable “Resize” (or equivalent) in the batch actions.
2. Set resizing mode to:
    - Method: **By longest side**.
    - Longest side: **2400 pixels**.
    - Maintain aspect ratio: **On**.
3. Resampling:
    - Use a high‑quality resample algorithm (e.g., **Lanczos**, **Bicubic**, or “Best”).
    - If available, enable anti‑aliasing / high quality mode.

***

## Step 3 – Color / bit depth / profile

1. Ensure the working color space is **sRGB** for output.
2. If there is a “Convert to color profile” or “ICC profile” option:
    - Convert to **sRGB** (not just assign).
    - Embed the sRGB profile in the output, if possible.
3. Confirm output is **8‑bit per channel** (standard for JPEG).

***

## Step 4 – Sharpening after resize

1. Add a sharpening step **after** resizing:
    - Type: “Sharpen” or “Unsharp Mask”.
2. Suggested starting values for Unsharp Mask:
    - Amount: **50–80%**.
    - Radius: **0.4–0.8 px**.
    - Threshold: **0–3**.
3. Goal: mild crispness without halos or crunchy noise; adjust based on preview.

***

## Step 5 – JPEG output and file naming

1. Set output format: **JPEG (.jpg)**.
2. JPEG options:
    - Quality slider: **75%** (or “8–9” on a 0–12 scale, or roughly “High”).
    - Chroma subsampling: default is fine; 4:2:0 is acceptable.
    - Enable “Optimize” / “Progressive” if available for smaller size, keeping quality good.
3. File naming:
    - Keep original base name and add a suffix, e.g., `_2400px`.
    - Example: `IMG_1234.jpg` → `IMG_1234_2400px.jpg`.
4. Output folder:
    - Use a dedicated output directory (e.g., `Photos_2400px_master`).
    - Do **not** overwrite originals.

***

## Step 6 – Save as reusable preset (Photoshop-like “action”)

1. Save the entire batch configuration as a **preset** with a clear name, e.g.,
    - `S22_2400px_8bit_sRGB_JPEG75`.
2. Confirm that:
    - All resize, sharpen, and output options are stored in the preset.
    - Future runs require only:
        - Selecting the input folder.
        - Choosing the saved preset.
        - Running the batch.

***

## Step 7 – Testing and refinement

1. Run the preset on 2–3 representative images.
2. Inspect at 100% zoom:
    - Check that the long edge is exactly **2400 px**.
    - Confirm colors look normal (no weird shifts), meaning sRGB conversion is correct.
    - Check for oversharpening; if halos are visible, lower Amount or Radius.
3. Adjust sharpening or JPEG quality slightly if needed, then re‑save/update the preset.

***

You can hand this as is to a helper tool, or follow it step‑by‑step inside XnView MP’s batch convert dialog to build a repeatable “action‑style” preset tailored to your 2400 px, 8‑bit sRGB, 75% quality workflow.

