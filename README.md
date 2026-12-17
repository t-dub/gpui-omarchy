# Theme contrast in disktree and the component gallery

Aetheria uses the canvas color as text on its teal selection. The old loader
also chose it for headings. In disktree the selection summary disappeared.
In the gallery the table lost its column labels.

Recorded 2026-12-17. The first seven comparisons use [Aetheria][aetheria].
Open either screenshot for its native 1024 × 1024 capture.
Each pair uses the same window size and 100% zoom on Linux with Xvfb.
The screenshots use indexed PNGs for size.
The ratios below come from the library's floating-point colors before PNG
encoding. They describe the named surfaces, not every pixel of a tile or
translucent overlay.

## disktree · Size

Compare the tile names and the selection summary.

Before | After
--- | ---
![Before][aetheria-disktree-b] | ![After][aetheria-disktree-a]

[aetheria-disktree-b]: aetheria-disktree-before.png
[aetheria-disktree-a]: aetheria-disktree-after.png

## disktree · Files

The same names identify files after the layout changes.

Before | After
--- | ---
![Before][aetheria-files-b] | ![After][aetheria-files-a]

[aetheria-files-b]: aetheria-files-before.png
[aetheria-files-a]: aetheria-files-after.png

## disktree · Age

The age ramp uses the theme accent.

Before | After
--- | ---
![Before][aetheria-age-b] | ![After][aetheria-age-a]

[aetheria-age-b]: aetheria-age-before.png
[aetheria-age-a]: aetheria-age-after.png

## Gallery · Table

The raised header shows the column names.

Before | After
--- | ---
![Before][aetheria-table-b] | ![After][aetheria-table-a]

[aetheria-table-b]: aetheria-table-before.png
[aetheria-table-a]: aetheria-table-after.png

## Gallery · Number input

The plus sign stays visible under the pointer.

Before | After
--- | ---
![Before][aetheria-number_input-b] | ![After][aetheria-number_input-a]

[aetheria-number_input-b]: aetheria-number_input-before.png
[aetheria-number_input-a]: aetheria-number_input-after.png

## Gallery · Button

Compare the enabled primary action.

Before | After
--- | ---
![Before][aetheria-button-b] | ![After][aetheria-button-a]

[aetheria-button-b]: aetheria-button-before.png
[aetheria-button-a]: aetheria-button-after.png

## Gallery · Alert

Compare the success message.

Before | After
--- | ---
![Before][aetheria-alert-b] | ![After][aetheria-alert-a]

[aetheria-alert-b]: aetheria-alert-before.png
[aetheria-alert-a]: aetheria-alert-after.png

## Flexoki Light · Alert

The warning and success text darken. The tint affects the final contrast.

Before | After
--- | ---
![Before][flexoki-light-alert-b] | ![After][flexoki-light-alert-a]

[flexoki-light-alert-b]: flexoki-light-alert-before.png
[flexoki-light-alert-a]: flexoki-light-alert-after.png

## Flexoki Light · Table

Status labels share the light panel with ordinary text.

Before | After
--- | ---
![Before][flexoki-light-table-b] | ![After][flexoki-light-table-a]

[flexoki-light-table-b]: flexoki-light-table-before.png
[flexoki-light-table-a]: flexoki-light-table-after.png

## Tokyo Night · Table

Control with a readable heading color.

Before | After
--- | ---
![Before][tokyo-night-table-b] | ![After][tokyo-night-table-a]

[tokyo-night-table-b]: tokyo-night-table-before.png
[tokyo-night-table-a]: tokyo-night-table-after.png

## Reproduce

The gallery uses gpui-omarchy at `0b0e304` and the proposed patch. Use
`cargo build --locked --example gallery` in each tree. Point the built
application at a temporary home containing the unmodified theme. For example,
from the repository root with `palette` set to the path to colors.toml, run

```sh
demo=$(mktemp -d)
current=$demo/.local/state/omarchy/current
mkdir -p "$current/theme"
cp "$palette" "$current/theme/colors.toml"
echo aetheria > "$current/theme.name"
HOME="$demo" target/debug/examples/gallery table
```

Repeat with `number_input`, `alert` and `button`. Hover the plus button in
Number input. The light and control cases use Omarchy 4.0.0.alpha's
`flexoki-light` and `tokyo-night` files.

[Disktree v0.11.0][dt] uses gpui-omarchy 0.1.3 and an older GPUI Kit.
Both captures build the same unmodified app with a local copy of 0.1.3.
The second build applies [the loader backport](disktree-compat.patch).
This comparison isolates the palette change from framework upgrades.

From a clean disktree v0.11.0 checkout, put a writable copy of the 0.1.3
crate in `target/compat` and set `patch_file` to the absolute path of the
backport. Use the temporary Aetheria home above and a synthetic tree only.

```sh
build() {
    cargo build --bin disktree --config 'patch.crates-io.gpui-omarchy.path="target/compat"'
}
build
cp target/debug/disktree target/before
(cd target/compat && patch -p1 < "$patch_file")
build
cp target/debug/disktree target/after
mkdir -p "$demo/Projects/code/atlas/target" "$demo/Projects/.cache/uv"
dd if=/dev/zero of="$demo/Projects/code/atlas/target/debug" bs=1M count=30
dd if=/dev/zero of="$demo/Projects/.cache/uv/archive" bs=1M count=15
HOME="$demo" target/before "$demo/Projects"
HOME="$demo" target/after "$demo/Projects"
```

Press `t` twice to compare file count and age. The captures also include
sample media, documents and another project. No desktop palette override
or user data is involved.

## Changes by theme

Compared the old and new loader on each file. This table covers body,
secondary, bright, accent and status text, surface, inset and selection
text. Values derived from these roles can also change.

Theme | Changed roles
--- | ---
aetheria | secondary, bright, accent, success
catppuccin | None
catppuccin-latte | secondary, accent, danger, warning, success
ethereal | None
everforest | secondary, danger
flexoki-light | danger, warning, success
gruvbox | secondary, danger
hackerman | None
jade-horse | None
kanagawa | danger, success
last-horizon | warning
lumon | danger, success
lupine | danger, warning
matte-black | danger, warning
miasma | accent, danger, warning, success
nord | accent, danger
retro-82 | success
ristretto | None
rose-pine | secondary, accent, danger, warning
solitude | danger
starship | None
tokyo-night | secondary
vantablack | None
white | accent

## Palette checks

The test helper checks normal text and metadata on the canvas, raised panel
and inset. It checks headings, links and statuses on canvas and panel, then
checks the paired foregrounds on primary, selection and destructive fills.
An additional local run passed all 23 installed Omarchy themes and Aetheria.
Each pair below gives canvas and panel ratios except for secondary, which
shows canvas and inset. Selection uses its own foreground.

```text
aetheria: bright 19.53/18.57 secondary 4.92/4.51 accent 4.74/4.51 selection 8.03
catppuccin-latte: bright 7.06/6.04 secondary 5.28/4.70 accent 5.30/4.53 selection 5.17
catppuccin: bright 11.34/8.69 secondary 6.96/7.60 accent 7.79/5.97 selection 6.31
ethereal: bright 13.67/11.87 secondary 7.88/8.05 accent 5.65/4.91 selection 9.16
everforest: bright 7.38/6.40 secondary 5.20/6.29 accent 5.74/4.98 selection 5.57
flexoki-light: bright 18.62/15.00 secondary 8.57/7.65 accent 6.36/5.12 selection 11.98
gruvbox: bright 8.16/6.42 secondary 5.74/6.49 accent 5.94/4.67 selection 4.88
hackerman: bright 17.45/15.78 secondary 9.92/10.12 accent 15.05/13.60 selection 13.60
jade-horse: bright 14.83/11.37 secondary 7.94/8.64 accent 8.49/6.51 selection 8.30
kanagawa: bright 11.26/8.93 secondary 6.91/7.54 accent 11.26/8.93 selection 8.16
last-horizon: bright 14.60/14.60 secondary 10.74/10.93 accent 7.29/7.29 selection 5.95
lumon: bright 15.21/13.47 secondary 7.38/8.14 accent 8.80/7.79 selection 10.73
lupine: bright 20.12/19.26 secondary 6.90/6.09 accent 4.84/4.63 selection 13.62
matte-black: bright 10.08/8.97 secondary 6.10/6.33 accent 7.35/6.54 selection 7.72
miasma: bright 8.82/7.74 secondary 5.59/6.18 accent 5.15/4.52 selection 6.50
nord: bright 9.25/7.45 secondary 5.96/7.16 accent 5.59/4.50 selection 6.39
retro-82: bright 13.39/11.65 secondary 7.89/8.34 accent 9.30/8.09 selection 6.95
ristretto: bright 10.95/9.35 secondary 6.82/7.71 accent 6.33/5.40 selection 7.72
rose-pine: bright 6.66/6.07 secondary 5.09/4.53 accent 4.95/4.51 selection 5.25
solitude: bright 8.27/8.27 secondary 6.90/7.16 accent 4.70/4.70 selection 4.93
starship: bright 17.01/13.94 secondary 9.24/9.82 accent 8.28/6.78 selection 11.35
tokyo-night: bright 10.59/9.02 secondary 5.28/5.67 accent 6.79/5.78 selection 8.32
vantablack: bright 21.00/17.40 secondary 11.45/10.86 accent 6.33/5.24 selection 17.40
white: bright 21.00/11.54 secondary 10.41/9.55 accent 8.24/4.53 selection 11.54
```

[aetheria]: https://github.com/JJDizz1L/aetheria/blob/af16017600af330d03c92e6f64bd8601d40f7dbf/colors.toml
[dt]: https://github.com/tobi/disktree/tree/v0.11.0
