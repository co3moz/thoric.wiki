The **Templates** page of a Bilskirnir dashboard lists the ready-made images kept in this wiki. **Install** opens **Build image** filled in from the template, so you see its script before anything runs. The browser reads the files directly from the wiki; the manager never fetches them. `TEMPLATES_URL` in an installation's `.env` points the page at another list, or turns it off with `none`.

## Templates

| Template | What it builds |
| --- | --- |
| `chrome` | Google Chrome as the desktop's browser: the panel's browser button, a desktop icon and links from other applications open it. A new profile skips the welcome, sign-in and default-browser pages, uses Chrome's own password store instead of a keyring, and a container that was stopped does not bring the Restore pages bubble. Signing in stays possible from the profile menu. |
| `vscode` | Visual Studio Code with Git, opened from a panel button or a desktop icon, or with `code .` in a terminal. It shows no WSL question, no keyring dialog, no Copilot sign-in screen, no workspace trust prompt and no welcome page; signing in stays possible from the title bar. Git uses `code --wait` as its editor. A new container asks for the name and email your commits use. |
| `unity-dev` | Unity Hub, Google Chrome and MCP for Unity for an agent on another machine. The project arrives in a workspace volume after the container exists; `unity-dev prepare` installs the editor version the project names. `unity-dev open` starts the editor with MCP for Unity on `MCP_PORT`, which the manager proxies at `/api/containers/ID/ports/PORT/mcp` for the MCP token. `unity-dev changes` archives what changed. Create the container with that port in its `ports` setting. |
| `chrome-mcp` | Google Chrome driven by an agent through Playwright MCP, by the page's structure (accessibility tree, clicks by reference, forms, network and storage) as well as by Bilskirnir's screen tools. The agent's Chrome is a profile of its own, apart from the desktop's ordinary Chrome, with its own panel button and desktop icon; it opens on the desktop with the first tool that needs it, and signing in there by hand gives the agent the same session. The profile lives in a volume of the container's own, so a reset keeps the sign-ins. Playwright MCP listens on `MCP_PORT`, which the manager proxies at `/api/containers/ID/ports/PORT/mcp` for the MCP token; create the container with that port in its `ports` setting. `CAPS` picks Playwright MCP's optional tool groups. `chrome-mcp status` shows whether the server and the agent's Chrome answer. Includes everything `chrome` installs. |
| `office` | LibreOffice Writer, Calc, Impress and Draw, GIMP, VLC, Thunderbird, a PDF viewer and an image viewer: the applications desktop agents are commonly tested on. One panel button lists them, and the main ones have desktop icons. No tip of the day, What's New bar, Impress template picker, VLC privacy question or Thunderbird default-client question, and LibreOffice saves Word, Excel and PowerPoint files with Ctrl+S without asking to keep the format. Carlito, Caladea and Liberation fonts keep Office documents' line and page breaks. Thunderbird is Mozilla's current release, since Ubuntu's package needs snap; it opens on its account setup. |
| `blender` | Blender, the official LTS build from blender.org checked against its checksums, opened from a panel button or a desktop icon without the splash screen or the first-start setup. It draws on the GPU in a GPU container, where Cycles also finds CUDA and OptiX, and `blender -b` renders from a terminal or an agent's script. `BLENDER_VERSION` at the top of the script picks another release. |
| `godot` | The Godot game engine, the official build from its GitHub release checked against its checksums, opened from a panel button or a desktop icon; `godot` runs a project, a script or a headless export from a terminal. WSL has no Vulkan driver for the GPU, so in a GPU container the editor draws with OpenGL, the Compatibility renderer, on the GPU; `GODOT_VULKAN=1` keeps Forward+ and Mobile, rendered on the CPU as in a container without a GPU. `GODOT_VERSION` at the top of the script picks another release. |

## Files

Everything lives in the `templates/` folder of the wiki repository, `https://github.com/co3moz/bilskirnir.wiki.git`:

- **`templates/index.json`** lists the templates: `{"templates": [{"id": "...", "name": "...", "description": "...", "tags": ["..."], "requires": "0.5.0"}]}`.
  - `id` is 1 to 64 lowercase letters, digits and hyphens, starting with a letter or digit, and names the two files below.
  - `name` is at most 100 characters, `description` at most 500, and there are at most 8 `tags` of at most 32 characters each.
  - `requires`, optional, is the oldest release that can build the template. An older manager shows the template but does not offer to install it.
- **`templates/<id>.json`** is the build configuration exactly as **Export configuration as JSON** on the Images page saves it: `name`, `description`, `base_image`, `internet`, `script` and an optional `compose` with its parameters and setup script.
  - A text parameter can carry `pattern`, a regular expression the whole value must match, and `pattern_message`, the expected format the create form shows. Write patterns that Rust's `regex` crate and the browser's `RegExp` with the `u` flag read the same way: `\p{L}` for letters rather than `\w`, which is ASCII in the browser, and no `(?i)` or `\A`. A manager from before pattern support drops both fields when it reads the template, so keep any check the setup script cannot do without.
- **`templates/<id>.png`** is the template's icon, a PNG of at most 256 by 256 pixels.

The page checks every entry and shows why one cannot be offered instead of hiding it. GitHub serves the files with a five-minute cache.

## Adding a template

1. Build the image in Bilskirnir and check that it works, then select **Export configuration as JSON** on the Images page.
2. Clone the wiki: `git clone https://github.com/co3moz/bilskirnir.wiki.git`.
3. Save the export as `templates/<id>.json`, add `templates/<id>.png` and an entry in `templates/index.json`.
   - **Merge and install** runs several templates' scripts in one image, so a script should leave room for the others. A launcher on the bottom panel takes the next free `plugin-N` id from 24 up (`vscode` keeps 23) and goes before the application finder, and default applications go to `/etc/xdg/mimeapps.list` lines of their own rather than replacing a file.
4. Commit and push. Wiki pages can also be edited on GitHub, but the `templates/` files only through Git.
