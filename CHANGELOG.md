# Stylus changelog

## 1.0.12 — Pixel selections and object opacity (2027-01-01)

- In a raster asset, drag a rectangle with **Pixel select**, then right-click. Choose **Copy** to copy the selected pixels with transparency, or **Make new asset** to save the selection as a separate raster asset in the same project.
- Adjust opacity for one or more selected objects under **Effects → Adjustments → Opacity**. Drag the slider to preview the change live, or enter an exact percentage.
- VTracer: better handling of GPT Image generated transparent PNGs

## 1.0.11 — AI photo upscale and compact export (2026-12-30)

- Open a raster asset and choose **AI upscale** to enlarge it 2× or 4× with local FLUX.2 Klein. Stylus matches the photo’s colour and tone and uses the original to guide fine detail. You can also remove noise or film grain. The result is saved as a new asset version.
- Choose **Compact export** when exporting XSVG to shrink embedded images to their largest placement and preserve transparency. The full-resolution originals stay in your project.
- Set **DPI scale** when exporting PNG, WebP or JPEG. Use 200% for twice the artboard’s pixel dimensions or 50% for half.

## 1.0.10 — Side-by-side editing (2026-12-27)

- Keep a reference open beside your artwork, or edit an asset alongside the project that uses it. With two tabs open, right-click a tab and choose **Split side by side**, or drag it onto either half of the canvas.
- On Linux, pinching the trackpad now zooms the artwork and keeps the interface at its current size.
- Updated VTracer to 1.1.0. The Stylus knowledge base is available from **Help → Knowledge base**.

## 1.0.9 — Installed fonts and chat previews (2026-12-24)

- Choose **System** in the font picker to search fonts installed on your computer. **Format → Convert to path** works too.
- Raster and vector artwork attached to a new project brief now appears as named thumbnails in the agent conversation.
- Codex now prefers GPT Image for logos, photographs and typography, and local FLUX.2 for clipart. You can ask for a specific image generator.
- **Help → Change Log** fetches the latest notes each time you open it.

## 1.0.8 — Linux clipboard colour (2026-12-24)

- Photos copied from Firefox on Linux now keep their colour when pasted onto the canvas or imported as a new project.
- The toolbar now hides **Artboard definitions** in documents that don’t support artboards.

## 1.0.7 — Selecting overlapping images (2026-12-23)

- Click the visible part of a cropped image to select it. Click through transparent pixels to select the artwork underneath.
- Stylus now checks for updates on every launch and once an hour while it’s running.
- Agents now have links to the official XSVG documentation and compiler reference for questions about the format.

## 1.0.6 — PDF text and local generation on macOS (2026-12-23)

- A PDF heading that changes style partway through a line can now import as one editable text object, with the spacing between words preserved.
- Fixed a version check that prevented the local image-generation runtime from installing on macOS 15.

## 1.0.5 — VTracer handoff and agent annotations (2026-12-23)

- Choose **Open in Stylus** in VTracer to open a trace as a new editable project.
- Mark several regions on a vector canvas or raster asset in one agent message. Click a region in the conversation to see it on the canvas again.
- Add a table from **Insert → Table**, or use **Swap fill and stroke** in the command palette.
- Pasted JPEGs keep their original bytes when available. Stylus stores pasted PNGs and raster edits as lossless WebP when that saves space.
- PDF imports keep lines with custom letter spacing in their paragraphs and preserve image masks used in effects such as drop shadows.
- Line-art tracing now reports progress through processing, decoding, and optimisation. Stylus also lets you know when a new VTracer engine is available.

## 1.0.4 — In-app updates (2026-12-21)

- An update card lets you read what’s new, follow the download, and restart when you’re ready. Stylus saves your workspace before installing the update.
- PDF imports better preserve paragraph structure, gaps made with repeated spaces, and the proportions of script lettering when a font needs a substitute.

## 1.0.3 — Large-photo export (2026-12-21)

- Fixed an export failure on artboards containing large, full-resolution photos.
- The export window stays out of sight on Windows and Linux.

## 1.0.2 — Raster brush and chat docking (2026-12-21)

- Fixed a Windows issue that prevented brush strokes from being applied to raster assets.
- Agent chat opens beside the thread list on the left by default and remembers your choice if you dock it on the right.

## 1.0.1 — Desktop menus (2026-12-20)

- Fixed missed clicks in the compact desktop menu. You can open a menu and choose a command on the first click.
- About and the updater now show the same release version. The build number is listed separately in About.

## 1.0.0 — Initial release (2026-12-20)

Stylus brings vector drawing, page layout, and an agent conversation into one desktop editor. You can ask for six colour studies, place them side by side, and take the strongest one into a finished poster in the same project.

### Agents and project history

- Work with Codex or Claude in a project thread, or open a thread on an individual asset. Share a selection or mark a canvas region so the agent can inspect the exact artwork you mean.
- Give a thread read-only access to another project for reference. An agent working on a new poster can consult an existing brand identity for its logo, colours, and typography.
- See who made each edit in History. Save a named checkpoint, revisit an earlier state, or branch from it to try another direction.

### Drawing, type, and layout

- Draw Bézier curves with Pen, sketch freehand with Pencil, and adjust anchors, handles, and stroke widths with Direct Select. Boolean operations and offsets stay editable as their source shapes change.
- Edit linear, radial, and mesh gradients directly on the canvas. Set text on a path, flow paragraphs inside shapes, and reuse theme colours and type styles across artboards.
- Explore on an infinite canvas or arrange artboards for a presentation or print layout. Place a reusable vector asset on several artboards and edit it once to update every instance.

### Raster and vector assets

- Use VTracer to turn a sketch into vector artwork or trace it as line art. Reopen the trace, adjust its settings, and compare the result against the original before saving.
- Paint on raster assets, remove a solid background, or fill a selected region using a local generative model. Restore an earlier asset version while keeping the rest of the project in place.

### Files and export

- Import SVG, XSVG, PDF, AI, and EPS artwork. Stylus saves edits to a self-contained project in your workspace.
- Export chosen artboards as individual SVGs or PNGs, a multipage PDF, or an editable XSVG snapshot.

For a guided introduction, open **Help → Open Stylus Tour**.
