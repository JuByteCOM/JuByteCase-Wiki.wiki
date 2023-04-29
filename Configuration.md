## Setting up the inventory.yml file

The `inventory.yml` file is a configuration file used to control the appearance and behavior of the inventory in the plugin. Here is an explanation of how to set up the `inventory.yml` file and what you can configure:

The `inventory.yml` file contains sections for each type of inventory used by the plugin. In the example above, there are sections for "ChooseCase", "CasePreview", and "CaseAnimation".

Within each section, you can set the title, size, and number of slots to use.

You can also define the items to display in the inventories, including filler items, navigation items, and reward items.

For each item, you can define the material, display name, lore, and slot.

For navigation items, such as the "Next Page" and "Previous Page" buttons, you can also set the head values used to display the player head.

Some items also have boolean values (true or false) to control their activation.

To integrate the `inventory.yml` file into the plugin, simply add the sections and settings mentioned above to your existing `inventory.yml` file and save it. Make sure to upload the file to the correct directory in the plugin and restart the plugin for the changes to take effect.

Here is an example configuration for `inventory.yml`:

```yaml
ChooseCase:
  Title: '&6CaseOpening'
  Size: 45
  Items:
    FillItem:
      Active: true
      Material: LIGHT_GRAY_STAINED_GLASS_PANE
      Displayname: '&6'
      Slots:
       - 0
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
        - 7
        - 8
        - 36
        - 37
        - 38
        - 39
        - 40
        - 41
        - 42
        - 43
        - 44
CasePreview:
  Title: '&bVorschau'
  Size: 45
  Items:
    CaseItems:
      MaxItemsPerPage: 27
    FillItem:
      Active: true
      Material: LIGHT_GRAY_STAINED_GLASS_PANE
      Displayname: '&6'
      Slots:
       - 0
        - 1
        - 2
        - 3
        - 4
        - 5
        - 6
        - 7
        - 8
        - 36
        - 37
        - 38
        - 39
        - 40
        - 41
        - 42
        - 43
        - 44
    NextItem:
      Material: PLAYER_HEAD
      HeadValue: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTliZjMyOTJlMTI2YTEwNWI1NGViYTcxM2FhMWIxNTJkNTQxYTFkODkzODgyOWM1NjM2NGQxNzhlZDIyYmYifX19
      Displayname: '&7» &eNächste Seite'
      Lore: []
      Slot: 44
    PreviousItem:
      Material: PLAYER_HEAD
      HeadValue: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYmQ2OWUwNmU1ZGFkZmQ4NGU1ZjNkMWMyMTA2M2YyNTUzYjJmYTk0NWVlMWQ0ZDcxNTJmZGM1NDI1YmMxMmE5In19fQ==
      Displayname: '&7» &eVorherige Seite'
      Lore: []
      Slot: 36
    BackItem:
      Material: BARRIER
      Displayname: '&7» &cZurück'
      Lore: []
      Slot: 40
CaseAnimation:
  Title: '&6CaseOpening'
  Size: 27
  Items:
    FillItem:
      Active: true
      Material: BLACK_STAINED_GLASS_PANE
      Displayname: '&6'
      Slots:
       - 0
        - 1
        - 2
        - 3
        - 5
        - 6
        - 7
        - 8
        - 9
        - 17
        - 18
        - 19
        - 20
        - 21
        - 22
        - 23
        - 24
        - 25
        - 26
    WinItem:
      Active: true
      Material: HOPPER
      Displayname: '&eGewinn'
      Lore: []
      Slot: 4
    CaseItem:
      Slots:
       - 10
        - 11
        - 12
        - 13
        - 14
        - 15
        - 16
```