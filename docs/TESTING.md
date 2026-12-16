# Manual test checklist

Automated GUI testing of a Geany plugin is limited, so this is run by hand on
a real desktop — once per platform for a release. Launch Geany with **`-v`**
to watch the plugin's `GWV:` trace while testing (on Linux/macOS also
`G_MESSAGES_DEBUG=geany-webview`).

```sh
ninja -C <builddir> devinstall
geany -v
```

## Build & load

- [ ] `meson setup <builddir> && ninja` from a clean tree — no errors, **no
      warnings** (fetches the WebView2 SDK wrap on Windows).
- [ ] `devinstall` places a single module (plus `WebView2Loader.dll` on
      Windows) in the per-user plugin dir — no asset folder.
- [ ] Plugin Manager lists **Geany WebView Multitool (WVM)** with the version
      from `VERSION`; enabling adds the panes; disable → re-enable works.
- [ ] Trace shows `settings loaded: …` with the expected values.

## File Preview (WVM)

- [ ] Markdown renders (GFM: tables, task lists, fenced code); edits
      re-render after the debounce.
- [ ] A `---` YAML front matter block at the top (also `+++` TOML, `;;;`
      JSON) shows as a highlighted code block; an unclosed `---` stays a
      horizontal rule.
- [ ] Relative local images resolve against the document's folder — also
      after switching to a document in another folder that has a same-named
      image (each shows its own), and for one opened right after startup.
- [ ] Section links scroll; external links open in the **OS browser**.
- [ ] With "Open external links in the Web Browser (WVM) pane" enabled, an
      http(s) link — also a `target=_blank` one and a middle-click — opens in
      the browser pane and its tab comes to the front; `mailto:` still goes
      to the OS. The option is greyed out while the browser pane is disabled,
      and with the pane disabled links fall back to the OS browser.
- [ ] A relative link to a **local file** opens it in the editor (the preview
      follows); a link to a missing file reports in the status bar; the
      preview page itself never navigates away or goes stale.
- [ ] Code-block copy button copies to the system clipboard.
- [ ] Dark/light toggle works, persists, and both themes stay readable.
- [ ] Mermaid: flowchart, sequence, class, state, ER, gantt, pie, mindmap and
      architecture fences render with the classic look and dagre layout
      (as with mermaid 11); the dark/light toggle re-renders them; a bare
      `.mmd` file renders as one diagram; − / % / + zoom and drag-to-pan
      work; a half-typed diagram keeps showing its source (no error box);
      a diagram inside a collapsed `<details>` renders when expanded.
- [ ] Mermaid opt-ins: front matter `config: layout: elk` lays the diagram
      out with ELK; a `usecase-beta` diagram renders. **macOS**: check both
      (ELK is the code most exposed to the MacPorts JSC number bug).
- [ ] HTML mode renders (auto by file type + forced via toolbar/Preferences);
      mode changes persist.

## Terminal (WVM) — both placements

- [ ] Shell spawns in the current document's directory; typing, colors,
      resize (drag the splitter) all work.
- [ ] `exit` + Enter restarts the shell.
- [ ] Windows, auto-detected shell: `cat`/`type` of a UTF-8 file without a BOM
      shows Cyrillic correctly in PowerShell and cmd (UTF-8 session).
- [ ] Bound Geany chords reach the shell while focused (Ctrl+K, Ctrl+W …
      Linux/macOS: via the key snooper); Ctrl+Shift+C/V copy/paste,
      Ctrl+Shift+E focuses the editor.
- [ ] Font family/size change in Preferences applies live to both panes;
      Ctrl+= / Ctrl+- / Ctrl+0 zoom only the focused pane, don't persist,
      and reset when the configured font changes.
- [ ] Scrollback honors the setting (`seq 1 40000` with the default 30000
      keeps ~30000 lines; Ctrl+F still finds text deep in the scrollback).
- [ ] Selection shows a visible highlight; select in the editor →
      middle-click in the terminal pastes (and vice versa); no double-paste.
- [ ] Web links: `echo https://example.com/a?b=1` shows a dotted blue
      underline right away; hovering adds xterm's solid underline and a
      "Ctrl+click to open the link" tooltip; a plain click or double-click
      only selects; **Ctrl+click** opens it in the OS browser. An OSC 8
      hyperlink (`printf '\e]8;;https://example.com\e\\link\e]8;;\e\\\n'`)
      does the same — no confirm dialog; a `file://` one (`ls --hyperlink`)
      gets no mark. A URL wrapped over two rows is marked on both; marks
      follow scrolling and resizing; inside `less`/`vim` (alternate screen)
      only the hover underline shows.
- [ ] With "Open links in the Web Browser (WVM) pane" on, Ctrl+click opens
      the link there and brings its tab — and a hidden sidebar — to the
      front. The option greys out while "Recognize web links" or the
      browser pane is off; with the pane disabled, links go to the OS
      browser. With recognition off the dotted marks disappear, plain URLs
      no longer underline on hover and Ctrl+click does nothing (OSC 8 links
      still underline on hover — xterm's built-in provider can't be
      switched off — but stay inert); applies live, both panes.
- [ ] Instances > 1: tab row appears, shells spawn lazily per tab,
      background tab tints amber on output and clears when viewed.
- [ ] Count lowered: highest tabs close, shells end. Count 0: pane disappears.
- [ ] Side pane + **Split Window** plugin: split before/after enabling the
      side terminal — the terminal stays rightmost; unsplit/disable in any
      order restores the layout.

## Web Browser (WVM)

- [ ] Address bar: bare domain → https, `localhost:PORT` → http; links
      navigate in-pane; `target=_blank` stays in-pane.
- [ ] Back/forward/reload/home; Home honors the configured home page and its
      tooltip shows it.
- [ ] **Ctrl+F** (pane focused) opens find-in-page — Edge bar on Windows, the
      plugin's bar on WebKitGTK (highlights, match count, Enter/Shift+Enter,
      Escape closes). **Ctrl+F in the editor still opens Geany's Find.**
- [ ] Preview/terminal panes are still pinned (external links → OS browser).

## Settings & Tools

- [ ] Every Preferences change applies live (panes created/destroyed, counts
      resized, shell used on next start).
- [ ] Config file created with defaults on first run; legacy keys migrate.
- [ ] **Copy File Path (WVM)**: copies the absolute path, greys out on
      unsaved documents, toggling the setting adds/removes it immediately.
- [ ] **Simplify Typography (WVM)**: `a—b` → `a - b`, curly quotes → straight,
      `│└→` → `|+->`; only the selection changes when one exists; the whole
      run is one Ctrl+Z; greys out on read-only documents; unticking a group
      checkbox leaves that group's symbols alone. The extra groups
      (checkmarks, legal marks, fullwidth, up/down arrows, block shading,
      superscripts) start unticked and do nothing until enabled.

## Platform-specific

- [ ] **Windows**: editor copy → paste churn with a preview open (the GTK
      clipboard crash regression, needs GTK3 ≥ 3.24.38).
- [ ] **Linux/NVIDIA**: panes render (auto `WEBKIT_DISABLE_DMABUF_RENDERER`).
- [ ] **macOS**: first pane load may take ~10 s under XQuartz (once per run);
      terminal selection highlight visible (JSC packed-RGBA workaround).
