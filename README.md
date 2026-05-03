# Yellow Reviewer Codex Pet

Yellow Reviewer is a custom Codex pet with two visual modes:

- Normal states use a chubby yellow companion without glasses.
- Review mode switches to round glasses for a focused work look.

This is an unofficial custom pet for personal Codex use. It is not affiliated with any existing character, product, or brand.

## Preview

![Yellow Reviewer contact sheet](qa/contact-sheet.png)

## Install

Copy the pet folder into your Codex custom pets directory:

```powershell
Copy-Item -Recurse ".\pets\yellow-reviewer" "$env:USERPROFILE\.codex\pets\yellow-reviewer" -Force
```

Restart Codex, then select `Yellow Reviewer` from the custom pets list.

## Files

```text
pets/yellow-reviewer/pet.json
pets/yellow-reviewer/spritesheet.webp
qa/contact-sheet.png
qa/review.json
```

## Validation

The packaged spritesheet is a Codex-compatible animated pet atlas:

- `1536x1872`
- `8 x 9` grid
- `192x208` cells
- transparent unused cells
- no validation errors or warnings in `qa/review.json`

MP4 previews are not included because the local build environment did not have `ffmpeg` installed.

## License

This pet is shared under the Creative Commons Attribution-NonCommercial 4.0 International license. See [LICENSE](LICENSE).
