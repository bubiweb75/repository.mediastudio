# MEDIA Studio Repository — Kodi 22 ("Piers")

Official self-hosted Kodi 22 ("Piers") add-on repositories for **MEDIA Studio** (`skin.mediastudio`), with **strict channel isolation** between Stable and Public Beta.

## Stable Channel (`repository.mediastudio`)
- **File Manager source URL:** `https://bubiweb75.github.io/repository.mediastudio/`
- **Installer ZIP:** `repository.mediastudio-1.0.0.zip`
- **Index:** `repo/piers/addons.xml` (`repo/piers/addons.xml.md5`)
- Receives **Stable releases only** (`v1.0.0`, etc.). Never receives beta/prerelease builds.

## Beta Channel (`repository.mediastudio.beta`)
- **File Manager source URL:** `https://bubiweb75.github.io/repository.mediastudio/beta/`
- **Installer ZIP:** `repository.mediastudio.beta-1.0.0.zip`
- **Index:** `beta/piers/addons.xml` (`beta/piers/addons.xml.md5`)
- Receives **Public Beta prereleases** (currently `1.1.0~beta11`) with automatic updates directly inside Kodi 22.

## Installation in Kodi 22 (Android TV / Desktop)
1. Open **Settings → File Manager → Add source** and enter the URL of the channel you want:
   - Stable: `https://bubiweb75.github.io/repository.mediastudio/`
   - Beta: `https://bubiweb75.github.io/repository.mediastudio/beta/`
2. Enable **Unknown sources** in **Settings → System → Add-ons**.
3. Open **Add-ons → Install from zip file** → select your source → install:
   - `repository.mediastudio-1.0.0.zip` (Stable), or
   - `repository.mediastudio.beta-1.0.0.zip` (Beta).
4. Open **Install from repository → MEDIA Studio Repository** (or **MEDIA Studio Beta Repository**) → **Look and feel → Skin → MEDIA Studio → Install**.

## Switching Between Stable and Beta
Both repositories can coexist safely. In Kodi 22, open **Add-ons → My add-ons → Look and feel → Skin → MEDIA Studio → Versions** to switch between `MEDIA Studio Repository` (Stable) and `MEDIA Studio Beta Repository` (Beta). Kodi binds automatic updates to the selected origin repository.

## Safety Guarantee
Updates distributed through either repository replace only `addons/skin.mediastudio/` and never overwrite user customizations stored in `userdata/addon_data/skin.mediastudio/settings.xml`.

Source code: https://github.com/bubiweb75/skin.mediastudio
