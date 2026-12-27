# NAS Bays for TrueNAS

[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5?logo=homeassistantcommunitystore&logoColor=white)](https://hacs.xyz/) [![Validate](https://github.com/spikey1965/ha-nas-bays/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/spikey1965/ha-nas-bays/actions/workflows/validate.yml) [![Hassfest](https://github.com/spikey1965/ha-nas-bays/actions/workflows/hassfest.yml/badge.svg?branch=main)](https://github.com/spikey1965/ha-nas-bays/actions/workflows/hassfest.yml) [![Release](https://img.shields.io/github/v/release/spikey1965/ha-nas-bays)](https://github.com/spikey1965/ha-nas-bays/releases/latest) [![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/bobgreggr)

A simple Home Assistant card for your TrueNAS server: your drives across the top, then CPU, memory, network and your pools, on one screen. It only reads from the NAS, so nothing on the card can change anything.

[Step-by-step guide and live demo](https://mymediabuild.uk/home-assistant-truenas-card/) · [Buy me a coffee](https://buymeacoffee.com/bobgreggr)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=spikey1965&repository=ha-nas-bays&category=integration)

![The NAS Bays card with 12 drive bays, CPU, memory, network, VPN, backups and two pools](images/card.png)

> **Beta (0.4.5).** It runs every day on my own server with TrueNAS 27 RC.1 and Home Assistant 2026.10. It needs TrueNAS 25.10 or newer. 25.10 has been confirmed by a user (the snapshot count isn't available there); I haven't tried the versions in between. If you do, please [open an issue](https://github.com/spikey1965/ha-nas-bays/issues) with what works and what doesn't.

## What it does

- **Drives:** up to 12 bays across the top with health, temperature, size and the end of the serial. Tap one for its details.
- **CPU, memory and network:** current figures with simple bars.
- **Pools:** status, how full, free space and the last scrub. It warns when a pool fills up or a scrub is overdue.
- **Backups:** the last snapshot, and whether replication, cloud or rsync tasks are set up and working. The line only appears if you have backup tasks.
- **8 languages:** English, Deutsch, Français, Italiano, Español, Nederlands, Polski and Português. It follows Home Assistant's language, or you can pick one.
- **VPN (optional):** one line saying whether your VPN is connected.

## Install

### 1. Make a read-only account on TrueNAS

1. **Credentials → Users → Add.** Give it a name such as `ha-monitor`, and the **Readonly Admin** role.
2. Add an **API key** for that user and copy it. TrueNAS only shows it once.

Please don't use your admin account. With a read-only account, nothing in Home Assistant can change your NAS.

### 2. Install the integration

**HACS (recommended):** NAS Bays is in the default HACS list. Open HACS, search for **NAS Bays for TrueNAS**, download it and restart Home Assistant.

Or click the button, which opens it in HACS for you:

[![Open your Home Assistant instance and open this repository in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=spikey1965&repository=ha-nas-bays&category=integration)

If your HACS doesn't find it yet, add it by link: three-dot menu → **Custom repositories**, paste `https://github.com/spikey1965/ha-nas-bays` and choose the type **Integration**.

**By hand:** copy `custom_components/nas_bays` to your `config/custom_components` folder and restart Home Assistant.

### 3. Connect it

**Settings → Devices & services → Add integration → NAS Bays for TrueNAS.** Enter the NAS's address, its HTTPS port and the API key.

- It only connects over HTTPS, because TrueNAS revokes API keys that are sent over plain HTTP.
- If you use TrueNAS's default self-signed certificate, untick the certificate check.

### 4. Add the card

The card is only available once step 3 is done. **Refresh the page first** (in the phone app, close it fully and open it again). A page that was open before you connected the NAS doesn't know about the card yet, and shows "Custom element doesn't exist".

**Edit dashboard → Add card → NAS Bays**, or use this YAML. The integration provides the card, so there's nothing else to install.

```yaml
type: custom:nas-bays-card
```

## Settings

Everything in the card's visual editor can also be set in YAML.

| Option | Default | What it does |
| --- | --- | --- |
| `mode` | `full` | `compact` gives a small summary card |
| `theme` | `auto` | `light` for dark text, `dark` for white text |
| `language` | Home Assistant's | `en`, `de`, `fr`, `it`, `es`, `nl`, `pl` or `pt` |
| `name` | NAS's hostname | The title on the card |
| `entry` | first NAS by name | Which NAS to show, if you have more than one (see below) |
| `bays` | `12` | How many bays to show |
| `slots` | automatic | Drive serials in bay order, using `null` for an empty bay |
| `hide` | none | Any of `cpu`, `memory`, `network`, `vpn`, `backups`, `storage` |
| `max_width` | `1100` | Widest the card gets, in pixels. `0` fills the space |
| `fill` | `false` | Stretch the card to the bottom of the screen, for wall tablets. Not on phones |
| `fill_bottom` | `16` | Gap in pixels to leave below the card when `fill` is on |
| `pool_names` | none | Shorter names for the drive bays, such as `{ my-long-pool: data }` |
| `text_size` | normal | Text size in the drive bays: `large` or `xlarge` |
| `temp_unit` | Home Assistant's | Show temperatures in `C` or `F`. Only changes what the card shows |
| `temp_warn` | `50` | Drive temperature shown in amber, in °C. A number of 90 or more is read as °F, such as `122` |
| `scrub_warn_days` | `45` | Days since the last scrub before it's marked overdue |
| `snapshot_warn_hours` | `48` | Hours since the last snapshot before Backups warns |
| `warn_no_replication` | `false` | Warn when there's no replication, cloud or rsync task. This also keeps the Backups line showing when nothing is set up |
| `vpn_entity` | none | A sensor for the VPN line (see below) |
| `vpn_label` | none | The text on the VPN line, such as `Surfshark OpenVPN` |
| `background` | theme | A card background colour |

TrueNAS can't tell which physical bay a drive is in, so drives fill the bays in order. To match your case, pick the drive for each bay in the card's editor, using the serial on its label. **Always check the serial on the drive before you pull it.**

## More than one NAS

Add each NAS to the integration, then make one card per NAS. The card's editor shows **Which NAS** when there are two or more.

In YAML, set `entry` to any of that NAS's sensors, such as its Health sensor, or to the `nas_bays_entry` attribute shown on them (Developer Tools → States):

```yaml
type: custom:nas-bays-card
entry: sensor.my_nas_health
```

## Optional: VPN line

The line can read any Home Assistant sensor. It counts as connected when the sensor's state is `connected` or `on`.

If you use [Gluetun](https://github.com/qdm12/gluetun), the [helper script](extras/nas_bays_vpn_status.py) sends its status to Home Assistant, and the provider, VPN type and country come from your Gluetun settings. Run it every minute from cron on the machine that runs Gluetun:

```sh
python3 nas_bays_vpn_status.py --ha-url http://HOME-ASSISTANT:8123 --token-file /path/to/token
```

Then set `vpn_entity: sensor.nas_vpn` on the card. The token file holds a Home Assistant long-lived access token. If the script stops running, the card shows "No data" after 5 minutes.

"Connected" means Gluetun's own health check is passing. It isn't a separate test from outside your network.

## Want a bigger card?

This card stays simple on purpose. **NAS Bays Full** is the bigger design, with taller drive bays, a CPU gauge with a bar for each thread, a memory chart, an hour of network traffic and an optional VPN panel. It's a free download, like everything on the site: see the [guide page](https://mymediabuild.uk/home-assistant-truenas-card/#nas-bays-full).

## Good to know

- Figures update every 30 seconds, so it isn't live to the second.
- Network speeds add up all ports that have a link.
- The translations are machine-made, and messages from TrueNAS itself stay in English. If you spot a wrong word, please [open an issue](https://github.com/spikey1965/ha-nas-bays/issues).

Guide: [mymediabuild.uk](https://mymediabuild.uk/home-assistant-truenas-card/) · [Report a problem](https://github.com/spikey1965/ha-nas-bays/issues) · [Buy me a coffee](https://buymeacoffee.com/bobgreggr)

## Licence

GPL-3.0-or-later, see [LICENSE](LICENSE). Copyright (C) 2026 My Media Build. Up to and including v0.4.6 it was released under the MIT licence. TrueNAS is a trademark of its owner. This project isn't connected to or endorsed by iXsystems.
