## Setting up the inventory.yml file

The `inventory.yml` file is a configuration file used to control the appearance and behavior of the inventory in the plugin. Here is an explanation of how to set up the `inventory.yml` file and what you can configure:

The `inventory.yml` file contains sections for each type of inventory used by the plugin. In the example above, there are sections for "ChooseCase", "CasePreview", and "CaseAnimation".

Within each section, you can set the title, size, and number of slots to use.

You can also define the items to display in the inventories, including filler items, navigation items, and reward items.

For each item, you can define the material, display name, lore, and slot.

For navigation items, such as the "Next Page" and "Previous Page" buttons, you can also set the head values used to display the player head.

Some items also have boolean values (true or false) to control their activation.

To integrate the `inventory.yml` file into the plugin, simply add the sections and settings mentioned above to your existing `inventory.yml` file and save it. Make sure to upload the file to the correct directory in the plugin and restart the plugin for the changes to take effect.
