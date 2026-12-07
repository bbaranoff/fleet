# fleet

More phones on the network.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

## Install

The package `osmo-banc-fleet` puts this tree, as it is, into **`/opt/GSM/fleet`** (the name of the module, as every
module of the bench: `/opt/GSM/operator`, `/opt/GSM/pbx`, ...).

```sh
sudo apt install -y dpkg-dev debhelper
make deb                       # dist/osmo-banc-fleet_*.deb
sudo apt install ./dist/osmo-banc-fleet_*.deb
```

From the [build](https://github.com/bbaranoff/build) module, for all the modules at once: `modules-install deb` (ready-made
packages) or `modules-install source` (clones each module and builds its package here, as the PPA would).

## State

**First step of the split: the files, as they are, and their package.** Copied unchanged from osmo-operator at
commit `ac030f6` (2026-12-04), at the same paths under the module. **Nothing is rewired yet**: the scripts still
expect the osmo-operator tree (`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`); the package only declares
`bash` as dependencies. osmo-operator itself is untouched and remains the reference until the
module runs from `/opt/GSM/fleet` and is in `osmo-operator-full`.

To do: paths and dependencies on the other modules, real `Depends`, commands in `/usr/bin`, the PPA.

## Files (10)

| file | in osmo-operator |
|---|---|
| `LICENSE` | same path |
| `README.md` | same path |
| `add_ms.sh` | same path |
| `instances/instance.env.example` | same path |
| `operateur/cfgs/mobile_group1.cfg` | same path |
| `scripts/ms-flotte.sh` | same path |
| `start_ms.sh` | same path |
| `startup_scripts/13-flotte.sh` | same path |
| `tools/osmo-firmware-seul.sh` | same path |
| `tools/osmo-ms-ajouter.sh` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
