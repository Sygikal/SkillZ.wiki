- In a datapack with your own namespace and add the `restriction` directory.
- In the `restriction` directory add a json file and add your restrictions (eg `customrestrictions.json`).
 ```
{
"customskill1_8": {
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
  }
}
```
- name of the object is not to important, but it should help you identify it
- `replace` is whether or not this restriction should replace another of the same name
- `skills` is the skills you want this restriction to become available at (there can be multiple)
- `blocks` restricts block placing & interacting
- `crafting` restricts item & block crafting
- `entities` restricts spawning & usage
- `items` restricted item usage
- `mining` restricts block mining