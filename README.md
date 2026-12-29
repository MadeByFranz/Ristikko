# Ristikko

Timber roof truss calculator in the browser. https://madebyfranz.github.io/Ristikko/

- **12 truss types:** Fink (W), three-bay Fink, king post, queen post, Howe, Pratt, fan, attic, scissor, mono-pitch, flat, and rafters with a collar tie. Eaves overhang, off-centre ridge and raised walls.
- **Solver:** 2D direct-stiffness frame with hinged member ends. Chords run through, webs, ridge and heels are hinged. Can be switched to rigid joints.
- **Loads:** Finnish annex to EN 1990. Even and drifted snow, own weight alone, attic floor load, and wind lift to EN 1991-1-4. `kmod` follows the shortest load in each case.
- **Checks:** EN 1995-1-1 tension, compression, bending, buckling, lateral torsional buckling, shear, bearing, and sag with creep, including the sag of each board between joints.
- **Find the smallest sizes that hold** steps through standard depths and adds web braces if needed.
- **Joints:** nail plates, nails, screws, bolts and steel plates, for every joint.
- **Output:** timber list, printable report, DXF, and a link that opens the same truss.

One HTML file, no build and no server. Saved trusses stay in the browser.

For study and early planning only. A qualified structural designer must check any truss before it is built.

MIT, see `LICENSE`.
