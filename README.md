# MTG Unlocked scanner data

This public, data-only repository hosts offline scanner catalog packs and the artwork fingerprint index used by MTG Unlocked. The application source remains in a separate private repository.

The catalog packs are filtered from Scryfall's public `default_cards` bulk data and include paper printings. Card data and images are provided by Scryfall; this repository is not produced by or endorsed by Scryfall.

## Files

- `assets/scanner-packs/20261130/`: incremental compressed JSONL card-printing packs and their manifest.
- `assets/scanner-art-index-20261125.bin`: compressed-size-independent artwork fingerprint index used at every scanner level.

The app downloads the selected rarity packs to device-only storage. It does not include these files in device backups.
