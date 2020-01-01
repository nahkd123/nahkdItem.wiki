# Table of Contents
- [General]()
  + [*``Material``]()
  + [*``Amount``]()
  + [*``Damage Value``]()
  + [``Display``]()
    + [``Name``]()
    + [``Anvil Name``]()
  + [``Details``]()
- [Custom Item Meta]()
  + [``Item Description``]()
  + [``<Category Name>``]()

# General
## *``Material``
Item Type/Material Type. See [1.12.2 Items list](https://helpch.at/docs/1.12.2/index.html?org/bukkit/Material.html) for more info

Example:
```yaml
Material: DIAMOND
```
## *``Amount`` and *``Damage Value``
Amount of items and damage value

Example:
```yaml
Material: DIAMOND
Amount: 16
Damage Value: 0
```

## ``Display``
Set item name
### ``Name``
Localized name. This won't get changed in anvil
### ``Anvil Name``
Custom name that can be changed in anvil. This is not recommend, as it might break your server

Example:
```yaml
Display:
  Name: '§eWish you luck next time'
  Anvil Name: 'Remove item name using anvil to check your prize'
```

## ``Details``
Custom Item Meta. See next section for more info.

# Custom Item Meta
The main reason why you can't create lore for item is because lore section is used for custom item meta.
## ``Item Description``
The item description, located at the top of lore
```yaml
Details:
  Item Description: 'owo what''s this?'
```
## ``<Category name>``
All the category name are stored in main configuration file (``nahkdItem/config.yml``). To show the list of categories, type ``/ni list categories``

Category entry are basically a list of strings. Example:
```yaml
General:
  Damage: ['12.5']
```
If the category type is list, category entry name become list index:
```yaml
LostSouls:
  '0': ['Joe Mama', '12']
  #...
```

# Example
```yaml
Material: STICK
Amount: 1
Damage Value: 0
Display:
  Name: '§bLost Stick'
Details:
  Item Description: 'The stick of death'
  General:
    Damage: ['15.0']
    Defense: ['25']
  LostSouls:
    '0': ['The Lost Angel''s Soul', '1']
    '1': ['The Joe Mama''s Soul', '69']
```