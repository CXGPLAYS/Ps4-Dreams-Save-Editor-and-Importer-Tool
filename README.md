# Dreams Save Editor & Importer

A Windows desktop tool for editing a **decrypted Dreams (PS4) save** and importing your own **3D models, images and audio** into it as real, editable Dreams creations.

Edit your profile, imps, creations and photos, and bring outside content into Dreams.

![Screenshot](Profile-Preview.png)
![Screenshot](3d-Model-Viewer-Preview.png)

> [!NOTE]
> **This tool was developed with the assistance of Artificial Intelligence (AI).** AI was used to help with parts of the development process, including programming assistance, troubleshooting, suggestions, and/or improvements. The final tool, its implementation, and any modifications were reviewed and put together by me.

---

## Table of Contents

- [Before You Start](#before-you-start)
- [Getting Started](#getting-started)
- [Profile](#profile)
- [My Imps](#my-imps)
- [My Creations](#my-creations)
- [My Photos](#my-photos)
- [PC Model Importer](#pc-model-importer)
- [Image Importer](#image-importer)
- [Audio Importer](#audio-importer)
- [Backups and Save Safety](#backups-and-save-safety)
- [Interface and Settings](#interface-and-settings)
- [Tips and Known Limitations](#tips-and-known-limitations)
- [Credits](#credits)

---

## Before You Start

- **Windows only.**
- You need a **decrypted** Dreams save folder (tested with title ID **CUSA08010**). The folder should contain `metadata.json`, a `blobs` folder and `sce_sys/param.sfo`.
- This tool does **not** decrypt or encrypt saves, and it doesn't send saves back to your PS4. Use your usual save tools for those steps.
- **Always keep a backup of your save.** The tool has a backup button built in (see [Backups and Save Safety](#backups-and-save-safety)).

---

## Getting Started

1. Download and run **Dreams Save Editor & Importer Setup.exe**. You can add a desktop shortcut and launch the tool when setup finishes.
2. At the top of the window, click **Browse…** and choose your decrypted Dreams save folder. The tool remembers it next time.
3. The first time you open a save, the tool recommends making a backup. Click the gold **Backup Save** button in the top-right corner to make one.
4. Use the tabs to edit your save or import new content. Changes are written straight into the selected save folder.
5. When you're done, encrypt the save and put it back on your PS4 with your usual tools.

> **Tip:** if you change your save in Dreams, decrypt it again and open the new copy in the tool so you're always working on the latest version.

---

## Profile

See and edit your Dreams profile the way it looks in the game.

- Shows your **PSN name, level, description, equipped imp, profile background**, a **My Creations** preview and your **My Homespace** cover.
- **Edit your level:** click it and type. Press **Enter** to finish.
- **Edit your description:** click it and type. **Enter** finishes editing and **Shift+Enter** starts a new line. Long descriptions scroll with the mouse wheel or touchpad and fade at the edges.
- **Change the colour scheme** that themes your profile.
- **Save** keeps your changes. Leaving with unsaved changes asks you to **Save, Discard or Cancel**.

> To see profile level and description changes in Dreams, the save needs to be uploaded to Cloud Storage (this requires PlayStation Plus).

---

## My Imps

- Browse your save's imps and your own library of custom imps.
- **Import** an imp, **export** one (with its picture), **delete**, **refresh** and **equip**.
- Double-click an imp to equip it.
- Imps without a picture get one drawn automatically from the imp's data.

![Screenshot](My-Imps.png)

---

## My Creations

Browse and manage every creation in your save.

- A scrolling gallery of all your creations with **search**, **filters** and **sorting**. Scroll with the mouse wheel, touchpad, drag or keyboard.
- **Limits Info** shows how much of your save's local limits you've used.
- **Refresh** reloads the list when your save has changed (and tells you when nothing has changed).
- **Add Blank Creation:** make a new empty **Element, Scene, Dream or Collection**.

![Screenshot](My-Creations-Preview.png)

### Editing a creation

Select a creation and click the **edit (pencil)** button to open its page:

- Change its **title**, **description**, **category** and **colour scheme**.
- Descriptions support Dreams-style formatting (such as bold and headings) and emoji shortcodes, with a live preview.
- See **shape and paint counts** for elements and scenes.
- **Set Background Photos:** choose up to 3 covers from the default cover and your saved photos, and drag to reorder them.
- **Duplicate** a creation (the copy gets its own new IDs) or **delete** it.
- **Set As Homespace / Remove As Homespace** for scenes. If you're replacing a homespace that's already set, the tool asks first and offers to back up your save.

> **Homespace note:** your save needs a homespace slot. If it doesn't have one, place something in your homespace in Dreams and save, then decrypt your save again and open the new copy in this tool.

![Screenshot](Edit-Creation-Preview.png)

---

## My Photos

- A gallery of your local photos and covers. Click to select and double-click to view full size.
- **Add Photo:** add a picture to your save and choose which creation it belongs to.
- **Set Background Photo** for your profile.
- **Save Image:** export a photo as a JPEG wherever you like (this never changes your save).
- **Delete** photos and check your **Limits Info**.

![Screenshot](My-Photos.png)

---

## PC Model Importer

Turn 3D models into native, editable Dreams sculptures.

### Supported files

- **GLB/glTF and many other common 3D model formats** are supported, plus **.zip files** that contain a model.
- If a file or zip holds several models, you choose which one(s) to import, and the main model is marked **Recommended**.

### Previewing your model

- A 3D viewer shows your model. **Drag** to rotate, use the **wheel** to zoom and **right-drag** to pan. **Reset View** puts the camera back.
- **Turn X / Turn Y / Turn Z** rotate the model a quarter turn at a time, in case it was exported lying down or facing the wrong way.
- The model's **triangle count** is shown, and hovering it shows the model's wireframe.
- **Adjust Height** sets the model's final size against a puppet-sized reference.

### Import method

- **Default:** rebuilds the model out of smooth, blended Dreams shapes (spheres, boxes, cylinders and more). It recognises simple shapes when they fit and keeps real openings in the model.
  - **Detail:** Low, Medium, High or Max (default). Higher detail is more accurate but uses more shapes.
  - **Round Low-Poly:** an on/off option that smooths out the flat, faceted look of low-poly models.
- **Polygon Sculpting:** uses many small shapes for a very close match to the original surface. High triangle count models use more in-game thermo with this method.

### Sculpt structure

Choose how the model is split into sculpts (for both import methods). Hover a choice to see the model coloured by the sculpts it will make.

- **By Mesh (default):** one sculpt per mesh in the model.
- **By Bone:** for rigged models, rigid pieces get one sculpt per bone. Turn on **Combine Meshes per Bone** to merge meshes that share a bone. (Only shown for models with bones.)
- **By Piece:** one sculpt per separate loose piece.
- **One Sculpt:** everything in a single sculpt, great for props.

Identical parts (even moved, rotated or mirrored copies) are saved as **live clones** in Dreams automatically, so editing one updates all of them.

### Textures

- **Import Textures** (on/off) paints the model's colours and textures onto the sculpt with real Dreams paint, using **Smart Paint**.
- **Texture Quality:** 25%, 50%, 75% (default), 100% or **Max** (more paint for the most detail). Lower quality uses less paint and can help thermo.

### After importing

- The viewer switches to the finished Dreams version of your model, with its shape and paint counts.
- The creation gets a cover rendered on a cloud-sky background.
- In Dreams, use **Adjust Detail** to tune the detail and thermo.

> Imported models can use a fair amount of thermo. Importing one asset at a time is recommended over whole maps or buildings with interiors.

![Screenshot](Pc-Model-Importer-Preview.png)

---

## Image Importer

Turn pictures into Dreams elements.

- Supports **PNG, JPEG, WebP, BMP and TIFF**.
- Every image keeps its aspect ratio and is centred on the creation.

### Import methods

- **Sculpt (default):** a thin sculpted panel with the picture painted on the front using Smart Paint.
  - **Texture Quality:** 25%, 50%, 75%, 100%, or Max.
- **Paint:** builds the picture from square Dreams **paint flecks**. Transparency is kept, including see-through pixels. *(Inspired by coynem's importer.)*
  - **Resolution** (pixels on the longest side): 50, 150, 300, 450 or 900, or **Custom** to type any size from 8 to 900.

![Screenshot](Image-Importer-Preview.png)

### Extras

- Pixel-art images keep their crisp pixels.
- Add a **name** and **description** before importing. The description box scrolls with the wheel or touchpad.

---

## Audio Importer

Turn sound files into Dreams sound gadgets.

- Load an audio file and see its **waveform**.
- **Play, Pause and Stop** to preview, and click or drag on the waveform to jump around.
- **Trim** with the draggable handles or by typing start and end times, and **Reset trim** to undo.
- **Volume** slider (80% is normal volume).
- Pick a category: **Sound Effect, Instrument or Music**.
- You can keep listening while the import runs.
- It saves an **Element** with a single **sound gadget**, ready to use in Dreams.

![Screenshot](Audio-Importer-Preview.png)

---

## Backups and Save Safety

- **Backup Save** (gold button, top right) makes a full dated copy of your save, and the folder button next to it opens your backups.
- Imports only **add** new data. Your existing creations, photos and profile aren't touched.
- If an import is **cancelled**, fails, or the save changes while importing, **nothing is written** and your save stays exactly as it was.
- Every import shows a **progress bar, percentage and Cancel button**.
- Errors appear as a clear pop-up card, and the details are written to a log file you can share if you need help.
- Closing the tool always finishes safely.

---

## Interface and Settings

- A Dreams-inspired interface with an animated background, smooth tab transitions and glowing buttons.
- **Background music** with its own volume slider.
- **Interface sounds** for hovering and clicking, including in pop-up windows.
- **Keyboard friendly:** **Enter** finishes typing in any field. In descriptions, **Shift+Enter** adds a new line.

---

## Tips and Known Limitations

- Previews and covers are close approximations. How things look and how much thermo they use can differ in Dreams.
- Big or complex models can take a while to import. Watch the progress bar and timer.
- Large imports (whole maps, buildings with interiors) may not fully appear or may glitch because of thermo. Import one asset at a time when you can.
- Always keep a backup of your save before making big changes.

---

## Credits

- Please **credit the original creators** of any models, images or sounds you import. Name them, and where you found their work, in the imported creation's description.
- Paint-method image importing was inspired by **coynem's importer**.
- *Dreams* is a trademark of Sony Interactive Entertainment. This is an unofficial fan-made tool and isn't affiliated with or endorsed by Sony or Media Molecule.

That's pretty much it! Enjoy using this tool!
**Youtube Channel** - https://www.youtube.com/@CallOfXGamer

![Screenshot](logo.png)
