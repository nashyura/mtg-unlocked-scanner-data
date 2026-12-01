# MTG Unlocked scanner data

This public, data-only repository hosts offline scanner catalog packs and compact on-device printing fingerprints used by MTG Unlocked. The application source remains in a separate private repository.

The catalog packs are filtered from Scryfall's public `default_cards` bulk data and include paper printings. Card data and images are provided by Scryfall; this repository is not produced by or endorsed by Scryfall.

## Files

- `assets/scanner-packs/20261130/`: incremental compressed JSONL card-printing packs and their manifest.
- `assets/scanner-printings/20261130/`: one compact visual fingerprint index per rarity pack. Each card image is represented by fingerprints from the whole card, title band, artwork, and collector footer so the app can compare scans against downloaded printings locally.
- `assets/scanner-art-index-20261125.bin`: legacy artwork-only index; current app versions use the per-printing indexes instead.

The app downloads the selected rarity packs and their matching visual indexes to device-only storage. It does not include these files in device backups. The fingerprints are derived from Scryfall's public card thumbnails; this repository does not distribute the card images themselves.
