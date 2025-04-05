- Create a datapack with your own namespace and add a `skills` & `restrictions` directory.
- In the `skills` directory add a json file with your skill.
 ```
"constitution": {
    "replace": false,
    "id": 0,
    "key": "constitution",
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
  }
```