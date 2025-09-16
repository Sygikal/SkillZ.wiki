Populators are a way to auto-generate restrictions for skills based on specified item logic.

To get started add the `populator` directory to a datapack.
In this directory create a json file (eg `custom_armor_populator.json`).
```
{
  "populator": {
    "type": "skillz:armor_material",
    "whitelist": [],
    "blacklist": [],
    "item_blacklist": []
  },
  "skills": [
    {
      "skill": "defense",
      "base": 0,
      "multiply": 2
    }
  ]
}
```
- `populator` object that holds the populator data (specifics below)
- `skills` object array for skill info:
   - `skill` the skill key
   - `base` base value for the skill (everything will be added on top of this)
   - `multiply` (default 1) number to multiply the added value by
   - `divide` (default 1) number to divide the added value by
   - `max` (defaults to skills max value) highest number the populator can reach

# Populators
