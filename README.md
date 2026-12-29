# MEDIA Studio Repository — Kodi 22 ("Piers")

Official self-hosted Kodi 22 ("Piers") add-on repository for **MEDIA Studio** (`skin.mediastudio`).

## Installation in Kodi 22
1. Open **Settings → File Manager → Add source** and add:
   `https://bubiweb75.github.io/repository.mediastudio/`
2. Enable **Unknown sources** in **Settings → System → Add-ons**.
3. Open **Add-ons → Install from zip file** → install `repository.mediastudio-1.0.0.zip`.
4. Open **Install from repository → MEDIA Studio Repository → Look and feel → Skin → MEDIA Studio → Install**.

## Repository Structure
- `repository.mediastudio/` — repository add-on manifest and artwork (`icon.png` 512×512, `fanart.jpg` 1920×1080)
- `repo/piers/addons.xml` & `addons.xml.md5` — Kodi 22 index and MD5 checksum
- `repo/piers/skin.mediastudio/` — signed-checksum release ZIPs (`skin.mediastudio-<version>.zip`)
- `repo/piers/repository.mediastudio/` — repository installer ZIP
- `.github/workflows/update-repo.yml` — automated `addons.xml` / MD5 regeneration and GitHub Pages deployment

## Safety Guarantee
Updates distributed through this repository replace only `addons/skin.mediastudio/` and never overwrite user customizations stored in `userdata/addon_data/skin.mediastudio/settings.xml`.

Source code: https://github.com/bubiweb75/skin.mediastudio
