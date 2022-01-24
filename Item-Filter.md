# Item Filter

The [item filter](https://github.com/OneXDeveloper/MapAssist/blob/main/ItemFilter.yaml) will apply to 
- identified and unidentified items on the ground,
- identified items in a vendor's store, and
- identified items in your inventory

The default item filter file is meant to be a sample. You are free to edit it to your own liking.

If your item filter is not loading properly and giving an error, check to make sure your yaml formatting is valid [here](https://jsonformatter.org/yaml-validator).

## Items on the ground
- All rules will be tested for items on the ground.
- If an item is unidentified, only some item attributes can properly be tested. For instance, a criteria for all resistance can only properly work on items that come unidentified with all resistance (like a Paladin shield) or once identified (like a rare ring). An example of how to properly handle this can be found below.

```yaml
# This rule will work on all identified and unidentified Paladin shields
# that drop with all resistance stats
Paladin Shields:
  - All Resist: 1

# This ring rule will show all unidentified rare rings that drop on the ground
Ring:
  - Qualities: rare
  # The ring below tests stats that only possible on identified items, so this rule
  # will only trigger when the ring identified by you or picked up as identified
  - Qualities: rare
    All Resist: 1
```

## Items in a vendor's store
- All rules will be tested for items being sold by the vendor.
- These rules will only be tested when trading with the vendor. Talking to them is insufficient, you must click on trade.

```yaml
# This will show Barbarian Warcry sticks when you trade a town vendor that has them for sale
Glaive:
  - Qualities: magic
    Class Skill Tree:
      Barbarian Warcries: 3
```

## Items identified in your inventory
- Only rules that contain stats that can be rolled will be tested for identified items in your inventory.
- Rules that are simple enough to apply to unidentified items will not work.

```yaml
Gloves:
  # This will show elite magic gloves, but will not trigger if found in your inventory
  - Tiers: elite
    Qualities: magic
  # This will show elite 3/20 magic gloves and will work if found in your inventory
  - Tiers: elite
    Qualities: magic
    Increased Attack Speed: 20
    Class Skill Tree:
      Amazon Javelin And Spear: 3
```

## Item Classes
<details>
  <summary>Click to expand!</summary>
  
```yaml
#   Axes
#   Wands
#   Clubs
#   Scepters
#   Maces
#   Hammers
#   Swords
#   Daggers
#   Throwing Knifes
#   Throwing Axes
#   Javelins
#   Spears
#   Polearms
#   Staves
#   Bows
#   Crossbows
#   Helms
#   Armors
#   Shields
#   Gloves
#   Boots
#   Belts
#   Circlets
#   Assassin Katars
#   Sorceress Orbs
#   Amazon Bows
#   Amazon Spears
#   Amazon Javelins
#   Druid Helms
#   Barbarian Helms
#   Paladin Shields
#   Necromancer Shields
```
</details>

## Item Tiers
<details>
  <summary>Click to expand!</summary>
  
```yaml
#   Normal
#   Exceptional
#   Elite
```
</details>

## Item Qualities
<details>
  <summary>Click to expand!</summary>
  
```yaml
#   Inferior
#   Normal
#   Superior
#   Magic
#   Set
#   Rare
#   Unique
#   Crafted
```
</details>

## 💬 FAQ

### **How do I turn off sounds for individual items?**
> Add `PlaySoundOnDrop: false` to the rule as such:
```yaml
# This will show all magic rings, but not play a sound
Ring:
  - Qualities: magic
    PlaySoundOnDrop: false
```