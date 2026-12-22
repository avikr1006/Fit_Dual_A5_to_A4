# Fit_Dual_A5_to_A4
Free web tool to arrange two A5 images on a single A4 landscape sheet with precision cutting marks and PNG/PDF export.
✂️ Single/Dual_A5_into_A4 — A4 Landscape Dual-A5 Print & Cut Studio

A lightweight, browser-based studio to arrange two A5 images side-by-side on an exact A4 Landscape (297 × 210 mm) sheet with millimeter-level alignment, customizable center cutting marks, image enhancement, and Native DPI / Vector Cut Line PDF export.

Built as a single, zero-dependency HTML file—runs 100% locally in your browser (desktop & mobile) with complete privacy.

✨ Features

📐 Exact A4 / A5 Geometry

A4 Landscape Canvas: Exact 297 × 210 mm layout divided strictly into two 148.5 × 210 mm A5 halves.

Strict Clipping: Left and Right A5 images never bleed into each other.

3mm Printer Margin Guide: Optional screen-only safe-zone overlay for non-borderless printers (e.g., Epson EcoTank L6460). Excluded automatically from PDF, PNG, and Print outputs.

🎯 Precision Positioning & Controls

Easy Upload: Click or drag-and-drop images directly into the Left or Right A5 slot.

Quick Actions: Swap Left & Right, duplicate Left → Right (L → R), or remove active image.

Transform Tools: Toggle Fill (Cover) / Fit (Contain), zoom (50%–200%), and rotate in 90° increments.

Millimeter Nudging: Move images using the on-screen D-pad, exact X / Y (mm) numeric inputs, direct mouse/touch drag, or keyboard arrow keys.

🪄 Image Enhancement (Live + Export)

Sharpen Edges (0%–100%): Fast client-side unsharp mask to crisp up photos, text, and artwork.

Crisp Line-Art (B&W): Converts coloring pages and line drawings to a pure white background with bold, clean black lines.

✂️ Customizable Center Cutting Line (148.5 mm)

Styles:

Solid — Full vertical line from top to bottom.

Dashed — Evenly spaced dashed line.

3 Marks — Minimal cut ticks at the Top, exact Middle (105 mm), and Bottom (5mm, 8mm, or 12mm length) so stray marks don't remain after trimming.

Thickness & Color: 0.2mm, 0.3mm, or 0.5mm in Light, Gray, Black, or Cyan.

Vector PDF Cut Line: Always drawn as a true vector path in PDF exports so it prints razor-sharp at your printer's maximum hardware resolution.

🖼️ Smart DPI Detection & Flexible Export

Live Resolution & DPI Calculation: Automatically displays each uploaded image's pixel resolution and calculated effective DPI on A5 (5.85" × 8.27").

Native DPI Mode (Recommended):

PDF: Embeds each A5 image at its own original DPI (zero quality loss, minimal file size) + Vector Cut Line.

PNG & Direct Print: Automatically uses the highest native DPI of the two images.

Manual DPI Overrides: Export at 300, 600, 900, or 1200 DPI anytime, with smart upscale warnings when the chosen DPI exceeds your source image resolution.

⌨️ Keyboard Shortcuts

Shortcut

Action

↑ ↓ ← →

Nudge active A5 image by selected step (0.2mm, 0.5mm, or 1.0mm)

Shift + Arrow Keys

Fast nudge by 2.0mm

🚀 How to Use

Open the live web app (via GitHub Pages) or double-click index.html locally in any modern browser.

Upload or drag-and-drop your images into Left A5 and Right A5.

Adjust zoom, position, sharpening, or Crisp Line-Art (B&W) as needed.

Pick your preferred center cutting line style (Solid, Dashed, or 3 Marks).

Click Download A4 PDF (recommended for printing), PNG, or Print.

In your printer dialog, select A4 Landscape and set scaling to Actual Size (100%).

🛠️ Tech Stack

HTML5 Canvas — High-DPI rendering & client-side image processing

Tailwind CSS (CDN) — Responsive UI

jsPDF (CDN) — Exact 297 × 210 mm PDF generation with vector cutting lines

Lucide Icons (CDN) — Clean UI icons

🔒 Privacy

All image processing, sharpening, and PDF/PNG generation happen entirely inside your browser. No images or files are ever uploaded to any server.

📄 License

Free to use, modify, and share for personal and commercial print workflows.
