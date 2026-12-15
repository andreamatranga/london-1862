# London 1862 · Four reconstructions

**Live page: https://andreamatranga.github.io/london-1862/**

A side-by-side, first-person comparison of four walkable 3D reconstructions of the
[International Exhibition of 1862](https://en.wikipedia.org/wiki/1862_International_Exhibition)
in South Kensington, London. The building was demolished soon after the exhibition closed,
so it survives only in plans, catalogues, engravings and photographs.

Each reconstruction was built by a different AI model, working on its own, from the same
one-shot prompt. The prompt gives no plan, dimension, catalogue or image: the model has to
find the sources, read them, reconcile them and build the model. The full text is in
[PROMPT.md](PROMPT.md).

| Reconstruction | Catalogue records it reports |
|---|---|
| GPT-6.3 Astra | 34,110 |
| Sol | 139 |
| Claude 5.2 Medium | 23,686 |
| Claude 5.2 Fable on Max | 27,798 |

The record counts are not directly comparable: the models used different catalogues and
different counting methods.

## What the page does

It shows two of the four reconstructions next to each other and moves both cameras together,
so the same spot in the building can be compared across versions.

- **Pick the pair** with the two menus above the views. Choosing the version already on the
  other side swaps them.
- **Preset views**: nave, entire site, Cromwell Road front, ground plan, eastern and western
  domes, machinery annexe, upper gallery, picture gallery, gardens, main entrance, nave at
  eye height.
- **Camera link**
  - *Match landmarks* shifts each camera so that the domes and the south gallery line up,
    even though the models disagree on dimensions. The dome centres are 935 ft apart in
    GPT-6.3 Astra and Claude 5.2 Fable on Max, 1,000 ft in Sol and 914 ft in Claude 5.2
    Medium.
  - *Same coordinates* uses the same offsets from the nave centre in every model, which
    keeps those differences visible.
  - *Independent* lets each pane move alone.
- **Roof** and **Upper floor** cut the building away.
- **Explore** opens one reconstruction's own controls and catalogue. Right-click an exhibit
  there to inspect it.
- **Print · all four** renders all four versions from the current viewpoint into one image
  to download or copy.

### Controls

| Action | Keys |
|---|---|
| Look | Click a view to capture the mouse (or drag if capture is unavailable) |
| Move along line of sight | W / S |
| Strafe | A / D |
| Rise / descend | Space or E / Ctrl or Q |
| 4× speed | Hold Shift |
| Change speed | Mouse wheel, or the FPV speed slider |
| Release the mouse | Esc |

Movement passes through every surface. *Reset view* returns to the selected preset.

## Files

| File | Contents |
|---|---|
| `index.html` | The whole comparison, about 80 MB, with all four reconstructions and their data embedded. It needs no server and no network to run. |
| `PROMPT.md` | The prompt given to each model. |

To run it locally, download `index.html` and open it in a desktop browser. It takes a while
to load because of its size.

## Caveats

These are machine-made reconstructions, not scholarly ones. Each model worked from
whichever digitised sources it could reach, parsed scanned catalogues by OCR, and filled
gaps with assumptions: automatic layouts inside courts, generic stand-in models for most
exhibits, assumed heights where no drawing was found. The disagreement between the four
versions is the point of the comparison.

The embedded data link to the sources the models used, mainly scans on archive.org and
images from Wikimedia Commons and museum collections.

## Author

Andrea Matranga · [andreamatranga.net](https://www.andreamatranga.net)
