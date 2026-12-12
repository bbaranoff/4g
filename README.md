# 4g

The 4G side of the bench and CSFB: srsRAN_4G + Open5GS.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: srsRAN_4G + Open5GS.

## Install

The package `osmo-banc-4g` puts this tree, as it is, into **`/opt/GSM/4g`** (the name of the module, as every
module of the bench: `/opt/GSM/operator`, `/opt/GSM/pbx`, ...).

```sh
sudo apt install -y dpkg-dev debhelper
make deb                       # dist/osmo-banc-4g_*.deb
sudo apt install ./dist/osmo-banc-4g_*.deb
```

From the [build](https://github.com/bbaranoff/build) module, for all the modules at once: `modules-install deb` (ready-made
packages) or `modules-install source` (clones each module and builds its package here, as the PPA would).

## The launcher

The package also installs **`/usr/share/applications/osmo-lte.desktop`** (« 4G du banc », a click starts or stops the
4G) and its icon **`/usr/share/icons/hicolor/scalable/apps/osmo-lte.svg`**, as osmo-operator's ISO had them in the dock.
Every `Exec` runs commands of `/usr/bin`: `osmo-gtk-run` (package `osmo-gtk`, the bench window), `osmo-lte` and `osmo-epc`
(this module's `tools/`, packages `operator-tool-osmo-lte`, `operator-tool-osmo-epc`). They are `Recommends` (a
`Depends` would be circular); `TryExec=osmo-gtk-run` hides the entry when the window is not installed.

## State

**First step of the split: the files, as they are, and their package.** Copied unchanged from osmo-operator at
commit `ac030f6` (2026-12-04), at the same paths under the module. **Nothing is rewired yet**: the scripts still
expect the osmo-operator tree (`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`); the package only declares
`bash` as dependencies. osmo-operator itself is untouched and remains the reference until the
module runs from `/opt/GSM/4g` and is in `osmo-operator-full`.

To do: paths and dependencies on the other modules, real `Depends`, commands in `/usr/bin`, the PPA.

## Files (38)

| file | in osmo-operator |
|---|---|
| `LICENSE` | same path |
| `README.md` | same path |
| `configs/open5gs/dump/open5gs/accounts.bson` | same path |
| `configs/open5gs/dump/open5gs/accounts.metadata.json` | same path |
| `configs/open5gs/dump/open5gs/prelude.json` | same path |
| `configs/open5gs/dump/open5gs/sessions.bson` | same path |
| `configs/open5gs/dump/open5gs/sessions.metadata.json` | same path |
| `configs/open5gs/dump/open5gs/subscribers.bson` | same path |
| `configs/open5gs/dump/open5gs/subscribers.metadata.json` | same path |
| `configs/open5gs/freeDiameter/hss.conf` | same path |
| `configs/open5gs/freeDiameter/mme.conf` | same path |
| `configs/open5gs/freeDiameter/pcrf.conf` | same path |
| `configs/open5gs/freeDiameter/smf.conf` | same path |
| `configs/open5gs/hss.yaml` | same path |
| `configs/open5gs/mme.yaml` | same path |
| `configs/open5gs/nrf.yaml` | same path |
| `configs/open5gs/pcrf.yaml` | same path |
| `configs/open5gs/sgwc.yaml` | same path |
| `configs/open5gs/sgwu.yaml` | same path |
| `configs/open5gs/smf.yaml` | same path |
| `configs/open5gs/subscribers.json` | same path |
| `configs/open5gs/upf.yaml` | same path |
| `configs/osmo-upf.cfg` | same path |
| `configs/srsran/enb.conf` | same path |
| `configs/srsran/rb.conf` | same path |
| `configs/srsran/rr.conf` | same path |
| `configs/srsran/sib.conf` | same path |
| `configs/srsran/ue.conf` | same path |
| `configs/srsran/user_db.csv` | same path |
| `data/desktop/osmo-lte.desktop` | same path; runs the commands of `/usr/bin` (osmo-gtk-run, osmo-lte, osmo-epc) |
| `data/osmo-lte.svg` | same path |
| `doc/README-lte.md` | same path |
| `packaging/snapshot-lte-debs.sh` | same path |
| `services/open5gs-webui.service` | same path |
| `services/osmo-lte.service` | same path |
| `tools/osmo-epc.sh` | same path |
| `tools/osmo-lte-install.sh` | same path |
| `tools/osmo-lte.sh` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
