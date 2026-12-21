<p align="center"><img src="docs/stylus-icon.png" width="96" height="96" alt="Stylus app icon"></p>

<h1 align="center">Stylus</h1>

<p align="center"><strong>Stylus is the Cursor for graphic design.</strong><br>Sketch it, describe it, or both, on one canvas you share with Codex or Claude.</p>

<p align="center">
  <strong>Download Stylus</strong> for
  <a href="https://github.com/visioncortex/stylus/releases/download/1.0.0/Stylus_1.0.0_universal.dmg">macOS</a> ·
  <a href="https://github.com/visioncortex/stylus/releases/download/1.0.0/Stylus_1.0.0_x64-setup.exe">Windows</a> ·
  Linux (<a href="https://github.com/visioncortex/stylus/releases/download/1.0.0/Stylus_1.0.0_amd64.deb">.deb</a> / <a href="https://github.com/visioncortex/stylus/releases/download/1.0.0/Stylus_1.0.0_x86_64.rpm">.rpm</a>) ·
  <a href="CHANGELOG.md">Release notes</a>
</p>

- [Agentic graphic design](#agentic-graphic-design-1)
- [Local generative models](#local-generative-models)
- [Drawing and effects](#drawing-and-effects)
- [Typography](#typography)
- [Tables, diagrams and charts](#tables-diagrams-and-charts)
- [History and files](#history-and-files)
- [Your artwork belongs to you](#your-artwork-belongs-to-you)
- [Get started](#get-started)

<br>

Most AI image tools give you a flat picture and a "try again" button. Stylus gives you a full vector editor with shapes, gradients and layers.

You and the agent work in the same project, with one shared edit history. Ask for six directions, then pick the best one and finish it yourself.

<br>

## Agentic graphic design

https://github.com/user-attachments/assets/b01298e7-001b-4c3a-b84a-3700067b5559

<p align="center"><em>Brand identity, logos, typography and visualizations: you art-direct, the agent explores, and you both edit the same artwork. In this demo, Purrfect Cup goes from three logo directions to a café poster, a shopfront and a takeaway cup in one Stylus project.</em></p>

<br>

## Why Stylus

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>One canvas, two pairs of hands</h3>
      <p>The agent edits real artwork in your project, so its changes can be selected, tweaked and undone like your own.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Everything stays editable</h3>
      <p>Booleans, warps, effects, charts and traced artwork stay live, so you can still change them later.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Every direction is kept</h3>
      <p>Branched history records each edit and who made it, so exploring never costs you a version you liked.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Local models, local files</h3>
      <p>Vectorization and image generation can run on your machine, and projects are self-contained files on your device.</p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>Your artwork belongs to you</h3>
      <p>The file format, renderer and editing engine are open source, so you can keep your artwork forever without paying any company. <a href="#your-artwork-belongs-to-you">More below</a>.</p>
    </td>
  </tr>
</table>

<br>

## Agentic graphic design

Work with Codex or Claude the way you'd work with a designer sitting next to you: point at things, ask for alternatives, and keep the ones you like.

<table>
  <tr>
    <td width="50%"><img src="assets/demos/sketch-to-vector.webp" width="400" alt="Three hand-drawn cats become colour illustrations in the same poses"></td>
    <td width="50%" valign="middle">
      <h3>Sketch to vector</h3>
      <p>Bring a rough sketch, direct the colours and poses in chat, and get back clean, editable vector paths.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="middle">
      <h3>Redraw with an agent</h3>
      <p>Ask for a new pose, such as "make this cat jump", and the revised asset updates everywhere it is placed.</p>
    </td>
    <td width="50%"><img src="assets/demos/redraw-with-agent.webp" width="400" alt="An agent redraws a cat illustration into a jumping pose"></td>
  </tr>
</table>

**Also included**

- **Project and asset threads.** Talk about the whole project, or open a focused thread on a single asset.
- **Point instead of describing.** Share a selection or mark a canvas region so the agent sees exactly what you mean.
- **Cross-project reference.** Give a thread read-only access to another project, such as an existing brand identity, to stay on brand.

<br>

## Local generative models

Raster images are first-class assets. You can trace them, cut them out, paint on them and restore earlier versions.

<table>
  <tr>
    <td width="50%"><img src="assets/demos/vectorize-with-vtracer.webp" width="400" alt="A raster cat illustration being vectorized with VTracer"></td>
    <td width="50%" valign="middle">
      <h3>Vectorize with <a href="https://github.com/visioncortex/vtracer">VTracer</a></h3>
      <p>Turn any raster into curves or line art, and compare the trace with the original as you tune its settings.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="middle">
      <h3>Generative fill</h3>
      <p>Paint a rough shape, say what it should become, such as a handbag or a belt, and a local model paints it into the photo.</p>
      <p><sub>Photo by <a href="https://unsplash.com/@danewett?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">Dane Wetton</a> on <a href="https://unsplash.com/photos/woman-holding-cup-walking-beside-wall-Tl80dkNQE5A?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">Unsplash</a></sub></p>
    </td>
    <td width="50%"><img src="assets/demos/generative-fill.webp" width="400" alt="Brushed areas on a photo become a handbag, a belt and windswept hair"></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/demos/extract-subject.webp" width="400" alt="A person cut out of a photo onto a transparent background"></td>
    <td width="50%" valign="middle">
      <h3>Extract subject</h3>
      <p>Describe what to keep and what to leave out, and a local model cuts the subject out onto a transparent background.</p>
      <p><sub>Photo by <a href="https://unsplash.com/@farshadsheikhzadeh?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">Farshad Sheikhzadeh</a> on <a href="https://unsplash.com/photos/a-woman-sitting-on-the-ground-next-to-a-car-IUR8isHHmgI?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText">Unsplash</a></sub></p>
    </td>
  </tr>
</table>

**Also included**

- **Paint brush and luma masks.** Retouch an image with the paint brush, or paint its luma mask to hide and reveal parts of it.
- **Remove background.** Remove a solid background in one click.
- **Asset versions.** Each image keeps its own versions, and you can restore one without affecting the rest of the project.

<br>

## Drawing and effects

The precision tools you'd expect from a professional illustration app, and they stay live after you use them.

<table>
  <tr>
    <td width="50%"><img src="assets/demos/live-geometry.webp" width="400" alt="Unite, subtract, intersect and offset shapes that stay editable"></td>
    <td width="50%" valign="middle">
      <h3>Live geometry</h3>
      <p>Unite, subtract, intersect or offset shapes; the originals stay editable and the result follows every move.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="middle">
      <h3>Variable-width strokes</h3>
      <p>Widen a line at one anchor and taper it at the next to give it the weight of a real brushstroke.</p>
    </td>
    <td width="50%"><img src="assets/demos/variable-width-stroke.webp" width="400" alt="A stroke widens and tapers between anchors on a bird illustration"></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/demos/gradients.webp" width="400" alt="Linear, radial and mesh gradients edited on the canvas"></td>
    <td width="50%" valign="middle">
      <h3>Gradients</h3>
      <p>Drag colour stops, move a radial focus point, or bend a mesh, all directly on the canvas.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="middle">
      <h3>Nested graphics and live effects</h3>
      <p>Place one illustration many times and give each placement its own crop, adjustments or colour treatment.</p>
    </td>
    <td width="50%"><img src="assets/demos/nested-graphic-and-live-effect.webp" width="400" alt="One landscape illustration shown twice with different colour effects"></td>
  </tr>
</table>

**Also included**

- **Pen and Pencil.** Draw precise Bézier curves or sketch freehand, then refine anchors and handles with Direct Select.
- **Reusable assets.** Edit a logo once and every artboard that uses it updates.
- **Infinite canvas and artboards.** Explore freely, then arrange artboards for a presentation or a print layout.
- **Effects panel.** Brightness, contrast, blur, drop shadows and clipping masks are all in one place, and you can change them at any time.

<br>

## Typography

Type that behaves like type: it reflows, follows paths and stays editable through every effect.

<table>
  <tr>
    <td width="50%"><img src="assets/demos/typography.webp" width="400" alt="Justified, fitted and shape-flowed text examples"></td>
    <td width="50%" valign="middle">
      <h3>Text that fits</h3>
      <p>Justify a column, fit text to a box, or flow a paragraph inside any shape; it reflows as you resize.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="middle">
      <h3>Shape effects</h3>
      <p>Set lettering along a curve or warp a word into an arch, fisheye or twist, and the text stays editable.</p>
    </td>
    <td width="50%"><img src="assets/demos/shape-effects.webp" width="400" alt="Text on a path and an arch-warped STYLUS wordmark"></td>
  </tr>
</table>

**Also included**

- **Project themes.** Share colours and type styles across artboards so a poster, a menu and a slide deck stay consistent.
- **Full paragraph control.** Letter and word spacing, case, indents, paragraph spacing and line height are all in the Typography panel.

<br>

## Tables, diagrams and charts

Put structured content, flowcharts and data on the same canvas as your illustrations.

<table>
  <tr>
    <td width="50%"><img src="assets/demos/bullets-and-table.webp" width="400" alt="A bulleted launch plan beside an editable milestone table"></td>
    <td width="50%" valign="middle">
      <h3>Bullets and tables</h3>
      <p>Organise content into bulleted lists and editable tables; double-click a cell to edit it, then press Tab to move to the next.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="middle">
      <h3>Connectors</h3>
      <p>Link shapes into diagrams, and the arrows stay attached and reroute as you rearrange them.</p>
    </td>
    <td width="50%"><img src="assets/demos/connectors.webp" width="400" alt="Idea, Draft and Review boxes linked by connectors that follow a dragged box"></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/demos/graph-and-chart.webp" width="400" alt="Bar, line and donut charts with an editable data table"></td>
    <td width="50%" valign="middle">
      <h3>Charts</h3>
      <p>Bar, line and pie charts are driven by real data; edit a value or import a CSV and the artwork updates.</p>
    </td>
  </tr>
</table>

<br>

## History and files

Every edit is kept, so you can explore freely. Bring in the artwork you already have, and export exactly what you need.

<table>
  <tr>
    <td width="50%"><img src="assets/demos/branched-history.webp" width="400" alt="The History panel lists recent edits and checkpoints"></td>
    <td width="50%" valign="middle">
      <h3>Branched history</h3>
      <p>Jump back to any earlier edit, branch off in a new direction, and pin your favourites as named checkpoints.</p>
    </td>
  </tr>
</table>

**Also included**

- **Clear authorship.** History shows which edits came from you and which came from the agent.

<table>
  <tr>
    <th width="20%"></th>
    <th align="left">Formats</th>
  </tr>
  <tr>
    <td><strong>Import</strong></td>
    <td>SVG, XSVG, PDF, AI, EPS</td>
  </tr>
  <tr>
    <td><strong>Export</strong></td>
    <td>Individual artboards as SVG or PNG, a set of pages as a multipage PDF, or the editable artwork as XSVG</td>
  </tr>
  <tr>
    <td><strong>Save</strong></td>
    <td>Stylus saves your edits to a self-contained file on your device</td>
  </tr>
</table>

<br>

## Your artwork belongs to you

Stylus saves your work in open formats, and the code that reads, renders and edits them is open source. You can keep your artwork forever without paying any company, and build your own automation workflows on top of it.

<table>
  <tr>
    <td width="30%" valign="top"><h3><a href="https://github.com/visioncortex/xsvg">xsvg</a></h3>Format and renderer</td>
    <td valign="top">An XML graphics format that compiles to plain SVG, adding text layout, live diagrams, mesh gradients and variable-width strokes.</td>
  </tr>
  <tr>
    <td width="30%" valign="top"><h3><a href="https://github.com/visioncortex/xsvg-kit">xsvg-kit</a></h3>Editing engine and project format</td>
    <td valign="top">The engine that powers Stylus: the document model, editing operations, rendering and the <code>.xsvgproj</code> project format, which carries every edit and branch of your history.</td>
  </tr>
</table>

- **Keep it forever.** Open-source tools can always read your files, with no subscription required.
- **Automate it.** Script exports, batch edits or whole pipelines with the same libraries Stylus uses.

<br>

## Get started

1. **Download Stylus** for [macOS](https://github.com/visioncortex/stylus/releases/download/1.0.0/Stylus_1.0.0_universal.dmg), [Windows](https://github.com/visioncortex/stylus/releases/download/1.0.0/Stylus_1.0.0_x64-setup.exe) or Linux ([.deb](https://github.com/visioncortex/stylus/releases/download/1.0.0/Stylus_1.0.0_amd64.deb) / [.rpm](https://github.com/visioncortex/stylus/releases/download/1.0.0/Stylus_1.0.0_x86_64.rpm)).
2. **Go through Welcome.** On first launch, the Welcome dialog walks you through setup:
   - **VTracer.** Sign in with Google or Microsoft to activate vectorization on your device.
   - **Local models.** Install FLUX.2 Klein to generate artwork on your device. It also powers Generative fill and Extract subject.
   - **Agents.** Install Codex or Claude Code and sign in with its CLI.

   You can skip any step and finish it later in **Settings**.
3. **Take the tour.** Finishing Welcome opens the Stylus Tour, an editable sample project with a hands-on "Try it" on every page. Reopen it any time from **Help → Open Stylus Tour**.

<br>

<p align="center"><a href="CHANGELOG.md">Release notes</a> · <a href="https://github.com/visioncortex/stylus/releases">Download</a></p>
