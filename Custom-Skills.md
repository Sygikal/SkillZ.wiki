- In a datapack with your own namespace and add the `skills` directory.
- In the `skills` directory add a json file and add your skills (eg `customskills.json`).
 ```
{
"customskill1": {
    "replace": false,
    "id": 12,
    "key": "customskill1",
    "level": 20,
    "attributes": [
      {
        "id": 0,
        "type": "generic.max_health",
        "base": 8,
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
  },
"customskill2": {
    "replace": false,
    "id": 13,
    "key": "customskill2",
    "level": 20,
    "attributes": [
    ],
    "bonus": [
    ]
  }
}
```
- The `id` is not too important unless you have the `replace` field set to true, in which case it will replace another skills with that same id
- `level` is the skills max level
- 'key' is what is used to translate the skills
- `attributes` is an array of attributes to award the player
   - `id` is the position of the attribute on the attribute list in the skills menu (optional)
   - `type` is the attribute id
   - `base` is the base value of the attribute (what it will start out as when you have no points)
   - `operation` how the attribute is calculated per level
     - `ADDITION`: add constant per level
     - `MULTIPLY_BASE`: adds a multiplicative of the base value
     - `MULTIPLY_TOTAL`: adds a multiplicative of whatever the current value is (you should probably never use this)
   - `value` the value to add or multiply by
- `bonus` bonus id that should be unlocked at a certain level