- In a datapack with your own namespace and add the `restriction` directory.
- In the `restriction` directory add a json array file and add your restrictions (eg `customrestrictions.json`).
 ```
[
  {
    "replace": false,
    "skills": {
      "customskill1": 8
    },
    "blocks": [],
    "crafting": [],
    "entities": [],
    "items": [
      "minecraft:brush"
    ],
    "mining": []
  },
  {
    "replace": false,
    "skills": {
      "foraging": 1
    },
    "blocks": [
       "minecraft:sweet_berry_bush"
    ],
    "crafting": [],
    "entities": [],
    "items": [],
    "mining": []
  }
]
```
- `replace` is whether or not this restriction should replace another that has the same restrictables (item,block,enchantment,etc)
- `skills` is the skills you want this restriction to become available at (there can be multiple)
- `blocks` restricts block placing & interacting
- `crafting` restricts item & block crafting
- `entities` restricts spawning & usage
- `items` restricted item usage
- `mining` restricts block mining