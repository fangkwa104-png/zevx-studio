# ZEVX Studio

ZEVX Studio is a browser-based Minecraft avatar workspace. It combines avatar editing, Figura file preparation, Lua editing, and PNG preview capture in one project.

## Workspaces

### Figura Creator
Use this workspace to manage the active project, upload a Minecraft skin, adjust the avatar, edit Lua, and export files.

### Scene & Photo
Use this workspace to choose a background, adjust the camera and brightness, toggle the decorative star, and capture a PNG preview.

Both workspaces share the same active project and 3D preview. Photo capture is separate from Figura exports.

## Features

- Create, rename, switch, and delete projects
- Automatically save project data in the current browser
- Import and export project JSON
- Upload a Minecraft skin in PNG format
- Select the Steve or Alex arm model
- Adjust the avatar using shape presets and sliders
- Choose a chest-size preset
- Adjust joint poses and use pose presets
- Undo and redo supported pose and shape changes
- Import and play ZEVX Emote JSON files
- Edit or import Lua scripts and check brackets
- Choose a scene, camera angle, brightness, and decorative star
- Capture a PNG preview
- Export a skin PNG, `.bbmodel`, Lua script, or ZIP package

## Getting Started

The page loads `skinview3d` and `JSZip` from CDNs, so an internet connection is required.

To run the site locally, open a terminal in the folder containing `index.html` and run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Do not open the page directly as a `file://` URL; the JavaScript modules may not load correctly.

## Deploying with GitHub Pages

1. Create a GitHub repository.
2. Add `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder, then click **Save**.
6. Wait for GitHub Pages to publish the site.

## Project Data and Storage

Projects are stored in the browser's `localStorage`. They are not automatically synchronized between browsers or devices.

Use **Export Project JSON** to create a backup. Use **Import Project JSON** to restore or add a project.

Large skin images may use a substantial amount of browser storage. Export important projects regularly.

## Export Notes

- **PNG:** Captures the current 3D preview.
- **`.bbmodel`:** Exported model file; inspect it in Blockbench before use.
- **Lua:** Exports the text in the Lua editor. The site does not execute Lua.
- **ZIP:** A preliminary bundle of project files. It is not guaranteed to be a ready-to-install Figura avatar package. Verify its contents and test it with Blockbench and Figura before use.

## Limitations

- Preview physics are visual effects in the browser only; they do not create Figura physics.
- The hair effect is an approximation that affects the head; hair is not a separate simulated model part.
- The Lua checker only checks brackets. It does not validate or execute Lua syntax.
- Emote files must use the ZEVX Emote JSON format expected by the app.
- Browser storage is local to the current browser and may be cleared by the user or browser settings.

## Technologies

- HTML, CSS, and JavaScript modules
- [skinview3d](https://github.com/bs-community/skinview3d)
- [JSZip](https://stuk.github.io/jszip/)
