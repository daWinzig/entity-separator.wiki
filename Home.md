# Welcome to the Entity-Separator wiki!

## Rules

Rules are the way to tell the mod what entities you want to highlight.

They can either change the texture of that entity, have them show a custom NameTag or both.

You can see, enable and edit all your rules on the Rules Screen _(default L-Alt or through ModMenu)_.

### NameTags

The NameTags stack for each of the Rules that apply. That includes the _Entity Type_, _NBT Data_ and _distance_. If you get close enough to see the custom name it will render all the way at the top, following the vanilla requirements.

### Textures

For textures you need a Resource Pack containing the texture as well. Changes to textures render regardless of the distance or if the rule is enabled.

### Add from File

To add a rule someone else made just add the nbt file to your _Rules Folder_. You can open the folder by pressing the folder icon on the top left of the Rules Screen.

### Create new Rule

To create a new Rule press the "+" sumbol on the top right of the Rules Screen. You will see a bunch of options:

**Name**:

Can be anything, it is just for you to find it again.

**Entity Types**:

A list of minecraft IDs for entities for whom the Rule should apply, separeted by ";".

For example: _minecraft:goat; minecraft:panda_.

**Target Path**:

The Nbt-Path you want to check. If _Compare against_ is empty, checks for present of that tag.

**Compare against**:

A list of Nbt-Values separated by ";". The Rule applys if any matches the Target Path of the entity.

**Inverted**:

Enable if the conditions above should be inverted.

**Pattern**:

What should be shown in the NameTag. Supports Minecraft Formatting Codes with an _&_ instead of an _§_ and Nbt-Paths of the target entity in _{}_.

For example: _My Health is: {Health}_

**Max Distance**:

How many blocks away the NameTag should be shown.

**Texture**:

Can be left blank for no texture change. Otherwise has to be the location of a valid texture. Can be a texture added through a resource pack.