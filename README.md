# PrusaSlicer 3 slicing plugins

Lua plugins that change how PrusaSlicer 3 slices: what order the head visits things in, what
it lays down, and what it does over a surface it has already covered.

**They do not work on stock PrusaSlicer.** Stock 3.x runs Lua plugins, but only two kinds
that act before slicing starts: the user-invoked ones under the _Plugins_ menu, which act on
the model, and since `3.0.0-alpha13` the *Print Goals* (`print.print_mode`), which return a
table of print setting overrides. Every plugin here hangs off a *slicing* extension point
that the stock slicer does not have, so it needs the fork:

**<https://github.com/dzwiedziu-nkg/PrusaSlicer>**, branch `main`.

The fork adds the extension points and nothing else. Each is a place where the slicer stops
and asks a question it would otherwise answer itself, and with no plugin installed the G-code
is bit for bit the stock output — that is checked for every one of them.

**Without compiling:** the [releases](https://github.com/dzwiedziu-nkg/PrusaSlicer3-plugins/releases)
carry one archive per system (Linux x86_64, Windows 64-bit, macOS on Apple Silicon) holding the
fork already built, the plugins of this repository and the launcher described
[below](#switching-them-on-and-off). Unpack it, read its `README.txt`, start `plugin-launcher`.
They are unofficial builds, not Prusa Research releases, and are made by
[`.github/package.sh`](.github/package.sh) on GitHub's machines whenever the `release` branch
is pushed (`git push origin main:release`).

## The plugins

| directory | extension point | what it does |
|---|---|---|
| [`island-order/`](island-order/) | `slicing.island_order` | Chooses which of a layer's disjoint islands to print next, so a tall thin one is not returned to while it is still soft. |
| [`sequential-islands/`](sequential-islands/) | `slicing.island_sequence` | Finishes one upper part of an object to the top before starting the other, once they have split from a common base. Experimental. |
| [`short-extrusion/`](short-extrusion/) | `slicing.extrusion_filter` | Drops extrusions too short to be worth the travel that reaches them. |
| [`bridge-density/`](bridge-density/) | `slicing.fill_planner` | Spaces bridge lines by the bead the nozzle actually lays rather than by the flattened width the slicer assumes, so adjacent strands touch instead of hanging alone. |
| [`hull-line/`](hull-line/) | `slicing.fill_planner` + `slicing.layer_planner` | Prints the deck before the wall that runs past it, and thins the solid infill there, where a part turns from sparse infill into solid layers. **Both halves of Prusa's own experiment against the Benchy hull line**, and they were not sure the thinning was what helped. |
| [`cross-hatch/`](cross-hatch/) | `slicing.fill_planner` | 3D Honeycomb with the straight phase stretched over several layers, so those layers fuse into a wall before the zigzag carries the pattern round to the perpendicular direction. **A reimplementation of OrcaSlicer's Cross Hatch.** |
| [`gradient-infill/`](gradient-infill/) | `slicing.fill_planner` | Packs the sparse infill closer near the walls and lets it open out towards the middle, so the material goes where the part is stiffest. |
| [`radial-bridge/`](radial-bridge/) | `slicing.fill_planner` | Bridges an annular gap with spokes from the inner island to the surrounding wall, instead of parallel lines across the whole opening. |
| [`support-ironing/`](support-ironing/) | `slicing.pass_planner` | Irons the top of a support interface, so the underside of the overhang cast against it comes out smooth. |
| [`alternate-extra-wall/`](alternate-extra-wall/) | `slicing.perimeter_planner` | Adds one wall on every other layer, so the infill is wedged between walls instead of meeting the same seam all the way up. |
| [`reverse-on-even/`](reverse-on-even/) | `slicing.loop_direction` | Walks the wall loops of every other layer the other way round, so a wall over air is dragged in alternating directions as it cools instead of always the same way. **A reimplementation of OrcaSlicer's `overhang_reverse`.** |
| [`purge-after-pause/`](purge-after-pause/) | `slicing.resume_planner` | Purges into the room the layer's own infill leaves, first thing after a pause or a colour change, so the wall comes through the pause without a gap and the drip lands inside the part. |
| [`bridge-counterbore-hole/`](bridge-counterbore-hole/) | `slicing.slice_planner` + `slicing.perimeter_planner` | Stops a counterbore being walled in mid-air, either by closing the hole for one layer or by leaving the unsupported ring to the fill stage. **A reimplementation of OrcaSlicer's `counterbore_hole_bridging`, in both of its modes.** |
| [`overhang-chamfer/`](overhang-chamfer/) | `slicing.slice_planner` | Chamfers small 90° overhangs away by letting each layer's outline reach only so far past the layer below, so the printer never lays a bead onto air where a chamfer would have done. |
| [`make-overhang-printable/`](make-overhang-printable/) | `slicing.slice_planner` | Carries an overhang on a cone of new material built up from underneath, so it is printed on a slope instead of onto air. **A reimplementation of OrcaSlicer's `make_overhang_printable`.** |
| [`overhang-by-size/`](overhang-by-size/) | `slicing.slice_planner` | Chamfers small overhangs off and carries big ones on a cone, choosing by size — what the two plugins above do, in one. |
| [`wipe-tower-cancel/`](wipe-tower-cancel/) | `slicing.object_labels` | Puts the wipe tower on the list of objects the printer can cancel mid-print. |

**Several of these share a hook, and the slicer loads one plugin of each type** — so where two
rows name the same extension point, symlink one or the other, not both.

- `overhang-chamfer`, `make-overhang-printable`, `overhang-by-size` and
  `bridge-counterbore-hole` are all `slicing.slice_planner`. They are answers to the same question — take the overhang off, or put
  something under it — and `overhang-by-size` is the superset: it does both, choosing by size.
- `bridge-counterbore-hole` in its partial mode also takes `slicing.perimeter_planner`, so it
  displaces `alternate-extra-wall` as well as the three above.
- `cross-hatch`, `gradient-infill`, `radial-bridge`, `bridge-density` and `hull-line` are all
  `slicing.fill_planner`. Two
  infill patterns are alternatives the way `fill_pattern` is; `radial-bridge` only touches
  bridges, so it is the one you would most want alongside another, and cannot have.
- `hull-line` is the only plugin here on `slicing.layer_planner`, so its ordering half never
  collides with anything. Its two halves are two files in one directory, and the fill planner
  is claimed by the file rather than by the setting that turns it off - so to keep the ordering
  half beside another fill planner, delete `hull_line.lua` from the installed bundle.

## Switching them on and off

The slicer has no screen for slicing plugins, so this repository brings one. In a downloaded
package it is the program `plugin-launcher`; from a checkout:

```bash
git clone https://github.com/dzwiedziu-nkg/PrusaSlicer3-plugins
./PrusaSlicer3-plugins/plugin-launcher.py
```

It lists every plugin here with a checkbox, links the ticked ones into the slicer's data
directory, unlinks the others and starts the fork. Ticking two plugins that ask for the same
extension point gets a warning, since the slicer would load only one of them. *Apply* does
the linking without starting anything, which is enough when the slicer is already running.

It finds the fork's binary by itself in a package, when the fork is checked out and built
next to this repository (`../PrusaSlicer`), or when `prusaslicer-fork` is on the `PATH`;
otherwise point the field at `build/src/slic3r-app-launcher/slic3r-app-launcher` once and it
is remembered.
From a checkout it needs Python 3 with Tk (`sudo apt install python3-tk`); the packages carry
their own. It only ever creates and removes links (symlinks, and junctions on Windows, where
a symlink needs administrator rights): a plugin that sits in the data directory as a real
directory is shown and left alone. `plugin-launcher.py --link ID...` links exactly the named
plugins and unlinks the others without opening a window.

## Installing one by hand

A slicing plugin is a directory containing `manifest.json` and the Lua that implements the
extension point. It is installed by putting that directory — **named exactly as the `id` in
its `manifest.json`** — into the data directory's `lua/`:

```bash
ln -sfn "$PWD/support-ironing/com.github.dzwiedziu-nkg.support-ironing" \
        ~/.config/PrusaSlicer3-dev/lua/
```

The data directory is `~/.config/PrusaSlicer3-dev` on Linux, `%APPDATA%\PrusaSlicer3-dev` on
Windows and `~/Library/Application Support/PrusaSlicer3-dev` on macOS (the `-dev` suffix comes
from the alpha or beta version the fork tracks). Removing the symlink disables the plugin. Since
`3.0.0-alpha13` the slicer skips - silently, at INFO log level - any bundle whose
`min_slicer_version` is above its own, and in semver a plain `3.0.0` is *above* every
`3.0.0-alphaN`; the manifests here say `3.0.0-alpha11` for that reason. The directories are
re-scanned for **every slice**, so editing a `.lua` file takes effect on the next slice — no
restart and no rescan.

## Configuring one

Slicing plugins have no user interface. `PluginSystem::execute_plugin()` refuses anything that
is not a `project.plugin`, so the _Plugins_ menu and its parameter dialog are reachable only by
the user-invoked kind. Every plugin here is configured through a `settings.lua` sitting next to
its Lua source, and each one documents its own settings in its README.

`settings.lua` is read inside a `pcall`, which means **a syntax error in it is reported
nowhere**: the file is ignored and the defaults apply. That is the first thing to suspect when
a setting appears to do nothing.

## Licence

Each plugin carries its own `LICENSE`.
