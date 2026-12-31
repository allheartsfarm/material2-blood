# material2-blood 0.0.1 (unfinished, generated)

Material Design 2 for [Blood UI](https://blood-lang.org), to be generated from
[@mui/material 7.3.11](https://github.com/mui/material-ui) (Material UI) by an automatic
translation pipeline. **Almost nothing is written yet.**

## Where it stands

| | Count |
| --- | --- |
| Components that render in Blood | **0 of 156** |
| Functions written | 0 of 6,482 module functions read (`docs/gaps.json`) |

The pipeline reads all of Material UI (156 components), but its Blood writer needs typed values,
and the published JavaScript build carries no types, so every function is held back at its
signature. The next steps are reading TypeScript types, and lowering React to Blood UI views and
CSS to Blood styles. Nothing here is written or filled in by hand.

## Licence

@mui/material is MIT-licensed; its licence is kept as `LICENSE-ORIGINAL`, and this port is under the
same terms. "Material Design" is Google's and "MUI" is MUI's; this project is not affiliated with
either.

## Next

This first run read Material UI's published CommonJS build, where each file is one untyped wrapper
function. The next run reads its ES-module source with the 1,208 `.d.ts` type files Material UI
ships, so each function is its own step with the authors' types.
