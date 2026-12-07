# 4g

The 4G side of the bench and CSFB: srsRAN_4G + Open5GS.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: srsRAN_4G + Open5GS.

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/4g`), `make deb`, the PPA.

## Files (36)

| file | from osmo-operator |
|---|---|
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
| `data/desktop/osmo-lte.desktop` | same path |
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
