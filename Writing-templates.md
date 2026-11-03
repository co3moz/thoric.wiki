This page is the working manual for writing a template for the [[Templates]] list: what a desktop container looks like from the inside, how the manager builds a template and runs its MCP servers, the scripting habits the existing templates follow, and how to check a template before it is published. It is written to be followed step by step, by a person or by an agent: an agent asked to write a template should read all of it first and treat the checklist at the end as its definition of done.

## What makes a template worth publishing

Thoric's desktops are for agents. Every container already gives an agent its screen, mouse and keyboard, windows, files, a terminal and recordings through the container's MCP endpoint, so an application that can only be driven through screenshots and clicks adds little. **A template is published when an agent can drive its application through an MCP server**: the application's own add-on, plug-in or extension, or a server that speaks to its scripting interface, so the agent reads and changes the open document, scene, page or project directly. Prefer, in this order:

1. An official server from the application's makers (Mozilla's Firefox DevTools MCP, Blender's MCP server, Comfy-Org's).
2. A community server that works against the **running** application, so what the agent does shows on the desktop and a person can watch or take over.
3. A server that only edits files headlessly: usually not worth a desktop at all.

Language toolchains are the exception: an agent builds and tests through Thoric's own tools, so an environment is published without an MCP server of its own, as [Environments](#environments) below describes.

Skip an application when its server needs a patched build, a GUI step nobody can script, or an application release the container cannot install; write down why in the template's issue or this page's history rather than publishing something fragile. Fast-moving agent command lines that update themselves every few days do not belong in a template either.

## How a template becomes an image

**Install** on the Templates page opens a short **Build image** form; the manager then builds the image like this (one `RUN` per template when several are merged with **Merge and install**, each named after its template id):

```dockerfile
FROM <base image, ghcr.io/co3moz/thoric/ubuntu-xfce:24.04>
USER root
COPY setup.sh /tmp/thoric-setup.sh
RUN bash /tmp/thoric-setup.sh && rm /tmp/thoric-setup.sh
COPY mcp/ /etc/thoric/mcp.d/          # only when the template declares MCP servers
RUN chmod 755 /etc/thoric /etc/thoric/mcp.d && chmod 644 /etc/thoric/mcp.d/*.json
LABEL thoric.desktop=true
```

- The script runs as **root**, with Docker's default network when the template's `internet` is true and no network at all when it is false. Windows line endings are converted before it runs.
- The template's `mcp` declarations are written by the manager into `/etc/thoric/mcp.d/<name>.json` after the scripts. Declare servers there rather than writing those files from the script: the manager checks them, the Templates page shows them on the card, and a merged build keeps every template's servers.
- A template's `compose` runs later, once per container, not at build time. Its setup script runs through `docker exec` as the desktop user once the desktop is ready, again after a reset or a recreated container, with the container's values as environment variables (`STEP.NAME` when templates are merged). Use it for what differs per container: an account, a project, a model to download, a volume to mount.

## The container from the inside

| Path or setting | What it is, and what a template does with it |
| --- | --- |
| user `desktop`, uid and gid `1001` | The desktop session, every application on it and every MCP server run as this user. Look the home up with `getent passwd 1001` rather than hard-coding it. |
| `/home/desktop` | Already exists in the base image. Per-user files go here **and** to `/etc/skel`, then `chown -R 1001:1001` what was created here. |
| `/etc/skel` | Copied into homes created later (a recreated container, another base). |
| `/workspace`, `/shared` | Owned by the desktop user in the base image; a natural default folder for projects an agent works on. |
| `/etc/thoric/mcp.d/` | The image's MCP server declarations, written by the build from the template's `mcp`. |
| `~/.config/thoric/mcp/` | The desktop user's own declarations; a name here replaces the image's. `thoric-mcp add` writes them. |
| `/tmp`, `/run` | **tmpfs** in a running desktop, mounted `noexec`: everything the build put there is gone, and nothing there can be run. Fine for sockets, pipes and lock files created at run time, never for installed files, state or programs a tool builds and runs; use `/var/tmp` for those. |
| `/run/desktop` | `XDG_RUNTIME_DIR`. PulseAudio listens on `/run/desktop/pulse/native` (`PULSE_SERVER`). |
| `/opt/<app>` | Vendor tarballs and extracted AppImages, versioned folder plus a symlink. |
| `/usr/local/bin/<tool>` | Wrappers and the commands a declaration names (`blender-mcp`, `chrome-mcp`). |
| `/usr/local/lib/<tool>/` | Helper scripts such as a gate. |
| `/opt/node` | The shared Node.js install of the templates that need Node (chrome-mcp and later ones, and the `node` environment), linked into `/usr/local/bin`. |
| `/opt/vscode-extensions` | VS Code extensions and settings files that environments leave for `vscode`, installed by `install_vscode_extensions` (see [Environments](#environments)). |
| `PATH` | `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin` in the manager's command and terminal tools, which read no profile; the manager adds `~/.local/bin` and `~/bin` in front only for MCP servers. |
| `/etc/xdg/xfce4/panel/default.xml` | The bottom panel of new desktops. Launchers are added with `add_panel_launcher` (below). |
| `/etc/xdg/mimeapps.list`, `/etc/xdg/xfce4/helpers.rc` | Default applications; append your own lines, never replace the file. |
| `~/Desktop/*.desktop` | Desktop icons; the executable bit makes xfdesktop trust them without a dialog. |
| `DESKTOP_GPU` | `true` in a container with the GPU. Start OpenGL applications through `gpu-run` then (VirtualGL on WSL's Mesa d3d12). Vulkan has no GPU driver in WSL and runs on the CPU; CUDA works (`/usr/lib/wsl/lib`). |
| `DESKTOP_USER_NAMESPACES` | Browser sandboxes work unless an installation turns user namespaces off; test with `unshare --user --map-root-user true` and fall back to `--no-sandbox` only then. |

The desktop session runs under `dbus-run-session`, so its D-Bus address is private to the session: a process started through `docker exec`, such as an MCP server or an application it opens, has **no session bus**. Most applications do not care; one that is driven over D-Bus needs the address found from the session's environment (`/proc/<pid>/environ` of an XFCE process).

## How the manager runs a desktop MCP server

A declaration is either a command that speaks MCP on stdio or a Streamable HTTP server already listening on the desktop's loopback:

```json
{"name": "blender", "description": "Blender MCP: scenes, Python in the running Blender, screenshots",
 "command": "blender-mcp", "args": ["mcp"], "env": {"SOME_SETTING": "${NAME}"}}
```

The manager starts a command server exactly like this, for every endpoint connection, and once when the container starts to read its tool list:

```bash
docker exec -i --user 1001:1001 --workdir /home/desktop \
  --env HOME=/home/desktop --env USER=desktop --env DISPLAY=:0 --env XDG_RUNTIME_DIR=/run/desktop \
  --env PULSE_SERVER=unix:/run/desktop/pulse/native \
  --env PATH=/home/desktop/.local/bin:/home/desktop/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
  --env <declared variables> CONTAINER <command> <args>
```

The container's own environment (`DESKTOP_GPU`, `LANG`) comes along; nothing from the session does. `${NAME}` in `args`, `env`, `url` and `headers` is filled from the container's compose values, secret ones included; a variable's value travels outside the command line, an argument's does not, so secrets go in `env`. An HTTP declaration (`url`, `headers`) is reached through a small adapter inside the desktop that connects to the loopback address; it never needs a published port.

What a server must do to work there:

1. **Write only protocol messages to stdout.** Logs go to stderr; the manager keeps its end for `list_mcp_servers`. A wrapper that needs to pass a port between its own processes uses a pipe (`coproc`), never stdout.
2. **Answer `initialize` and `tools/list` without the application running, and without starting it.** The manager reads the list when the container starts and keeps it, so the tools stay listed while the container is stopped; opening the application just to list tools would put it on every desktop at start. Prefer servers whose tool list is static, and check it.
3. **Open the application on the first tool call that needs it**, on the desktop, and again after a person closes it. This is the gate pattern below.
4. **Exit when stdin closes**, and take the helpers it started with it (`trap ... EXIT`); leave the application itself running.
5. **Bind nothing but `127.0.0.1`**, and nothing at all when a Unix socket or a pipe will do. A desktop has a network address of its own; a server on `0.0.0.0` is reachable from other containers.
6. **Expect several copies at once.** Every endpoint has its own connection, so two agents mean two server processes in front of one application. Starting the application must be idempotent and serialized.
7. Stay within the manager's limits: at most 16 servers per image, server names of lowercase letters, digits and dashes up to 32 characters, descriptions up to 500 bytes, at most 256 tools and 1 MiB of tool list per server. Tools appear on an endpoint as `SERVER__TOOL`, at most 64 characters, without their annotations, so clients ask before running them.
8. Keep the tool list stable. A server that sends `notifications/tools/list_changed` has its list read again; one that changes its tools with the open document makes every endpoint's list churn.

### The gate pattern

Most application servers talk to a socket the application opens once it runs (an add-on's TCP server, a plug-in's RPC, a debugging port). The templates put a small gate between them: the declared command starts the gate, points the real server at the gate's port, and the gate opens the application when the first connection arrives. `blender` and `chrome-mcp` are the reference implementations; the shape is:

```bash
# /usr/local/bin/<tool>: <tool> mcp | open | status
mcp() {
  coproc gate { exec python3 /usr/local/lib/<tool>/gate.py "$APP_PORT"; }
  read -r gate_port <&"${gate[0]}" || die "the gate did not start"   # the port arrives on a pipe
  trap 'kill "$gate_PID" 2>/dev/null' EXIT
  cd "$HOME"
  APP_HOST=127.0.0.1 APP_PORT=$gate_port "$SERVER"                     # the real stdio server
}
open() {
  pgrep -u "$(id -u)" -x <app> >/dev/null && return 0
  command=(<app>); [ "${DESKTOP_GPU:-false}" = true ] && command=(gpu-run <app>)
  cd "$HOME"; setsid -f "${command[@]}" </dev/null >/dev/null 2>&1
}
```

`gate.py` listens on a loopback port of its own (port 0, printed on its first line), and for each connection checks the application's port, runs `<tool> open` under a lock when nothing answers, waits for the port with a deadline (Blender needs up to a minute and a half on a cold start), then copies bytes both ways.

A TCP gate only works when the server takes the application's address as a setting. When it does not, use an **MCP-level stdio gate** instead (`freecad`, `qgis`, `ollama`, `audacity`, `vscode`, `office`): a small Python process that starts the real server as its child, copies every line in both directions unchanged, and only before a `tools/call` checks that the application is ready, opening it and waiting when it is not. `initialize` and `tools/list` pass straight through, so listing tools never opens anything. Reach for it when:

- the server's port is **hard-coded** (FreeCAD MCP always connects to 9875);
- the server **contacts the application as soon as it starts** (houtini-lm asks Ollama for its models at once, so a TCP gate would start Ollama whenever the manager reads the tool list);
- the application talks over a **FIFO or a Unix socket** (Audacity's scripting pipe in `/tmp`, one VS Code socket per workspace folder): wait for the file, not a port; the gate may have to read the tool call's arguments to know which file, and may fill in a sensible default (the vscode gate makes `workspace_path` optional, defaulting to `~/workspace`);
- a tool needs an argument the server cannot default (the ollama gate fills the default embedding model into `embed`).

Two harder cases:

- **The server cannot list its tools without the application** (Thunderbird MCP's bridge forwards `tools/list` into Thunderbird). Run the application headless once at build time, record its `tools/list` answer in the image, and let the gate answer from that file, or from the last live answer it cached, while the application is closed; when the live list differs, send `notifications/tools/list_changed`. The build fails if the recording fails, which also proves the add-on loads.
- **The server opens the application itself, with its own stdout** (Konnect's `launch_kicad_ui` for KiCad). Anything the application prints would land in the protocol stream, and the application would die with the server: point the server's application path at a launcher that detaches (`setsid -f`) and sends all output to `/dev/null`.

Other variations:

- The **server itself launches the application** and owns it (Mozilla's Firefox server in its launch mode). It then quits the application when the manager closes the connection after 10 idle minutes, and a person cannot open the same profile. Prefer the server's attach mode behind a gate when it has one, as `firefox` does.
- The application must start **with a flag** that turns its interface on (`--remote-debugging-port`, `--marionette`, a start-up script): the gate's `open` passes it, and the desktop launcher passes the same, so a person opening the application by hand gives the agent the same instance.
- When opening the application needs a choice only the agent can make (which KiCad board), leave the opening to a tool of the server and say so in the template's description; listing tools must still open nothing.

**A port that answers is not an application that is ready.** QGIS's plug-in binds its socket while QGIS is still starting, and a tool call that changed the project at that moment left QGIS's "save the current project?" question on screen; Thunderbird's add-on serves before the mail window has created the folders. Wait for a real sign of readiness: a file the application writes from its own start-up hook (`qgis --code ready.py` writes QGIS's PID), or a visible window of the application's class (`xdotool search --onlyvisible --class`), then a moment more.

**An application opened from `docker exec` does not have the session's environment.** The session exports `LIBGL_ALWAYS_SOFTWARE=1` without a GPU and runs under `gpu-run` with one; a gate must do the same: `gpu-run APP` when `DESKTOP_GPU=true`, `LIBGL_ALWAYS_SOFTWARE=1` otherwise, and `/usr/lib/wsl/lib` on `LD_LIBRARY_PATH` for CUDA (Ollama found the GPU only with it). `vglrun` exports `VGL_ISACTIVE=1`, which tells a wrapper it is already under `gpu-run`.

**Decide whether the application runs by its process, not its port.** While an application starts, or while a session is being made (Firefox's Marionette), its port can refuse a connection for a moment; a gate that starts the application again then opens a second window. Look for the process (`pgrep -u UID -f -- '--profile /home/desktop/.config/firefox-agent'`) and wait for the port. Main processes are often not named like the command: `thunderbird-bin`, `firefox-bin`, `qgis.bin`, and a wrapper script called `audacity` is itself a process named `audacity`; match the real binary's path with `pgrep -f '^/opt/audacity/bin/audacity( |$)'`.

## Scripting habits

- Start with `#!/usr/bin/env bash`, a comment saying what the image is and how its MCP server is reached, `set -euo pipefail` and `export DEBIAN_FRONTEND=noninteractive`. Print `echo "THORIC_STAGE=<i>/<n> <Step>"` as each step begins and end with `echo "==> Done: <versions>"`, so the build's panel follows the script and its log reads as a summary ([Progress](#progress)).
- **Pin what the agent's tools depend on.** Versions are variables at the top with a comment saying what they pin and how to change them. MCP servers and their add-ons are always pinned (`pip install pkg==1.2.3`, `npm install pkg@1.2.3`, a git tag and its commit, a release asset), because their tools and options change between releases. An application may follow its vendor's current release only when its server is known to cover every release the vendor ships (office's Thunderbird), or a stable line (`firefox` takes the newest ESR and refuses one older than the server needs).
- **Pin the server's own dependencies too** when it declares them as ranges: name the exact versions beside it in the same `npm install` (`@modelcontextprotocol/sdk@1.30.0 zod@4.4.3`), so a later build resolves the same code. Leave out heavy optional extras with `pip install --no-deps` plus the dependencies you do want (Audacity-MCP without faster-whisper saves gigabytes).
- **Check downloads.** Fetch the vendor's checksum file and run `sha256sum -c`; use `curl -fSL --retry 5`. Where the vendor publishes none: GitHub records a digest for every release asset (`gh api repos/OWNER/REPO/releases/tags/TAG --jq '.assets[] | .name, .digest'`), Open VSX serves a `.sha256` beside each extension, and a git checkout can be checked against its commit hash. Write the value into the script.
- **Nothing downloads at run time.** A desktop may have no internet. No `npx -y`, no `uvx` at run time, no self-updaters, no Selenium Manager fetching drivers: install everything at build time and turn update checks and telemetry off (`policies.json` for Mozilla applications, settings for VS Code, preferences elsewhere).
- **No snaps, no Flatpak.** Ubuntu's `firefox`, `thunderbird` and `chromium` packages install snaps, which a container cannot run. Use the vendor's tarball or APT repository. An AppImage needs FUSE, which a container lacks: run it with `--appimage-extract` at build time and move `squashfs-root` to `/opt/<app>-<version>`.
- **A PPA without `software-properties-common`:** pin the signing key's fingerprint in the script (Launchpad's API gives it: `https://api.launchpad.net/1.0/~OWNER/+archive/ubuntu/NAME`, `signing_key_fingerprint`), fetch the key from `keyserver.ubuntu.com`, compare with `gpg --show-keys --with-colons`, write it to `/usr/share/keyrings/<name>.gpg` and a `deb [signed-by=...]` line. Say in a comment that a PPA keeps only its newest build, so only the series can be pinned.
- **Python tools in a virtual environment of their own** (`python3 -m venv /opt/<tool>`, `pip install --no-cache-dir`), never into the system Python. **Node tools** with `npm install --prefix /opt/<tool> --omit=dev --no-fund --no-audit pkg@version` on the shared `/opt/node`.
- **First-start dialogs are bugs.** A welcome page, a tip of the day, a default-application question, a keyring prompt, a setup wizard or a crash-recovery bubble stops an agent's first click, and a modal one often stops the application's scripting interface too (KiCad's API answers `AS_NOT_READY` while its wizard is open). Find the setting, preference or policy that turns each off. Ways to find it: click through the dialog once in a check container and diff the settings files before and after (FreeCAD's `FirstStart2024=0`); read the application's source for the condition that shows it (Thunderbird's `omni.ja`, KiCad's `startwizard`); when an application only writes its preferences itself, run it headless once at build time with `HOME` pointing at each home (Blender, and `kicad-cli version` for KiCad), with `XDG_CACHE_HOME` in a scratch folder so root leaves nothing unwritable behind. Check the result on a screenshot of a fresh desktop.
- **Prefer settings that reach every home on their own** over files written into homes: a home in a volume, or one created later, never ran your script. In order of preference: the application's system-wide folders (FreeCAD's own `Mod` folder, QGIS's system plug-in folder and `qgis_global_settings.ini`, Mozilla's `distribution/policies.json` and `defaults/pref/*.js`, LibreOffice's `share/registry/*.xcd`, Chrome's managed policies); then a wrapper in `/usr/local/bin` with the application's name that writes the few per-home settings before every start (`freecad`, `audacity`); then files written into `/etc/skel` and the desktop user's home.
- **Every home:** loop over `/etc/skel` and the desktop user's home, then `chown -R 1001:1001` what was created in the latter. Install a per-user add-on as that user (`runuser -u desktop --`) so nothing in the home is root's; for `/etc/skel` set `HOME=/etc/skel` and a throwaway data folder.
- **Clean up what a stopped container leaves behind**, in the application's wrapper, before every start: Firefox's profile `lock` (PIDs repeat in a container), Chrome's `exit_type`, Audacity's unsaved projects in `/var/tmp`, which would bring the crash recovery dialog (move them to `~/Audacity/Recovered`). `/tmp` and `/run` are emptied for you; everything else survives a stop.
- **Launchers:** a `.desktop` file in `/usr/share/applications` whose `Exec` goes through your wrapper, an executable copy on `~/Desktop`, and a panel button:

  ```bash
  add_panel_launcher() {
    local panel=/etc/xdg/xfce4/panel/default.xml item=$1 id
    grep -q "value=\"$item\"" "$panel" && return 0
    id=$(grep -o 'name="plugin-[0-9]*"' "$panel" | grep -o '[0-9]*' | sort -n | tail -n 1)
    id=$(( id + 1 > 24 ? id + 1 : 24 ))
    sed -i "/<value type=\"int\" value=\"20\"\/>/i\        <value type=\"int\" value=\"$id\"/>" "$panel"
    sed -i "/<property name=\"plugin-20\" type=\"string\" value=\"launcher\">/i\    <property name=\"plugin-$id\" type=\"string\" value=\"launcher\">\n      <property name=\"items\" type=\"array\">\n        <value type=\"string\" value=\"$item\"/>\n      </property>\n    </property>" "$panel"
    grep -q "<value type=\"int\" value=\"$id\"/>" "$panel"
    grep -q "value=\"$item\"" "$panel"
  }
  ```

  `vscode` keeps `plugin-23`; every other template takes the next free id from 24 up, before the application finder, whatever order merged templates run in. Install `librsvg2-common` when an icon is SVG, or the desktop draws it blank.
- **Merge safety.** Another template's script may run before or after yours in the same image, and the same script may run twice. Make every step idempotent (`rm -rf` before extracting, `grep -q || append`), never replace a file another template may edit, and follow every `sed` with a `grep -q` that fails the build when the edit did not land.
- **Fixed loopback ports must not collide** across templates that may be merged. Prefer port 0 (gates), Unix sockets, or a port no other template uses, move an add-on off its default when another template already has it (QGIS MCP's default is Blender's 9876), and add yours to this table:

  | Port on 127.0.0.1 | Template | What listens |
  | --- | --- | --- |
  | 2828, 9333 | `firefox` | Firefox's Marionette and WebDriver BiDi, for the agent's profile |
  | 4242 | `kicad` | KiCad's own cross-probing port, while the PCB editor runs |
  | 8080 | `unity-dev` | MCP for Unity inside the editor |
  | 8089 | `reverse-engineering` | GhidraMCP's plug-in in Ghidra, beside its Unix socket |
  | 8642 | `reverse-engineering` | angr-management's MCP server, while angr-management runs |
  | 8650 | `reverse-engineering` | JADX AI MCP's plug-in in jadx-gui |
  | 8765 to 8774 | `office` | Thunderbird MCP's add-on (the first free one) |
  | 9222 | `chrome-mcp` | Chrome's DevTools, for the agent's profile |
  | 9875 | `freecad` | FreeCAD MCP's add-on (hard-coded in the server) |
  | 9876 | `blender` | Blender MCP's add-on |
  | 9878 | `qgis` | QGIS MCP's plug-in |
  | 11434 | `ollama` | Ollama, plus its runners on ephemeral ports |
  | none | `vscode`, `kicad`, `audacity`, `reverse-engineering` | Unix sockets and FIFOs: `~/.local/share/yutengjing-vscode-mcp/`, `/tmp/kicad/api.sock`, `/tmp/audacity_script_pipe.*`, `$XDG_RUNTIME_DIR/ghidra-mcp/`, and QEMU's QMP, serial and GDB sockets in `~/.local/state/qemu-mcp/` |
- **Keep the image lean:** `apt-get install --no-install-recommends`, `apt-get clean`, `rm -rf /var/lib/apt/lists/* /root/.cache /root/.npm` and every downloaded archive.
- Container values go to the compose, never into the image: an account, a token (`"secret": true`, then `${NAME}` in the declaration's `env`), a model name, a project path. A volume parameter with `"new_volume": true` keeps data such as downloaded models, a project or a browser profile across resets: each container gets a volume of its own unless the form picks an existing one. Leave such a parameter **not required**, so the form also offers **No volume**, and make the setup work without it (the folder then lives in the container until a reset). The default project folder is `~/workspace`, which `vscode` and `unity-dev` share.
- **The setup runs again** after a reset or a retry: skip what is already there (`ollama list` before `ollama pull`).
- **A compose's `timeout_seconds` is at most 3500** on Thoric 0.5.0; the release that raises it to 7200 seconds is the one a longer setup must name in `requires`. The dashboard's readers accept any number, so a template over the limit installs fine and fails only when the manager builds it.
- **Java takes its home from the user's passwd entry, not from `$HOME`.** A Java application run at build time with a scratch `HOME` still writes into `/home/desktop` and reads its settings from there; pass `JAVA_TOOL_OPTIONS=-Duser.home=<scratch>` with `XDG_CONFIG_HOME` and `XDG_CACHE_HOME`, and check afterwards that nothing appeared in the desktop user's home.
- **`pkill -f` and `pgrep -f` match their own shell** when the pattern also appears in the `bash -c` script that runs them: anchor the pattern at the interpreter (`'^[^ ]*/java .*ghidra[.]GhidraRun'`, `'^[^ ]*python[0-9.]* [^ ]*/angr-management( |$)'`) rather than writing `[a]pp`, which the script's own text can still contain. A launcher script often names itself by its real path, so `/opt/<app>` behind a link becomes `/opt/<app>-<version>` in the process list.
- **Single-file programs that unpack themselves** (PyInstaller builds such as capa and FLOSS) unpack into `$TMPDIR`, and `/tmp` cannot run programs in a desktop: their command sets `TMPDIR=/var/tmp`.
- **Run a virtual environment's Python through a wrapper**, not a link: `/usr/local/bin/x -> /opt/venv/bin/python` starts the system Python without the environment's packages, since Python looks for `pyvenv.cfg` beside the path it was started as. Console scripts of the environment can be linked, as their first line names the environment's Python.
- **A plug-in server that binds every interface** and has no setting for its address (JADX AI MCP's Javalin server) is kept on the loopback interface by a preloaded library that rewrites the wildcard address of a listening `bind` to `127.0.0.1` (`::ffff:127.0.0.1` for a dual-stack socket): `reverse-engineering` builds `/usr/local/lib/re-mcp/loopback.so` from twenty lines of C and its `jadx-gui` command sets `LD_PRELOAD`. Check `/proc/net/tcp6` afterwards: a dual-stack listener shows there, not in `/proc/net/tcp`.

## Options

A template can offer **options**: switches on the Install form that leave parts of the image out, such as an optional application or a large toolchain. Each is a shell variable the script reads, set to `true` or `false`, and may name the MCP servers that come with it:

```json
"options": [
  {"name": "RADARE2", "label": "radare2 and r2mcp", "description": "...", "default": true, "mcp": ["radare2"]},
  {"name": "WINE", "label": "Wine", "description": "...", "default": false}
]
```

- `name` is the variable, upper case letters, digits and underscores, starting with a letter; `label` is one line of at most 100 characters and `description` at most 500. `mcp` names declarations of the template's `mcp`; when the option is off, the form leaves those declarations out too, so no endpoint offers tools of a program the image lacks. A template has at most 16 options, and options belong to a template with a `script`, not to an exported merged build with `parts`.
- The form writes the chosen values at the top of the script, after its first line, as `NAME=true` lines, and the image's saved configuration keeps that script, so **Export configuration as JSON** builds the same image again. In a merged build each template's part gets its own values, so two templates can use the same name.
- **The script names its own defaults**, right after `set -euo pipefail`: `: "${RADARE2:=true}"`. A dashboard that predates options, or an agent that builds the template through `build_image`, then installs the defaults, and the form's lines simply come first. Check each value is `true` or `false` and refuse anything else.
- Keep everything an option brings inside its `if [ "$NAME" = true ]` block, launchers included, and let the shared parts look for what is installed (`[ -f /usr/share/applications/<app>.desktop ]`) rather than reading the options again.
- Give the block's `else` branch a `THORIC_SKIP` line for each step the option brings, so the steps keep their numbers whichever options are chosen ([Progress](#progress)).
- Build the template once with every option on and once with them off (and the defaults), and check that each declaration left in the image runs.

## Progress

A build's job panel shows which step of each template's script runs and how much of the build is done, and once the build ends, the steps each script ran and left out, when the script names its steps. A line of output that is exactly `THORIC_STAGE=<i>/<n> <label>` says the script begins the i-th of its n steps, and `THORIC_SKIP=<i>/<n> <label>` that it leaves the i-th out:

```bash
echo "THORIC_STAGE=1/4 Libraries"
apt-get update
apt-get install -y --no-install-recommends ...

echo "THORIC_STAGE=2/4 Ghidra $GHIDRA_VERSION"
...

if [ "$WINE" = true ]; then
  echo "THORIC_STAGE=3/4 Wine"
  ...
else
  echo "THORIC_SKIP=3/4 Wine"
fi

echo "THORIC_STAGE=4/4 Cleanup"
apt-get clean
rm -rf /var/lib/apt/lists/* /root/.cache /root/.npm
echo "==> Done: Ghidra $GHIDRA_VERSION; options WINE=$WINE"
```

- **A marker is the whole line**, printed with `echo` as its step begins, before the step's first command, so the panel names the step that runs rather than the one that ended. Nothing may come before or after it on the line, and a line that only lands in a file, such as one inside a heredoc, is not seen. The first marker comes before the first command that takes time, such as `apt-get update`; the version variables and functions above it take no time.
- **A step is what a person watching the build wants named**: a package install, a download with its check, a server with its gate, a tool-list recording, the launchers, the cleanup. The published templates number the `==> Step` lines they used to print. The `==> Done: <versions>` line after the last step is not a step and stays as it is.
- **Count the template's own steps.** A merged build follows each template's script on its own, and a compose each of its steps, so a template's numbers never depend on what it is merged with: `n` is the number of steps in this script, and the last marker is `<n>/<n>`.
- **The same numbers whichever options are chosen.** A step that an [option](#options) turns off prints `THORIC_SKIP` with its own number and label in the `else` branch of the option's block, one line for each of the option's steps, so the panel lists it as left out and the steps after it keep their numbers. The same goes for a step a compose value turns off: `ollama`'s setup skips its downloads when no model is named.
- **Labels are short English**, one line of at most 120 characters, saying what the step installs or sets up, with its version variable when it has one (`Blender $BLENDER_VERSION`). They stay in the job log as printed.
- **Each number once, in order.** A step only moves forward: a repeated or earlier number changes nothing, so keep markers out of loops and out of functions that run more than once. A number the script jumps over counts as skipped without being listed, so print `THORIC_SKIP` rather than leaving a number out.
- **A compose's setup script** names its steps the same way when it has more than one that matters (`ollama`: the models folder, then the models; `unity-dev`: storage, settings, persistent folders, the project, the license). A setup of one step needs none.
- Releases up to 0.8.2 print the lines in the log like any other, so the markers need no `requires`. A script without them is still followed, by the furthest of its top-level lines it reached, which says little while one long `apt-get install` runs. Thoric's [API guide](https://github.com/co3moz/thoric/blob/master/docs/API.md#script-progress) describes what the manager reports.

## Environments

A language toolchain is the one kind of template published without an MCP server of its own: an agent builds and tests through Thoric's terminal, command and file tools, and the template's index entry carries `"kind": "environment"`, so the Templates page shows it apart from the applications. An environment is meant to be merged with an application, most often `vscode`, so it has to be merge-safe with every template and gets no panel launcher, desktop icon or compose unless it really needs one.

- **Every command in `/usr/local/bin`.** The manager's command tool runs `bash -e` on the script it is given, and its terminal tool starts `bash --noprofile --norc -i`; both have only the image's `PATH` (`/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`) and read no `profile.d`, `bash.bashrc` or `/etc/environment`. Link the toolchain's commands there, or put a small wrapper there when the command needs a variable (`dotnet` turns off telemetry and the first-run banner, rustup's proxies need `RUSTUP_HOME`, `go` needs `GOTMPDIR`). A link is enough when the tool finds its home from its own real path (Go, the JDK, Maven, Gradle, npm).
- **Commands a user installs** go where that user can write: npm's global folder is root's, so `~/.npmrc` points `npm install -g` at `~/.local`; uv's tools land in `~/.local/bin`; Cargo, Go and .NET keep their own `~/.cargo/bin`, `~/go/bin` and `~/.dotnet/tools`. Desktop terminals start non-login shells, which read `/etc/bash.bashrc`, so each environment adds its folder to `PATH` there with a line other templates can repeat (`grep -qxF` before appending).
- **`/tmp` cannot run programs.** The manager mounts it `rw,nosuid,size=512m`, to which Docker adds `noexec`, so anything a tool builds into `/tmp` and then runs fails with "permission denied" (`go test`, `go run`). Point such tools at `/var/tmp` or a folder in the home. A build container has an ordinary `/tmp`, so this shows only in a running desktop.
- **Shared installs.** Node.js is `/opt/node` for every template that needs it: keep a release of the same major line already there, pick the archive for the build's architecture as `node` does, and put tools such as pnpm in folders of their own, since another template may replace `/opt/node` after yours. `unity-dev` puts uv straight into `/usr/local/bin`, so `python` does the same rather than linking, and a merged image has one uv from whichever template ran last.
- **Code intelligence comes from `vscode`.** Merged with `vscode`, the vscode MCP server's diagnostics, symbols, references and renames come from VS Code's language support. VS Code has TypeScript and JavaScript built in; for any other language it needs that language's extension, and without one `get_diagnostics` answers that every file is clean, which misleads an agent. So an environment brings its language's extension:
  - Pinned, from Open VSX checked against the `.sha256` it serves (or a GitHub release's digest when Open VSX has only nightly builds), and saved as `/opt/vscode-extensions/<publisher>.<name>.vsix`. Settings it needs (never fetch tools, no telemetry question, the JDK or runtime to use) go beside it as `/opt/vscode-extensions/<environment>.settings.json`.
  - Then the script calls `install_vscode_extensions`, a function the `vscode` template and every environment carry in the same words: when VS Code is in the image it installs each waiting extension into `/etc/skel` and the desktop user's home, once per version, with `--do-not-include-pack-dependencies` so an extension pack cannot pull unpinned extensions from the Marketplace, and merges the settings files into each home's `settings.json` without replacing a value; without VS Code it does nothing, and the `vscode` template runs it after its own extension. Either merge order therefore ends with the extension installed, and running a script twice installs nothing twice. Never create a `settings.json` before `vscode` runs: it writes its own defaults only into a missing file.
  - Nothing may download at run time: pick the extension's mode whose server is bundled, point it at the image's toolchain (`java.jdt.ls.java.home`, the .NET Install Tool's `existingDotnetPath`), and turn off whatever fetches tools or servers (`go.toolsManagement`, OmniSharp). Check it with the desktop offline.
- **Check offline through the command tool**, as below: a project created, built and tested as the desktop user in a desktop without a network.

## Architectures

Thoric's desktop images are published for `amd64` (x86_64) and `arm64`, so an installation on a Raspberry Pi or a Mac's Docker Desktop builds templates on an arm64 desktop. A script that downloads a program made for x86_64 alone fails there, or builds an image whose program does not start. The index entry therefore names the architectures the template builds on, as Docker names them: `"architectures": ["amd64", "arm64"]`. An entry without the field counts as `amd64` only, which every template written before it was. On an arm64 installation the Templates page folds such a template away under **For other architectures**, without **Install**, and **Merge and install** cannot choose it.

- **Name `arm64` only for what was checked.** Every download of the script needs a build for arm64. Ubuntu's archive has one for nearly every package; a vendor's `.deb`, tarball, AppImage or release asset named for `x86_64`, `x64` or `amd64`, and a VS Code extension with a platform in its name (`linux-x64`), may have none, and some programs have no arm64 Linux build at all (Google Chrome, Unity's editor). A Python package with native code needs an `aarch64` wheel for the image's Python or a compiler in the image, and an npm package with a native module the same.
- **Pick each download by the build's architecture**, never by a name written into the script: `arch=$(dpkg --print-architecture)` gives `amd64` or `arm64`, a `case` turns it into the vendor's spelling (`x64` and `arm64`, `x86_64` and `aarch64`) with the checksum of each file, and its `*)` branch fails naming the architecture, so a build on a third one stops before it downloads anything. A path that carries the architecture, such as Ubuntu's `/usr/lib/jvm/java-21-openjdk-amd64`, comes from the same variable, and so does a file named for one: .NET's apphost reads `/etc/dotnet/install_location_<arch>` in .NET's spelling (`x64`, `arm64`), and Microsoft's apt line says `arch=$arch`.
- **A `.vsix` may be built for one platform.** Open VSX says which build a version is: `https://open-vsx.org/api/PUBLISHER/NAME/VERSION` answers `targetPlatform`. A `universal` package without native code installs on both (basedpyright, the Python, Go and Java extensions, the .NET Install Tool, the VS Code MCP Bridge); C# for VS Code is published for each platform (`linux-x64`, `linux-arm64`), and so is rust-analyzer on GitHub, each file with its own checksum. List a universal package's files once to see that none of them is an ELF binary.
- **Build it on arm64 once** before naming it: on an arm64 host, or on an x86_64 one under QEMU as [building from source](https://github.com/co3moz/thoric/blob/master/docs/DEVELOPMENT.md#build-and-run-from-source) describes, from the arm64 desktop image (`docker pull --platform linux/arm64`), and run the checks below on it. Emulation makes a build several times slower, and a desktop's first frame can take half a minute: an environment took two to six minutes to build, and an application's first tool call about a minute.
- **Under QEMU, three things fail that an arm64 host runs**, so tell them apart from a broken template. An AppImage stops with "Exec format error", since its ELF header carries `AI\x02` where QEMU's binfmt entry expects zeros: `freecad` was built after registering a second entry with that magic, and removing it afterwards. Every emulated process shows in `ps` as `/usr/bin/qemu-aarch64 PROGRAM ARGUMENTS`, so a check's `pgrep -f '^/opt/...'` misses it. Electron applications such as VS Code cannot start their zygote and sandbox, whose `clone` flags QEMU refuses: the check started VS Code with `--no-sandbox --no-zygote --disable-gpu` in the check container, never in the image.

## Checking a template before publishing

Build and run it the way the manager does, then drive its server the way the manager does. On a machine with Docker:

1. **Build** with the Dockerfile above under a private tag, from the same base image, with `--network default`.
2. **Start a desktop** like the manager: `--security-opt seccomp=desktop/seccomp.json` from the Thoric repository, `--tmpfs /run:rw,nosuid,size=128m --tmpfs /tmp:rw,nosuid,size=512m` (Docker adds `noexec`), `--shm-size 1g`, `-e DESKTOP_GPU=false`, no network unless the test needs it, and wait for the container's health to be `healthy`. For the GPU add `-e DESKTOP_GPU=true --gpus all --device /dev/dxg --mount type=bind,src=/usr/lib/wsl,dst=/usr/lib/wsl,readonly` on a WSL host.
3. **Speak MCP over `docker exec`** with exactly the user, folder and variables above, line by line JSON-RPC: `initialize`, `notifications/initialized`, `tools/list`, then real tool calls. Check, in order:
   - the tool list arrives while the application is closed, and the application is still closed afterwards;
   - the first tool call opens the application on the desktop and does real work in it (create a part, run an algorithm, read the open page), the second reuses it;
   - after `pkill`-ing the application, the next call opens it again;
   - a second server process at the same time reuses the running application rather than opening another;
   - stdout carries nothing but protocol messages, the server exits when stdin closes, and only loopback addresses listen. The base image has no `ss` or `netstat`; read `/proc/net/tcp` and `/proc/net/tcp6` (state `0A` is listening, the address is hex), and expect the desktop's own VNC port 5900 there.
4. **Look at the desktop:** `docker exec CONTAINER desktop-screenshot > shot.jpg`, and open the file. No first-start dialog may be in the way. Inspect windows with `xdotool search --name` or AT-SPI as the desktop user; root in a desktop cannot read the desktop user's `/proc/PID/environ`, so run such checks as uid 1001.

A minimal client for step 3, run on the Docker host:

```python
import json, subprocess
PATH = "/home/desktop/.local/bin:/home/desktop/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
env = ["HOME=/home/desktop", "USER=desktop", "DISPLAY=:0", "XDG_RUNTIME_DIR=/run/desktop",
       "PULSE_SERVER=unix:/run/desktop/pulse/native", f"PATH={PATH}"]
args = ["docker", "exec", "-i", "--user", "1001:1001", "--workdir", "/home/desktop"]
for value in env:
    args += ["--env", value]
server = subprocess.Popen(args + ["CONTAINER", "blender-mcp", "mcp"], stdin=subprocess.PIPE, stdout=subprocess.PIPE)
def rpc(id, method, params=None):
    message = {"jsonrpc": "2.0", "method": method, "params": params or {}}
    if id is not None:
        message["id"] = id
    server.stdin.write((json.dumps(message) + "\n").encode()); server.stdin.flush()
    while id is not None:
        reply = json.loads(server.stdout.readline())   # a line that is not JSON fails the check
        if reply.get("id") == id:
            return reply
rpc(1, "initialize", {"protocolVersion": "2025-06-18", "capabilities": {}, "clientInfo": {"name": "check", "version": "1"}})
rpc(None, "notifications/initialized")
print([tool["name"] for tool in rpc(2, "tools/list")["result"]["tools"]])
print(rpc(3, "tools/call", {"name": "get_objects_summary", "arguments": {}})["result"])
server.stdin.close(); server.wait(timeout=30)
```
5. **For an environment**, step 3 is the manager's command tool instead: pipe a check script into exactly its command line, as the desktop user, in a desktop without a network, and create, build, test and run a project there the way an agent would (`npm test`, `uv run`, `dotnet run`, `cargo clippy`, `go test`, `gradle build --offline`):

   ```bash
   docker exec -i --user 1001:1001 --workdir /home/desktop --env HOME=/home/desktop --env DISPLAY=:0 \
     --env PULSE_SERVER=unix:/run/desktop/pulse/native --env XDG_RUNTIME_DIR=/run/desktop \
     CONTAINER timeout --signal=TERM --kill-after=5s 600s bash -c \
     'script=$(mktemp /tmp/thoric-exec.XXXXXX) && cat >"$script" && exec 3<"$script" && rm -f -- "$script" && exec bash -e /dev/fd/3 </dev/null' \
     < check.sh
   ```

   Then merge it with `vscode` in both orders, and with every template that shares a folder with it, and run the same check in the merged images. In both merges, with the desktop offline, open a file of the language with a deliberate error through `vscode-mcp mcp` (`open_files`, then `get_diagnostics` until the error appears; a language server can take a minute to start) and confirm the error comes back. When it does not, `~/.config/Code/logs/*/window1/exthost/exthost.log` says why an extension did not activate.
6. **Validate the JSON** with the dashboard's own readers (`readTemplateList` and `readBuildConfig` in `web/src/lib/`) so the Templates page accepts the files, and merge it with another template once to see that both still build. The readers do not check every limit the manager enforces at build time: compare the compose and the declarations with `src/compose.rs`, `src/compose/parameters.rs` and `src/desktop_mcp/registry.rs` (timeouts, parameter names and their reserved prefixes, label and description lengths, a pattern the default must match, server names and variables), or build the template once in a real manager.

## Lessons from the published templates

What each template had to solve, so the next one does not find it again. The scripts themselves, in `templates/<id>.json`, carry the details in their comments.

- **`chrome-mcp`**: Chrome refuses remote debugging on its default profile, so the agent's Chrome has a profile folder of its own (`~/.config/chrome-agent`) and its own launcher; a person signing in there shares the session with the agent. Playwright MCP attaches over CDP through a gate on port 0.
- **`firefox`**: Firefox has had no CDP since 141; automation is Marionette (`--marionette`, 2828) plus WebDriver BiDi (`--remote-debugging-port`, 9333 here because chrome-mcp has 9222). Mozilla's server attaches with `--connect-existing`. Only one Marionette session at a time, so a second endpoint's calls wait until the first agent's session ends. Selenium Manager would download drivers at run time: install geckodriver in `PATH` and set `SE_OFFLINE=true`. Ubuntu's `firefox` is a snap; the ESR tarball's window class is `firefox-esr`. Register as `x-www-browser` without `--set`, so a merged Chrome, which uses `--set`, stays the default whichever script runs first.
- **`vscode`**: VS Code has no MCP server of its own (only a client). The VS Code MCP Bridge extension listens on a Unix socket per workspace folder in `~/.local/share/yutengjing-vscode-mcp/`, a folder it never creates itself: a window that opens before it exists never listens until it is reloaded, so the image creates it in every home. TypeScript reports diagnostics only for files open in an editor; open first, then ask. `code <folder>` from `docker exec` joins the running VS Code, since both use `XDG_RUNTIME_DIR=/run/desktop`.
- **`office`**: Thunderbird 158 keeps profiles in `~/.config/thunderbird`. A new profile opens an Account Hub; declaring the Local Folders account in `defaults/pref` skips it and gives the tools folders to work in (`mail.provider.suppress_dialog_on_startup` would skip creating Local Folders too). The unsigned add-on installs by policy (`force_installed` from a `file://` URL, `updates_disabled`). Tool failures come back as an ordinary result with an `error` field. Thunderbird MCP depends on Experiment APIs; if Thunderbird's release channel ever turns them off, the build's tool-list recording fails, and the ESR is the way out.
- **`blender`**: the add-on needs online access allowed in the preferences, since its socket counts as network use. Its own screenshot tools read the OpenGL front buffer and return black without a GPU; Thoric's `screenshot` shows the window there.
- **`freecad`**: FreeCAD 1.1 keeps settings in `~/.config/FreeCAD/v1-1/` and `~/.local/share/FreeCAD/v1-1/`, not `~/.FreeCAD`. The AppImage's `AppRun freecadcmd` is headless FreeCAD. FreeCAD MCP's add-on starts its RPC server only with `auto_start_rpc` in its settings file, which the `freecad` wrapper writes before every start; `get_view` renders offscreen and works without a GPU.
- **`qgis`**: the plug-in goes into the system plug-in folder and its settings into `qgis_global_settings.ini`, so every profile has them. Without `fonts-open-sans` QGIS tries to download the font at every start. Readiness comes from a `--code` start-up script, not the port. The first template to name `arm64`: everything it installs comes from Ubuntu's archive, a git checkout and PyPI wheels that exist for `aarch64` (cryptography, pydantic-core, rpds-py), so the script needed no change. It was built on the arm64 `ubuntu-xfce` image under QEMU in about ten minutes, where the server listed its tools without QGIS and its first call opened QGIS in 22 seconds.
- **`kicad`**: KiCad 10's setup wizard blocks the IPC API until `kicad_common.json`, all three global library tables (including an empty `design-block-lib-table`) and the update and data collection answers exist. The API socket is `/tmp/kicad/api.sock`; a second KiCad serves on another socket that Konnect does not look for, so one KiCad at a time. Live board tools need the board open in the standalone PCB editor.
- **`ollama`**: the Linux archive carries the CUDA libraries. A first CUDA model load took about 20 seconds, close to houtini-lm's 30 second limit, so the gate loads the default model before passing the first call on. Ollama lists models alphabetically, so the setup names the default chat and embedding models explicitly.
- **`audacity`**: Audacity 4 has no scripting pipe; stay on 3.7. Audacity enables `mod-script-pipe` only when its path and modification time in `audacity.cfg` match the file, and shows its update dialog again unless the config carries the installed version, so the wrapper writes both before every start. Any message box blocks the pipe until someone closes it: agents select a track and region before generating or applying effects.
- **`node`**: keeps a Node.js 24 that another template put in `/opt/node` and installs pnpm and Yarn into folders of their own, so either merge order ends with one Node.js and both package managers. `~/.npmrc` with `prefix=${HOME}/.local` lets the desktop user's `npm install -g` work.
- **`python`**: Ubuntu's Python with uv; `python-is-python3` gives the `python` command scripts expect, and build-essential with python3-dev builds packages that have no wheel. basedpyright's extension refuses to activate without Microsoft's Python extension ("Python extension is not installed or is disabled" in the extension host log), so both are installed, the Python extension with `python.languageServer` set to `None` and its pack (Pylance and the rest) left out.
- **`dotnet`**: the SDK's settings are environment variables only, so `/usr/local/bin/dotnet` is a wrapper that sets them; `/etc/dotnet/install_location` lets a built program's apphost find `/opt/dotnet` without `DOTNET_ROOT`. Microsoft's C# extension is not on Open VSX; its open build there (`muhammad-sammy.csharp`, linux-x64) bundles the Roslyn language server, which targets .NET 10 with major roll-forward, but defaults to OmniSharp, which it would download, so `dotnet.server.useOmnisharp` is off and the .NET Install Tool's `existingDotnetPath` points the extension at `/opt/dotnet/dotnet`. Diagnostics came back offline.
- **`rust`**: rustup installs system-wide with `RUSTUP_HOME=/opt/rust/rustup CARGO_HOME=/opt/rust/cargo`; the proxies need `RUSTUP_HOME` at run time, so every proxy gets a wrapper in `/usr/local/bin`, and the rustup home belongs to the desktop user so a project's toolchain or target can be added. rustc links with `cc`, so build-essential comes along. Open VSX has only rust-analyzer's nightly builds; the weekly release's `rust-analyzer-linux-x64.vsix` comes from GitHub with its digest. `cargo check` runs on save, so a check saves the file (`execute_command` with `workbench.action.files.save`) before asking for diagnostics.
- **`go`**: `go test` and `go run` failed with "permission denied" in a desktop although the build's own check passed, because the desktop's `/tmp` is `noexec`; the `go` wrapper sets `GOTMPDIR=/var/tmp`. The Go extension finds gopls in `/usr/local/bin`; left at its defaults it would offer to install staticcheck for linting on save and govulncheck, so `go.lintOnSave` and `go.diagnostic.vulncheck` are off along with tool updates.
- **`java`**: Temurin from Adoptium's GitHub release; Maven and Gradle find the JDK from the real path of the `java` link, so no `JAVA_HOME` is needed. A Gradle build with only the built-in `java` plugin runs offline, which makes a good check; Maven needs its plugins from Maven Central first. Red Hat's Java extension 1.58 needs JDK 25 or newer for its language server; the universal package has no Java of its own and uses `java.jdt.ls.java.home`, and a single `.java` file in a folder without a build file gets diagnostics too.
- **`unity-dev`**: the editor is installed per project version at run time into a volume, not into the image, and the project arrives after the container exists (a transfer link into the workspace volume, or an upload without one).
- **`reverse-engineering`**, Ghidra: GhidraMCP's plug-in loads with the project window's Utility plug-ins once the extension sits in Ghidra's own `Extensions` folder, without the "new plug-ins found" question; the user agreement, the tip of the day and What's New are the `USER_AGREEMENT=ACCEPT`, `SHOW_TIPS=false` and `GhidraShowWhatsNew=false` lines of the versioned `preferences` file. The bridge lists the plug-in's tools only from a running Ghidra, so the image records them with Ghidra opened once on an `Xvnc` of its own, and the gate starts the bridge after Ghidra. Imports need a project and no tool creates one: `ghidraRun` opens a `.gpr` it is given, and an empty project comes from a headless import whose pre-script sets `ABORT_AND_DELETE`. The plug-in also serves on a Unix socket per Ghidra in `$XDG_RUNTIME_DIR/ghidra-mcp`, whose process id tells the gate when Ghidra was opened again.
- **`reverse-engineering`**, QEMU: no MCP server for QEMU was credible, so the template carries its own, stdlib Python only. qemu-user takes a Unix socket path for its GDB stub (`-g PATH`) and `-L` for the guest's C library (`libc6-<arch>-cross`); binfmt_misc cannot be registered in a container, so programs run through `qemu-<arch>` explicitly. Machines and background programs keep their QMP, serial and GDB sockets in `~/.local/state/qemu-mcp`, so every copy of the server sees them and they outlive it; a serial chardev with `logfile=` logs output while nobody is connected. `-display gtk` needs `qemu-system-gui`. GDB MCP's `gdb_continue` answers at once with `^running`; where the program stopped comes with the next command.
- **`reverse-engineering`**, jadx: JADX AI MCP's plug-in loads from the home's `~/.config/jadx/plugins/dropins/`, binds every interface (hence the preloaded library above), and starts once jadx-gui has a file loaded; nothing in the server opens a file, so the gate adds `open_file`, and the server's start-up health check is why it runs only behind the gate. Closing jadx-gui with unsaved renames asks to save the project, so replacing the open file ends the process instead, and only when the agent asks for it.
- **`reverse-engineering`**, angr-management: Qt 6 needs `libxcb-cursor0` to draw on X. Its first start asks whether to register the `angr://` URL scheme behind the splash screen, which holds up the main window and the MCP server: `prompted_for_url_scheme_registration = "true"` in `~/.config/angr-management/config.toml` answers it, a string, since the file keeps its booleans as strings. Without a file it opens a welcome window every time, which the agent's open closes; its title has an em dash that xdotool's name patterns do not match. The MCP server exists only inside the window, so the image records its tools on an `Xvnc` and `mcp-proxy` relays the window's streamable HTTP to stdio.
- **`reverse-engineering`**, the rest: ImHex shows its welcome tour while `prev_launch_version` is missing from its settings and asks about contacting its servers until `server_contact` is set; killing it during the tour leaves crash files whose next start looks like a first one again. Detect It Easy's package lacks `libqt5concurrent5`, which its window needs, and a menu entry. Ghidra's icon is the 256 pixel PNG inside `support/ghidra.ico`, and jadx's is `logos/jadx-logo.svg` inside its jar.

## Files and publishing

- `templates/<id>.json` has the shape **Export configuration as JSON** saves: `name`, `description` (shown on the short Install form, so say what the image does and what the agent gets), `base_image`, `internet`, `script`, an optional `compose` (`parameters`, `script`, `root`, `timeout_seconds`) and optional `mcp` (each `name` plus the declaration).
- `templates/index.json` gets an entry with `id`, `name`, a `description` of at most 500 characters, up to 8 `tags` (add `mcp` when the template declares servers, `toolchain` for a language toolchain), `"kind": "environment"` for an environment, `"requires": "0.5.0"` or later when it declares MCP servers, `mcp` naming them, and `"architectures": ["amd64", "arm64"]` when it was built and checked on arm64 too ([Architectures](#architectures)).
- `templates/<id>.png` is a 256 by 256 icon in the list's style: a rounded square of one colour with a white pictogram, no application logo.
- Add a row to the table on [[Templates]] saying what the image contains, what its MCP server offers, how the application opens, and anything a user must know (a version variable at the top of the script, a tool that is text-only, a limitation without the GPU).
- Keep each file's line endings as they are, commit and push. GitHub serves the files with a five-minute cache; fetch them back from `raw.githubusercontent.com/wiki/co3moz/thoric/templates/` to confirm.

## Checklist

1. The application has an MCP server that drives the running application, pinned to a release; or the template is an environment, a language toolchain, marked `"kind": "environment"`, whose commands work from the command tool offline and in merges with `vscode` and with the templates that share its folders.
2. The script follows the habits above: pinned and checked downloads, no snaps, no run-time downloads, no first-start dialogs, every home, launchers, idempotent and merge-safe edits, a clean image.
3. The server answers `tools/list` without opening the application, opens it on the first call, reopens it after it is closed, writes only protocol to stdout, exits with stdin and listens on loopback only.
4. Fixed ports do not collide with the table above, which is updated.
5. A live check passed against a desktop started like the manager starts one, with a screenshot looked at, and what was not verified (the GPU, a real account) is written down.
6. `index.json`, `<id>.json`, `<id>.png` and the [[Templates]] row are in place and the dashboard's readers accept them.
7. A template with [options](#options) names its defaults in the script, ties each option's servers to it, and was built with every option on and with the defaults, each declaration left in the image answering.
8. The build script names its steps with `THORIC_STAGE`, and so does a setup script of several steps; each step an option or a value leaves out prints `THORIC_SKIP`, and every step keeps its number whichever options are chosen ([Progress](#progress)).
9. The entry names `arm64` in `architectures` only when every download has an arm64 build that the script picks by `dpkg --print-architecture` and the template was built and checked on arm64; otherwise it leaves the field out ([Architectures](#architectures)).
