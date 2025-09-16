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

# Armor
ID: `skillz:armor_material`

Args:
- `whitelist` (Optional) (String Array): If filled, only these armor materials will get generated
- `blacklist` (Optional) (String Array): String name of armor materials to skip
- `item_blacklist` (Optional) (Identifier Array): IDs of items to skip 

Generate restriction for armor material, calculated as (`total_armor` + `total_protection` / 4)

# Tool
ID: `skillz:tool_material`

Args:
- `algorithm` (String Array): Algorithm to get value from
     - `MINING_LEVEL`: Materials mining level
     - `ATTACK_DAMAGE`: Materials attack damage
     - `ENCHANTABILITY`: Materials enchantability divided by 2
     - `MINING_SPEED`: Materials mining speed
- `tool_type` (String Array): Which tool type should be calculated
     - `ALL`, `PICKAXE`, `AXE`, `SWORD`, `SHOVEL`, `HOE`
- `item_blacklist` (Optional) (Identifier Array): IDs of items to skip 

Generate restriction for tool material

# Enchantments
ID: `skillz:enchantment_populator`

Args:
- `algorithm` (String Array): Algorithm to get value from
     - `MIN_POWER`: Enchantment min power based on level
     - `MAX_POWER`: Enchantment max power based on level (which is just `MIN_POWER + 5)
     - `WEIGHT`: Its enchantment weight
- `cursed` (Default `false`) (Boolean): Whether it should include curses
- `treasure` (Default `true`) (Boolean): Whether it should include treasure enchantments
- `enchant_blacklist` (Optional) (Identifier Array): IDs of enchantments to skip 

Generate restriction for enchantments

# Mining
ID: `skillz:mining_populator`

Args:
- `algorithm` (String Array): Algorithm to get value from
     - `RESISTANCE`: Blocks resistance (Same as hardness most of the time)
     - `HARDNESS`: Blocks hardness
- `tags` (Tag Array (No #)): Tags of blocks to be calculated
- `tag_blacklist` (Optional) (Tag Array (No #)): Blocks in these tags will be skipped
- `block_blacklist` (Optional) (Identifier Array): IDs of blocks to skip 
- `min` (Default `0`) (Integer): Blocks below this hardness will be skipped
- `max` (Default `50`) (Integer): Blocks above this hardness will be skipped

Generate restriction for enchantments

