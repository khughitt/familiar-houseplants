# familiar-houseplants

Six potted houseplants for [familiar](https://github.com/khughitt/familiar), which gives
each coding-agent session a pet. The plants have no faces: each shows what the agent is
doing through its leaves, stems, soil and light.

![Six plants, one per row, each at rest, working, needing input, needing approval, in error and done](docs/preview.png)

Left to right: `idle`, `working`, `needs-input`, `needs-approval`, `error`, `done`. Top to
bottom: `fern`, `echeveria`, `basil`, `hoya`, `pothos`, `dieffenbachia`.

The images are AI-generated, created at Keith Hughitt's direction; he takes
responsibility for them, as documented in [docs/asset-rights.md](docs/asset-rights.md).

## Install

First [install familiar](https://github.com/khughitt/familiar#install). Then add this theme:

```sh
familiar theme add https://github.com/khughitt/familiar-houseplants
```

Installing a theme does not select it. To use this one, set its id in
`~/.config/familiar/config.yaml`. Create the file if it does not exist, and keep any other
settings:

```yaml
theme: houseplants
```

Then check it with `familiar whoami`, and see every plant with `familiar theme sheet`.
Familiar's README lists
[other themes and explains how to make your own](https://github.com/khughitt/familiar#themes).

## What is in the pack

`theme.yaml` describes the plants in the
[familiar theme format](https://github.com/khughitt/familiar-theme#readme), version 2.
`sprites/<plant>/` holds one image per state, and `sprites/<plant>/profile/` a close-up per
state for notifications and phone cards. Each project gets one of the six plants, chosen by
a hash of its project key, unless you pin one. `fern` holds the `default` role, which the
format requires one member to have.

The theme was made with [forge](https://github.com/khughitt/forge), which draws familiar
themes from images you pick. `sprites/<plant>/provenance.json` records the prompt and
request behind each image.

## Licensing

Everything in this repository is MIT licensed (see [LICENSE](LICENSE)), with these
exceptions, which are under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- The images: `sprites/**/*.png` and `docs/preview.png`. See
  [LICENSE-assets](LICENSE-assets).
- `README.md` and `docs/asset-rights.md`.
