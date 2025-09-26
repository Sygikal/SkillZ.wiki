# Skills
- `maxlevel` -> `max_level` default is 20 and this can now also be set in the config
- You also have to specify a `texture` for the skill

# Attribute
- `id` -> `index`

# Bonus
- `key` is now the identifier of the bonus you can find a list [here](https://github.com/Sygikal/SkillZ/wiki/Bonus-List)

# Restriction
- The file has to be wrapped in `{}` as it is now an object and the original array of restrictions should be included in `restrictions: []`
- The skill array is now objects with the following format:
```
{ 
    "skill": "custom_skils:agility",
    "level": 10
}
```

# Translations
- Basically all translations have changed sooo you can look at the file [here](https://github.com/Sygikal/SkillZ/blob/master/src/main/resources/assets/skillz/lang/en_us.json) to see what happened, main thing is that skills and bonuses are referenced by their id.