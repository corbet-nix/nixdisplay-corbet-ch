# nixdisplay

Nix modules for the displays of a declarative Wayland desktop: a fleet-wide monitor identity
registry keyed by EDID, per-host output layouts with build-time positioning and overlap checks,
output role assignments, and kanshi profiles that select an arrangement by the set of connected
outputs. All of it is pure Nix: the modules describe hardware and geometry, they install nothing,
and they name no absolute binary.

The modules were extracted from `nixdesktop`, where they lived as `modules/monitors.nix`,
`modules/layouts.nix` and `home/kanshi.nix`; `modules/roles.nix` is part of this repository too.

## Flake inputs and family position

The only flake input is `nixpkgs` (`nixos-unstable`). No sibling `nix*` repository is a flake
input, and no sibling repository takes `nixdisplay` as a flake input.

The source comments in `flake.nix` and the module headers name [nixscroll][nixscroll],
[nixniri][nixniri] and [nixdesktop][nixdesktop] as the sibling repositories that read these tables
across a repository boundary. They do so defensively through `lib.probeFact`, without declaring a
flake input on this repository; `nixdesktop` uses `nixdisplay.layouts` to validate that a session's
`layout` pointer names a declared layout.

The tables this repository publishes are its own, so the modules here read each other with a
plain defensive `config.nixdisplay.<table> or {}`; `lib.probeFact` is used only by the sibling
repositories reading across a repository boundary.

## Flake outputs

| Output | Attributes | Contents |
|---|---|---|
| `nixosModules` | `monitors`, `layouts`, `roles`, `default` | the option modules below |
| `systemManagerModules` | `monitors`, `layouts`, `roles`, `default` | the same option modules |
| `homeManagerModules` | `kanshi`, `default` | `home/kanshi.nix` |
| `checks` | `monitor-identity`, `layout-geometry` | evaluation checks, for `x86_64-linux` and `aarch64-linux` |
| `formatter` | — | `nixfmt-rfc-style` for `x86_64-linux` and `aarch64-linux` |

`nixosModules.default` and `systemManagerModules.default` import `monitors.nix`, `layouts.nix`
and `roles.nix` together. `homeManagerModules.default` is `home/kanshi.nix`. There are no
`packages`, `lib` or `homeManagerModules.{monitors,layouts,roles}` outputs.

The option modules take no `pkgs` argument and contain no plane-specific configuration, so the
same files evaluate unchanged under NixOS and system-manager; they are exported on those two
planes only.

## Modules

| Module | Classes | Namespace |
|---|---|---|
| `modules/monitors.nix` | `nixosModules.monitors`, `systemManagerModules.monitors` | `nixdisplay.monitors` |
| `modules/layouts.nix` | `nixosModules.layouts`, `systemManagerModules.layouts` | `nixdisplay.layouts` |
| `modules/roles.nix` | `nixosModules.roles`, `systemManagerModules.roles` | `nixdisplay.roles` |
| `home/kanshi.nix` | `homeManagerModules.kanshi` | `nixdisplay.dynamicOutputs` |

`monitors` is fleet-wide identity: a panel is declared once and follows the panel between hosts.
`layouts` is per-host arrangement: which panels a desk expects and where they sit. `roles` assigns
special functions to connectors. `dynamicOutputs` generates kanshi profiles from the layouts.

## Options

All paths below are taken from the option declarations in the `.nix` sources.

### `nixdisplay.monitors` (`modules/monitors.nix`)

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixdisplay.monitors` | attribute set of submodules | `{ }` | Fleet-wide monitor registry, keyed by a slug a layout refers to. |
| `nixdisplay.monitors.<name>.make` | string | required | Vendor name as the compositors report it (the expanded PNP name, not the three-letter id). |
| `nixdisplay.monitors.<name>.model` | string | required | Model string from the EDID display-name descriptor. |
| `nixdisplay.monitors.<name>.serial` | null or string | `null` | Serial string from the EDID 0xFF descriptor, or `null` when absent. |
| `nixdisplay.monitors.<name>.identifier` | string, read-only | derived | `"<make> <model> <serial>"`, with `Unknown` substituted for a missing field. |
| `nixdisplay.monitors.<name>.aliases` | list of submodules | `[ ]` | Per-input EDID variants of the same panel. |
| `nixdisplay.monitors.<name>.nativeMode` | null or string | `null` | The panel's preferred mode as `WIDTHxHEIGHT@REFRESH`. |
| `nixdisplay.monitors.<name>.physicalSize` | null or submodule | `null` | The panel's physical active area. |
| `nixdisplay.monitors.<name>.physicalSize.widthMm` | positive integer | required within `physicalSize` | Active image width in millimetres. |
| `nixdisplay.monitors.<name>.physicalSize.heightMm` | positive integer | required within `physicalSize` | Active image height in millimetres. |
| `nixdisplay.monitors.<name>.notes` | string | `""` | Free-text note for a human reader; never branched on by any module. |
| `nixdisplay.monitors.<name>.identifiable` | boolean, read-only | derived | `false` when the panel has no stable serial identity. |

Each entry under `aliases` exposes the same identity fields:

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixdisplay.monitors.<name>.aliases.*.make` | string | required | Vendor name of the alias EDID. |
| `nixdisplay.monitors.<name>.aliases.*.model` | string | required | Model string of the alias EDID. |
| `nixdisplay.monitors.<name>.aliases.*.serial` | null or string | `null` | Serial of the alias EDID, or `null`. |
| `nixdisplay.monitors.<name>.aliases.*.identifier` | string, read-only | derived | The alias's own `"<make> <model> <serial>"` string. |

`identifier` and `identifiable` are defined as read-only configurations, so a consumer that tries
to set either one fails evaluation.

Assertions:

- No two declarations, counting aliases, may resolve to the same `identifier`; a collision names
  every colliding path.
- A layout output that addresses a monitor by identity while that monitor's `identifiable` is
  `false` is rejected.

`identifiable` is `false` when `serial` is `null`, or when the serial matches `0x` followed by
exactly eight hexadecimal digits (the rendering of EDID's numeric serial field). Such a panel must
be addressed by connector instead.

### `nixdisplay.layouts` (`modules/layouts.nix`)

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixdisplay.layouts` | attribute set of submodules | `{ }` | Named output arrangements. |
| `nixdisplay.layouts.<name>.description` | string | required | A sentence describing the situation the layout is for. |
| `nixdisplay.layouts.<name>.outputs` | list of submodules | `[ ]` | The outputs this layout arranges. |
| `nixdisplay.layouts.<name>.outputs.*.monitor` | null or string | `null` | A slug into `nixdisplay.monitors`. |
| `nixdisplay.layouts.<name>.outputs.*.connector` | null or string | `null` | A connector name on the host (`eDP-1`, `DP-2`, `DVI-I-1`, …). |
| `nixdisplay.layouts.<name>.outputs.*.match` | `"identity"` or `"connector"` | `"identity"` | Which matcher the compositor should emit for this output. |
| `nixdisplay.layouts.<name>.outputs.*.enable` | boolean | `true` | Whether the output is on; `false` renders it off. |
| `nixdisplay.layouts.<name>.outputs.*.mode` | null or string | `null` | `WIDTHxHEIGHT@REFRESH`, or `null` to use the panel's preferred mode. |
| `nixdisplay.layouts.<name>.outputs.*.modeline` | null or string | `null` | A raw modeline including sync-polarity flags. |
| `nixdisplay.layouts.<name>.outputs.*.scale` | null or positive number | `null` | Logical-pixel scale factor. |
| `nixdisplay.layouts.<name>.outputs.*.position` | null or submodule | `null` | Top-left corner in logical pixels. |
| `nixdisplay.layouts.<name>.outputs.*.position.x` | integer | required within `position` | Logical-pixel X of the top-left corner. |
| `nixdisplay.layouts.<name>.outputs.*.position.y` | integer | required within `position` | Logical-pixel Y of the top-left corner. |
| `nixdisplay.layouts.<name>.outputs.*.transform` | enum of `normal`, `90`, `180`, `270`, `flipped`, `flipped-90`, `flipped-180`, `flipped-270` | `"normal"` | Counter-clockwise rotation, matching the `wl_output` transform vocabulary. |

Assertions:

- Exactly one of `monitor` and `connector` is set on each output.
- `match = "identity"` requires a `monitor`; `match = "connector"` requires a `connector`.
- A `monitor` slug must be declared when the registry is composed.
- Positioning is all-or-nothing across a layout's enabled outputs.
- No two enabled, positioned outputs may have overlapping logical rectangles. A rectangle is the
  mode or modeline size divided by `scale`, with width and height exchanged by a `90` or `270`
  transform; touching edges are adjacent, not overlapping.

Warning:

- An enabled, positioned output whose logical size cannot be computed (no `mode`, no `modeline`,
  and no registry `nativeMode`) is reported; the compositor will still use the preferred mode, but
  the overlap check cannot include it.

### `nixdisplay.roles` (`modules/roles.nix`)

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixdisplay.roles.kioskOutputs` | list of strings | `[ ]` | Connector names that are always-on kiosk outputs and never locked. |

An output is named here by connector, not by EDID identity or layout slug.

### `nixdisplay.dynamicOutputs` (`home/kanshi.nix`)

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixdisplay.dynamicOutputs.enable` | boolean | `false` | Generate kanshi profiles from `nixdisplay.layouts` and run kanshi. |
| `nixdisplay.dynamicOutputs.profiles` | list of strings | `[ ]` | Names of `nixdisplay.layouts` entries to emit as kanshi profiles. |
| `nixdisplay.dynamicOutputs.tolerateUnknownOutputs` | boolean | `false` | Append `...output *` to every profile, absorbing unlisted connected outputs. |

When enabled, the module writes `~/.config/kanshi/config` and declares
`systemd.user.services.kanshi` as a `graphical-session.target` user service with
`ExecStart = "kanshi"`. It does not install kanshi; the binary must be provided by the platform.

Assertions when enabled:

- `profiles` must be non-empty.
- A profile may not address by identity a monitor that declares `aliases`; kanshi requires every
  listed output to be connected, so naming both an identifier and an alias can never match.

kanshi selects a profile only when the connected outputs are exactly the set the profile names,
unless `tolerateUnknownOutputs` absorbs the unlisted ones. A host that enables `dynamicOutputs`
must leave the compositor's own output or layout
configuration unset, because kanshi and the compositor both write output state and the last
writer wins.

## Minimal usage

```nix
{
  inputs.nixdisplay.url = "github:corbet-nix/nixdisplay-corbet-ch";
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

  outputs = { self, nixpkgs, nixdisplay, ... }: {
    nixosConfigurations.host-a = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        nixdisplay.nixosModules.default
        {
          nixdisplay.monitors.desk-panel = {
            make = "Example Inc.";
            model = "EX-1000";
            serial = "0000001";
            nativeMode = "3840x2160@60";
            physicalSize = { widthMm = 941; heightMm = 529; };
          };

          nixdisplay.layouts.docked = {
            description = "Docked at the desk: one 4K panel, laptop panel off.";
            outputs = [
              { monitor = "desk-panel"; mode = "3840x2160@60"; position = { x = 0; y = 0; }; }
              { connector = "eDP-1"; match = "connector"; enable = false; }
            ];
          };

          nixdisplay.roles.kioskOutputs = [ "DP-3" ];
        }
      ];
    };
  };
}
```

For the dynamic-output case, add the home-manager module and name the layouts to emit as
profiles:

```nix
{
  imports = [ inputs.nixdisplay.homeManagerModules.kanshi ];

  nixdisplay.dynamicOutputs = {
    enable = true;
    profiles = [ "docked" "undocked" ];
  };
}
```

## Checks and tests

The flake defines two evaluation checks for every declared system (`x86_64-linux`,
`aarch64-linux`):

| Check | What it verifies |
|---|---|
| `checks.<system>.monitor-identity` | The derived identity string (`make`, `model`, `serial` joined by single spaces, `Unknown` for a missing field), the `identifiable` derivation including the `0x` + eight-hex-digit case, the duplicate-identity assertion across monitors and aliases, and the layout cross-check that rejects an unidentifiable monitor addressed by identity. |
| `checks.<system>.layout-geometry` | The logical rectangle after scale and transform, the strict overlap test, the all-or-nothing positioning rule, selector and matcher agreement, unknown slugs, `nativeMode` fallback, modeline geometry, and type-level rejection of a non-positive scale or an unknown transform. |

Both checks evaluate the real modules through `lib.evalModules` with a two-option host stub
(`assertions`, `warnings`) defined in `checks/support.nix`. Each check is a derivation: it
evaluates to `pkgs.emptyFile` when every case passes and throws with the failed case names
otherwise. A failed check therefore produces no store path.

`nix flake check` validates that the `*Modules` outputs are modules and builds the `checks.*`
derivations; it does not evaluate the option modules itself, and it does not evaluate
`homeManagerModules`. The kanshi module is not covered by a check.

Continuous integration is described by `.ci/ccid.toml` and run by `.ci/run-cached.sh`:

- The `verify` job runs on `linux` for pushes to `main`, pull requests and manual dispatch, with
  the check selections `native` and `list`.
- The `heavy` job runs on `linux` on manual dispatch only, with the check selection
  `all-systems`.
- `run-cached.sh` accepts the selections `native,eval,list`, `native,list` or `all-systems` and
  invokes the cached runner once per selection.
- `.forgejo/workflows/ci.yml` and `.forgejo/workflows/heavy.yml` are the Forgejo Actions adapters
  for those jobs.

## Status

The repository provides the three option modules and the kanshi home-manager module described
above, with the two evaluation checks. There are no compatibility aliases for the previous
`nixdesktop.{monitors,layouts,dynamicOutputs}` namespace; a consumer migrating from the copy in
`nixdesktop` renames every reference to `nixdisplay.*`.

[nixdesktop]: https://github.com/corbet-nix/nixdesktop-corbet-ch
[nixscroll]: https://github.com/corbet-nix/nixscroll-corbet-ch
[nixniri]: https://github.com/corbet-nix/nixciri-corbet-ch

## Licence

Outbound licence is `MIT OR Apache-2.0`. See `LICENSE-MIT` and `LICENSE-APACHE`; every source file carries `SPDX-License-Identifier: MIT OR Apache-2.0`.
