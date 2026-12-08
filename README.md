# Aura TESLA Opt. V5

Static website, inspectable hardware bill of materials, exploded geometry views, and open-access technical report for the **Aura TESLA Opt. V5** wall-mounted energy hub.

![Aura TESLA Opt. V5 Website](assets/screenshots/home.png)

## Hardware Overview

The conceptual hardware design combines:
- Fanless mini-PC controller
- Three-phase energy meter
- Four relay modules
- Eight-port Ethernet switch
- 24V battery backup

*(Note: renderings are conceptual; no measured energy savings or completed certification evidence is claimed.)*

![Exploded BOM](WEB/aura-tesla-exploded-bom.png)

## Open-Access Preprint

- **Zenodo DOI:** `10.5281/zenodo.22724962` (concept DOI: `10.5281/zenodo.22724961`)
- **License:** CC BY 4.0
- Includes English and Serbian technical reports and abstracts in `WEB/`.

## Local Preview

```bash
python3 -m http.server 8080 --directory WEB
```

Open `http://localhost:8080` in your browser.
