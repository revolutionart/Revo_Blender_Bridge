# Changelog

## 1.1.5

!!! note "Upgrading"
    1. Install 1.1.5 in Blender.
    2. Click **Install / Update All DCC Plugins** under **Integrations** and
       restart the apps you have open.
    3. Create your Painter or Toolbag project. The update button then appears
       below the create button.

    The update buttons only work with projects created with 1.1.5 or later.

### New

- **Update Mesh in Painter** and **Update Mesh in Toolbag** send changed meshes
  to the project you already have open, for bake projects and plain projects.
  Painter keeps your layers, masks, paint strokes and baker settings. Toolbag
  keeps your materials, placement, bake groups, cage offsets and map settings.
  Rebake afterwards if UVs or shapes changed.
- **Include High Poly** also sends the existing `_high` meshes again. Leave it
  off when only the low changed, such as new UVs.
- Choose the channels of new Painter projects under **Utilities > Substance 3D
  Painter > Channels**. Turn on **Set Channels** and tick what you want. The list
  follows the shader picked in Shader Settings, 30 channels for OpenPBR, plus up
  to 32 user channels.
- **Import Textures from Painter** also brings in emission, coat, sheen,
  subsurface, transmission, anisotropy, specular level and diffuse roughness.
  Channels Blender has no input for load as unconnected image nodes.
- **Fit Cage to Meshes** for Toolbag bake projects sizes the cage of every bake
  group to just cover its `_high` mesh. It replaces Estimate Cage Offset.

### Improved

- Create, update, install, texture bake and preset buttons show their result in
  the panel: green with what was done, or red with the reason it failed.
- Creating a Painter project updates the Painter plugin for you.
- **Bake High Textures to Low** has its own **Blender Texture Bake** section.
- **Export to Toolbag** is now called **Create Toolbag Project**.
- Presets have **Save** and **Delete** side by side, and Save writes to the
  preset you loaded.
- The sidebar panel is as tall as its content and no longer has a light border.

### Fixed

- Toolbag cage offsets and the AO, bent normal and height distances were 100
  times too large. They are Blender units again. If you entered tiny values to
  make up for it, reset them.
- Painter shader settings appeared only after Painter had loaded its whole
  library. They are now set as soon as the project opens if it already uses the
  picked shader, such as OpenPBR. Switching to another shader still waits for the
  library.
- Painter's Specular Color now connects to Specular Tint instead of Specular IOR
  Level.

## 1.1.4

### New

- **Bake High Textures to Low** bakes Base Color, Metallic, Roughness and Normal
  from a textured `_high` mesh onto its `_low` mesh, and gives the low a new
  material with those textures. Painter's baker cannot transfer textures, so
  Blender does it first. Blender stays responsive while it bakes, a progress
  panel shows the time left, and Esc cancels.
- Bake cage for that texture bake: **Use Cage**, **Cage Offset** and **Show Cage**,
  which draws the cage around your `_low` meshes while you adjust it.

### Fixed

- The sidebar panel covered Blender's category tabs when the sidebar was dragged
  very narrow.

## 1.1.3

### New

- Painter **Shader Settings** under **Utilities**: pick any of Painter's 17
  starter shaders and its settings for every new Painter project. Painter presets
  store them.
- **Antialiasing** for Painter bake projects, 8x8 by default.

### Fixed

- Substance 3D Painter 12.2 could hang on "Loading scene ..." when REVO Bridge
  started it with a new project.

## 1.1.2

### Improved

- **Name as Low** and **Name as High** keep each mesh's own name and only add
  `_low` or `_high`. Tick **Rename to Group** to give all selected meshes one bake
  group name, as before.

## 1.1.1

### Fixed

- Export to Toolbag, Create Bake Project and sends to ZBrush, Maya or Painter
  could stop working with no error. Windows Storage Sense or a temp cleaner
  deleted the bridge's private token from `%TEMP%\REVO_Bridge`. The bridge now
  restores the token itself, and Toolbag exports are never dropped silently.
- **Restart** in **Integrations** could not stop a bridge server in that state.
  It now replaces it, and Blender does the same when it starts.

## 1.1.0

### New

- Substance 3D Painter bake projects: **Create Low/Low Bake** and **Create
  Low/High Bake**. Name meshes `_low` / `_high` and REVO Bridge sets up a new
  Painter project with the high mesh loaded in the baker, your chosen mesh maps
  enabled and By Mesh Name matching for multiple groups. You bake in Painter.
  See [Bake Project](painter.md#bake-project).
- Painter bake settings under **Utilities**: Bake Resolution, Match By Mesh Name
  and all ten mesh maps.
- **Help** tab with links to this documentation, Discord and ArtStation.

### Improved

- Redesigned sidebar: icon tabs on the left, and each app (ZBrush, Toolbag,
  Painter, Maya) in its own collapsible section, collapsed by default. Click
  anywhere on a header to open it. See [User Interface](user-interface.md).
- Color-coded sections make the panel easy to scan, so you can quickly find the
  tools you need. Each app keeps the same color and order on every tab.
- Taller, grouped Install / Update and Uninstall buttons on the
  **Integrations** tab.

### Fixed

- Marmoset Toolbag showed the REVO Bridge plugin twice under **Edit > Plugins**.
  Install / Update now installs a single copy and removes the extra one.
- Substance 3D Painter now shows the real error when project creation fails.

## 1.0.0

Initial public release.

- Exchange meshes, rigs, scenes, textures and materials between Blender, ZBrush,
  Maya, Marmoset Toolbag 5 and Substance 3D Painter.
- Windows 10 / 11, x64 and ARM64.
- Supports Blender 4.2 and newer.
- Automatic import from Maya, ZBrush, Toolbag and Painter.
- Maya rig exchange through FBX or USD, including joints, skinning, blend shapes
  and animation.
- Substance 3D Painter projects with texture round-trips back to Blender
  materials, UDIMs and UE5 ACES 2.0 color setup.
- Toolbag Baker project setup with presets, maps and material workflows.
- One-click install, update and uninstall of every DCC plugin.
