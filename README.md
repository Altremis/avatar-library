# Altremis avatar library

23 people for the 3D office of Daftar. Daftar reads `library.json` and loads a face from here when an agent uses it.

| File | What |
|---|---|
| `library.json` | The list: id, sex (`f` or `m`), label, kind, model and picture |
| `faces/*.glb` | The 3D models, about 1 MB each, with mouth shapes for speaking |
| `faces/*.jpg` | The pictures, 480 x 480 |

The people come from the [Microsoft Rocketbox avatar library](https://github.com/microsoft/Microsoft-Rocketbox), MIT licence. We made them light enough for a web page and changed the colours of some. The licence is in `LICENSE.txt`.

To add a face: put its two files in `faces/`, add a line to `library.json`, and make a new release tag.
