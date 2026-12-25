# Redox ARMv7 resource-packaging notes

This repository contains desktop resources rather than architecture-specific
executable code. The inspected tree includes shared fonts, application and
MIME icons, Orbital UI images, and an `icons` Git submodule.

## ARMv7 considerations

The resources do not need to be compiled for AArch32. They do need to be
present in the ARMv7 system image at the paths expected by Orbital and its
applications.

The OrbUtils launcher loads its start-button artwork from
`/usr/share/icons/places/start-here.svg`, provided by this repository at
`usr/share/icons/places/start-here.svg`. The SVG is based on the
Rdux Dux mascot, with a square viewBox and transparent side margins so the
launcher can fit the artwork into its square icon canvas without stretching it. The former `start-here.png` raster asset has been removed;
the launcher renders the SVG at runtime through its existing `resvg` support.
Keep the SVG path intact when assembling the system image.

- Include the fonts, icons, and UI artwork in the ARMv7 package/image.
- Ensure the `icons` submodule is initialized and pinned to the intended
  revision when assembling the resources.
- Verify that resource paths and symlinks resolve in the installed image.
- Verify SVG rendering, transparency, UI scaling, and legibility on the Orange Pi One's display output; do not assume a fixed 1080p mode for the H3 board.

## Status

**No CPU-specific port is identified for this repository.** ARMv7 readiness
here is an image-packaging and runtime-resource validation task, not a claim
that the complete Orbital desktop is already supported on the target.
