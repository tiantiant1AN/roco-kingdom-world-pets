# Roco Kingdom World Pets

Codex-compatible desktop pet packages inspired by pets from Roco Kingdom World.

## Pets

- [Dimo](dimo/) - A Codex desktop pet inspired by Dimo.

## Usage

Copy a pet folder into your Codex pets directory:

```powershell
Copy-Item -Recurse -Force .\dimo "$env:USERPROFILE\.codex\pets\dimo"
```

Then select the custom pet in Codex.

## Package Format

Each pet folder contains:

- `pet.json`
- `spritesheet.webp`

The spritesheet uses the Codex pet atlas layout: `1536x1872`, `192x208` cells, transparent background.

## Notice

This is a fan-made desktop pet package. Roco Kingdom and Dimo belong to their respective rights holders.
