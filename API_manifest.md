# Manifest files

Example of a manifest file:
```json
{
  "name":"The name of the level",
  "descriptions":["A short description for your level."],
  "entry_point":"level.lua",
  "rank_thresholds_1p":{"bronze":1000, "silver":2000, "gold":3000}
}
```

Manifests are written in JSON. You don't have to bother with learning JSON, you can get away with just replacing the various values with your own.

## Manifest fields
* `name` is the name of the level. Keep it short (30 char max).
* `descriptions` is an array of strings! You can put multiple descriptions, but for now only the first string is displayed anywhere.
* `entry_point` contains the path to the main entry point of the level.
  **Currently it has to be "level.lua"**.
* `rank_thresholds_1p` contains the requirements for the players to unlock bronze, silver, and gold stars.