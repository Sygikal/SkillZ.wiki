# Defining the Skill
- In a datapack with your own namespace and add the `skill` directory.
- In the `skill` directory add a json file and named after the skill you want (eg `foraging.json`)
(Whatever you name the file will be the id of the skill)
 ```
  {
    "maxlevel": 20,
    "index": 0,
    "attributes": [
      {
        "id": 0,
        "type": "generic.max_health",
        "base": 8,
        "set_base_value": true,
        "operation": "ADDITION",
        "value": 1
      }
    ],
    "bonus": [
      {
        "level": 10,
        "key": "healthRegen"
      }
    ]
  }
```
- `maxlevel` is the skills max level
- `index` (optional) custom order in the Skill Screen, by default all skills are index 999
- `attributes` is an array of attributes to award the player
   - `id` is the position of the attribute on the attribute list in the skills menu (optional)
   - `type` is the attribute id
   - `base` is the base value of the attribute (what it will start out as when you have no points)
   - `set_base_value` whether or not the base value will be used
   - `operation` how the attribute is calculated per level
     - `ADDITION`: add constant per level
     - `MULTIPLY_BASE`: adds a multiplicative of the base value
     - `MULTIPLY_TOTAL`: adds a multiplicative of whatever the current value is (you should probably never use this)
   - `value` the value to add or multiply by
- `bonus` bonus id that should be unlocked at a certain level


# Setting an Icon
- Icons must be 16x16 pixels
- Must have the same file name as their id
- Placed at `skillz/textures/gui/sprites/[ID].png`