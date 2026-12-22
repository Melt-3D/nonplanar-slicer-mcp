# @melt3d/nonplanar-slicer-mcp

A 3D printing [MCP](https://modelcontextprotocol.io) server for non-planar
(nonplanar) slicing: it turns STL models into gcode, with conical layers that
print overhangs without supports.

It lets AI agents (Claude, Cursor, VS Code and other MCP clients) slice for
FDM 3D printers, on Melt3D's servers, through the
[Melt3D Slicer API](https://melt3d.eu/api): the most advanced nonplanar
slicing. Besides flat layers, it slices **conical layers**, which print
overhangs leaning outwards (or inwards) without support: the server bends the
part, slices it and maps the G-code back onto the bed itself.

The agent names an STL file on your computer; the server sends it to the API
and writes the G-code beside it, then tells the agent the layer count and the
estimated print time and filament. Neither file passes through the
conversation.

## Tools

| Tool | What it does |
|---|---|
| `slice_model` | Slices an STL file into a G-code file. Layers: `layers` (`planar` or `conical`) and `cone_angle` (degrees, 5 to 85 either way). Settings: `engine` (PrusaSlicer, CuraEngine, OrcaSlicer), `layer_height`, `first_layer_height`, `perimeters`, `infill_density`, `infill_pattern`, `nozzle_temp`, `bed_temp`, `brim_width`, `supports`, `bed_origin` |
| `slicer_settings` | Describes the settings, the key kinds, the limits and where pricing is |

## Price

| | Per slice |
|---|---|
| Flat layers | 0.10 EUR |
| Conical layers | 0.20 EUR |

New accounts start with 1 EUR of free credit, no card needed: 10 flat slices
or 5 conical ones. Refused and failed slices are free. Current prices are at
[melt3d.eu/api](https://melt3d.eu/api#pricing).

## Getting a key

A person has to do this once, in a browser. There is no API for creating keys.

1. Sign in or create an account at
   [auth.melt3d.eu/developers](https://auth.melt3d.eu/developers).
2. Accept the [API terms](https://melt3d.eu/api/terms). The free credit starts
   here.
3. Create a key and copy it: it starts with `m3d_live_` and is shown once.
4. Set it as `MELT3D_API_KEY`, as under Setup.

## Setup

Claude Code:

```sh
claude mcp add meltslicer --env MELT3D_API_KEY=m3d_live_… -- npx -y @melt3d/nonplanar-slicer-mcp
```

Claude Desktop, Cursor and other clients that read an `mcpServers` config:

```json
{
  "mcpServers": {
    "meltslicer": {
      "command": "npx",
      "args": ["-y", "@melt3d/nonplanar-slicer-mcp"],
      "env": { "MELT3D_API_KEY": "m3d_live_…" }
    }
  }
}
```

Then ask, for example: "Slice ~/models/bracket.stl at 0.2 mm layers with 20%
gyroid infill", or "Slice ~/models/vase.stl in conical layers at 30 degrees so
its overhang prints without support."

## Which printers it works with

A normal 3-axis FDM printer is fine, for flat and for conical layers. The
G-code is made of ordinary X, Y, Z and E moves, for a 0.4 mm nozzle and
1.75 mm filament. In conical layers the bed stays level and Z moves together
with X and Y. You do not need a Melt3D printer.

There is no printer, bed size or start G-code setting, so four things are up
to you:

- **Start and end G-code.** The file opens with the engine's generic start:
  heat, home (`G28`), lift the nozzle. It has no bed levelling and nothing
  specific to your printer. Replace it with the start and end G-code from your
  own slicer's printer profile. Conical layers can end beside a taller part of
  the print, so your end G-code must lift the nozzle above the part before it
  moves sideways, as the generic one does.
- **Position on the bed.** The STL's X and Y are used as bed coordinates. A
  model that reaches below 0 in either, such as one centred on 0,0, is refused
  and not billed. Move it first: to 110,110 for the middle of a 220 x 220 mm
  bed. If your printer has 0,0 in the middle of its bed, as delta printers do,
  set `bed_origin` to `center`, and the position is not checked.
- **Bed size and height.** Check that the part fits: the API does not know how
  far your bed reaches. Only OrcaSlicer with flat
  layers refuses a part outside its bed, which it takes to be 200 x 200 mm.
- **Temperatures.** Set `nozzle_temp` and `bed_temp` for your filament.

Bambu Lab printers take a sliced 3MF (`.gcode.3mf`) from Bambu Studio. This
server writes plain `.gcode` only.

## Will the print head clear the cone?

**Nothing checks this for you.** Neither this server nor the API knows your
hotend, and `cone_angle` accepts up to 85 degrees, far more than a normal
hotend clears. Measure yours before you print:

- `h`: the height from the nozzle tip up to the lowest part beside it (heater
  block, silicone sock, fan duct or probe)
- `r`: how far out from the nozzle that part reaches

The steepest cone that part clears is `atan(h / r)`. Do it for each part and
take the smallest angle.

| `h` | `r` | Steepest `cone_angle` |
|---|---|---|
| 2 mm | 12 mm | 9 degrees |
| 4 mm | 12 mm | 18 degrees |
| 8 mm | 12 mm | 33 degrees |

Many hotends clear less than 18 degrees, so the default of 15 can already be
too steep. A long, pointed nozzle clears more.

## Which overhangs conical layers can print

Leaning the layers by `cone_angle` adds about that many degrees to the
overhang you can print. Starting from 50 degrees from vertical with flat
layers:

| `cone_angle` | Overhang, from vertical |
|---|---|
| 10 | about 60 degrees |
| 15 | about 65 degrees |
| 30 | about 80 degrees |
| 40 | about 90 degrees (a flat shelf) |

This is geometry, not a print result: material and cooling move it.

Conical layers do not help with:

- **Flat shelves and ceilings.** They need a cone of about 40 degrees, more
  than a normal hotend clears.
- **Overhangs that face both ways.** A part gets one cone, around the middle of
  its footprint. A positive angle helps undersides that face away from the
  middle and makes those that face it worse; a negative angle does the
  opposite. Arches, bridges and sideways holes have both.
- **Overhangs close to the bed.** The bottom 1 mm is flat and the cone builds up
  above it: over about 10 mm for a part 100 mm wide at 15 degrees, and about
  40 mm at -15 degrees.
- **Anything that starts in mid-air**, such as a part that hangs down.

For those, use flat layers with `supports: "bed"`, turn the part, or split it.

## A real print

<img src="https://melt3d.eu/assets/product/booth-toolhead-printing-800.webp" width="400" alt="A pink dinosaur part-way through a print on the Melta MK1. Its top layer slopes down from the middle of the back to the tail and the head.">

A non-planar print in progress on Melt3D's own printer, the Melta MK1, whose
long nozzle is made for sloped layers. There are no published test prints from
other printers yet. Start with a small part, check the G-code in a viewer and
stay with the first print.

## Behaviour

- Only STL files, up to 100 MiB. Export other formats as STL first. Conical
  layers need a binary STL, and take no supports.
- The G-code goes beside the model (`bracket.stl` to `bracket.gcode`) unless
  `output_path` says otherwise, and an existing file is replaced only with
  `overwrite: true`.
- A busy server (503) or a rate limit (429) is retried up to three times,
  as `Retry-After` says, with one `Idempotency-Key`: a retry is never billed
  twice.
- Refusals reach the agent in the API's own words, such as a spending cap
  reached or a setting out of range.
