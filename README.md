# Gerber Viewer

A modern, offline Gerber and drill viewer for checking PCB fabrication data before it goes to production, made by **TunaBoy**.

**Open it here:** https://tunaackgz.github.io/gerber-viewer/

## What it does

**Opening files**
- Drop single files, a whole CAM output folder or a `.zip`
- Recognises PADS (`.pho`, `.drl`, including `MT` / `BM` mask files), Altium (`.GTL` … `.GBL`, `.G1…`, `.GP1…`, `.TXT`), KiCad, Eagle, Mentor and Gerber X2 automatically
- Unknown files are classified by content (a mask or paste layer is recognised by how its pads sit on the copper)
- Your own file-name rules (for example `*_MT*` → Top solder mask), saved in the browser
- Excellon drill format auto-detection for header-less files, editable per file

**2D inspection**
- Layer colours, opacity, top / bottom (mirrored) view, transparent layers, single layer mode
- Grid with snapping, file origin marker and a user origin
- Click any pad, track, region or hole for its D-code, aperture, width, length and X2 attributes
- Point-to-point rulers and edge-to-edge clearance measurement
- Net tracing: highlights all copper connected to a clicked object on every layer, through plated holes and negative planes
- Aperture and drill tables, quick checks (outline, alignment, drill format, smallest drill and track)

**Stackup and electrical rules**
- Stackup editor with a material library (FR-4, Rogers, Megtron, Taconic, …), copper weights and a cross-section drawing; the 3D view uses its thickness
- Impedance and current calculator: microstrip, grounded CPW, stripline, edge-coupled pairs, IPC-2221 current, loss and delay
- Net rules: give a traced net a target impedance, tolerance, frequency and maximum current; the check measures the real CPWG gap and the actual reference plane under every sample, flags plane voids, narrow tracks and too few vias
- RF checks: via-fence pitch and signal-via return (stitching) vias against λg/10 – λg/20 at the rule frequency
- Differential pair rules: Zdiff, pair spacing / coupling and P/N skew
- Power rules: worst-path DC resistance and voltage drop, current bottleneck (IPC-2221) and via current
- Length / delay matching groups with per-net skew
- Board-wide reference-plane scan: tracks that cross a void or split in the plane underneath
- IPC-D-356 netlist import: compares the CAD netlist with the Gerber copper and reports shorts, opens and test points that are not on a pad

**3D view**
- Realistic bare board: solder mask colour, silkscreen, ENIG / HASL / silver / OSP finish, board thickness
- Free 360° rotation, Altium-style rotation gizmo on Shift, `F` flips the board, `0` returns to top view, lighting modes including unlit
- Single layer mode and 2D highlights carry over to 3D
- Layer list controls the 3D view (hide the mask to see the copper)
- X-ray with exploded copper layers and a cross-section cut through the stack

**Report**
- One-click printable report (save as PDF) with 2D and 3D views, checks, layer stack, stackup, electrical rules, plane scan, netlist comparison and drill table

## Use it offline

The whole application is the single file `index.html`. Download it, copy it to any computer and open it in Chrome or Edge. It needs no installation and no internet connection, and it never sends your files anywhere: a Content-Security-Policy inside the file blocks every network request.

## License

**Copyright (c) 2026 TunaBoy. All rights reserved.**

You are welcome to **use** Gerber Viewer for free, for personal or professional work.
You may **not** modify it, copy or re-host its code, redistribute it, or present it as your own work
without written permission. See [LICENSE](LICENSE) for the full terms.

Gerber Viewer is an inspection aid and is provided without warranty. It does not replace your CAD tool's DRC or your manufacturer's CAM review.
