<p align="center">
  <img src="assets/logo.png" alt="cardcull logo" width="140" />
</p>

<h1 align="center">cardcull</h1>

<p align="center">
  A fast, zero-copy, catalog-free SD card photo &amp; video culler written in <a href="https://github.com/anomalyco/blood">Blood</a>.
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="cardcull native darkroom GUI" width="100%" />
</p>

Built for culling Nikon (and other camera) SD cards **directly in place** before importing into Immich or any photo library — a free, local-only alternative to the pre-import culling step of FastRawViewer or Photo Mechanic:

- **Zero-copy culling:** Rejecting a shot moves its files via instant filesystem `rename()` to `<card>/_Rejected/<folder>/` (outside `DCIM/`). Works instantaneously even on 50 GB `.MOV` video clips, uses zero Mac SSD space, and never deletes a single byte.
- **Atomic RAW+JPEG pair handling:** Groups `.JPG` + `.NEF` / `.NRW` / `.DNG` / `.CR2` / `.CR3` / `.ARW` / `.RAF` pairs into one logical shot. Press `X` to reject both files together, or `U` / `--restore` to move both back atomically.
- **Fast pure-Blood `.NEF` preview:** Extracts the full-resolution embedded JPEG preview from Nikon `.NEF` TIFF/EXIF headers without requiring LibRaw, with EXIF orientation and `DateTimeOriginal` parsing.
- **Burst clustering & largest-first video triage:** Clusters rapid bursts (`<= 2s`), sorts largest-first (`S` or `--largest`) so huge unwanted `.MOV` clips are caught first, and reveals any file in Finder (`O`) for instant Spacebar QuickLook.
- **Live Luma histogram & clipping meter:** Shows a 64-bin Luma histogram with highlight and shadow clipping percentages right in the darkroom inspector.
- **Safe CLI inspection & recovery:** Scriptable `--scan --json`, `--largest`, `--rejected`, `--restore <STEM>`, and `--restore-all` subcommands with no-overwrite safety guardrails.

## Build & Run

Requires [Blood](https://github.com/anomalyco/blood) (`0.0.25+`) and Clang 16+ (macOS 15+ arm64 or Linux x86-64/arm64):

```sh
blood check
blood test
blood lint
blood build -o cardcull
```

Optional: symlink onto your `$PATH`:

```sh
ln -sf "$(pwd)/cardcull" ~/.local/bin/cardcull
```

### Usage

All CLI subcommands auto-detect a single mounted `/Volumes/*/DCIM` card when `CARD_PATH` is omitted.

```sh
# Open the native darkroom GUI (auto-detects /Volumes/*/DCIM or opens a folder picker)
cardcull
cardcull /Volumes/nikon-2

# Read-only card summary (pairs, bursts, rejected totals, and largest videos)
cardcull --scan /Volumes/nikon-2
cardcull --scan --json /Volumes/nikon-2

# List the top N largest shots (default N = 10; optional --videos, --pairs, --json)
cardcull --largest /Volumes/nikon-2
cardcull --largest 15 /Volumes/nikon-2
cardcull --largest --videos 5 --json /Volumes/nikon-2

# Inspect rejected shots in <card>/_Rejected/ grouped by (folder, stem)
cardcull --rejected /Volumes/nikon-2
cardcull --rejected --json /Volumes/nikon-2

# Atomically restore a rejected shot (case-insensitive stem, or <folder>/<stem>) back to DCIM/
# Moves paired .JPG + .NEF together and refuses to overwrite any existing destination file
cardcull --restore DSC_0001 /Volumes/nikon-2
cardcull --restore 100NZ5_2/DSC_0001 /Volumes/nikon-2

# Atomically restore every rejected shot back to DCIM/ (skips any destination conflict safely)
cardcull --restore-all /Volumes/nikon-2

# Show full CLI help
cardcull --help
```

### CLI Flags Reference

| Command | Description |
|---|---|
| `cardcull [CARD_PATH]` | Launch the native darkroom GUI |
| `cardcull --scan [--json] [CARD_PATH]` | Read-only summary of shots, pairs, bursts, rejected totals, and largest videos |
| `cardcull --largest [N] [--videos \| --pairs] [--json] [CARD_PATH]` | Top `N` largest shots (default `10`) sorted by total bytes descending |
| `cardcull --rejected [--json] [CARD_PATH]` | List `<card>/_Rejected/` grouped by `(folder, stem)` with shot/file counts and bytes saved |
| `cardcull --restore <STEM> [--json] [CARD_PATH]` | Atomically restore matching `<STEM>` (or `<folder>/<STEM>`) back to `DCIM/` without overwriting |
| `cardcull --restore-all [--json] [CARD_PATH]` | Atomically restore all rejected shots back to `DCIM/` without overwriting |
| `cardcull --screenshot <OUT.PNG> [CARD_PATH]` | Render one offscreen headless Retina frame of the GUI to a PNG file |
| `cardcull --help` / `-h` | Print CLI usage and keyboard shortcuts |

### Keyboard Shortcuts (GUI)

| Key | Action |
|---|---|
| `←` / `→` or `A` / `D` | Previous / Next shot |
| `K` or `Space` | Keep and advance |
| `X`, `Backspace`, `Delete` | Atomically move shot (all paired files) to `<card>/_Rejected/` |
| `U` | Undo last reject (restores all paired files back to `DCIM/`) |
| `Z` | Toggle fast preview vs full-resolution decode |
| `H` | Toggle inspector & histogram panel |
| `S` | Toggle sort order (`Capture time` vs `Largest first`) |
| `F` | Cycle filter (`All` → `Videos` → `RAW+JPG pairs`) |
| `O` | Reveal current file in Finder (for Spacebar QuickLook on `.MOV`s) |
| `Esc` / `Q` | Quit |

## License

MIT
