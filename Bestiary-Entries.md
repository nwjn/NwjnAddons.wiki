# List of valid entries in mob highlighter
## Syntax
     "<Mob>(-\d[kKmMbB]?(|\d[kKmMbB]?)+)?"
        ^   ^      ^     ^               ^
        |   |      |     |- Add a '|' between each hp value if you have more than one value
        |   |      |- Hp value
        |   |- Add a '-' if you have hp values 
        |- The mob's class name
* "Zombie" Highlights all Zombie entities
* "Zombie-100" Highlights Zombie entities with 100 max hp
* "Zombie-2k|45k" Highlights zombie entities with 2k max hp OR 45k max hp
* "Zombie-10m, "

### Monster Types
- "Blaze"
> - Millenia-Aged w/ Corrupt and Runic cases (with derpy 2x each value) = "Blaze-30m|90m|120m"
- "CaveSpider"
- "Creeper"
- "Enderman"
- "Endermite"
- "Ghast"
- "GiantZombie"
- "Golem"
- "Guardian"
- "IronGolem"
- "MagmaCube"
- "Mob"
- "PigZombie"