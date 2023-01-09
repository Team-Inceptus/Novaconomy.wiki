One of the most essential and valuable features of Novaconomy is the creation of economies. 
This page will help you understand how to create and manage economies through Commands.

Command Argument Names between `<>` are **required**, while in between `[]` are optional and have default values. Arguments in between `()` only have a select allowed input types, separated by `|`, such as `(enable|disable)`.

Sub-commands will be using the shortest or most memorable alias for it.

Commands that mention an argument being an Economy can input its current name.

For more information about a command's permissions, please view the [Permissions](https://github.com/Team-Inceptus/Novaconomy/wiki/Permissions) wiki page.

# Economy Creation
Command used for the creation of economies.

**Player Required**: `false`

**Permission**: `novaconomy.economy.create`

```
/econ create <name> <symbol> <icon> [scale] [has-natural-increase] [has-clickable-reward]`
```

<ins>**Required Arguments**</ins>

**Name**: A changeable name for the Economy, used for player recognition. Example: `Dollarz`

**Symbol**: The symbol for the Economy, used as a prefix/suffix for a balance. Example: `$`

**Icon**: The graphical icon for the Economy, used when displaying it in a GUI. Input a Minecraft Material. Example: `stone`, `oak_planks`

<ins>**Optional Arguments**</ins>

**Scale**: The conversion scale used when converting to other economies. Also known as a "conversion rate." Default is 1.

Say we have 2 economies: `Dollarz` ($) and `Coinzz` (%). If `Dollarz` has a scale of 1, and `Coinzz` also has a scale of 1, 1$ is the same as 1%. However, if `Dollarz` has a scale of 2, 1$ is equal to 2%, and 1% is equal to 0.5$.

**Has Natural Increase**: Whether a player's balance should increase depending on natural actions, such as mining, hunting, farming, and other factors. Default is `true`.

**Has Clickabe Reward**: When a Business is advertising on a graphical interface, should this Economy be used as payment for the advertisee, if a player owns a graphical place. Default is `true`.

# Economy Management & Information

There are many sub-commands to managing an economy and its metadata, while also querying information about it. This section will list all of the sub-commands useful for the management and information query of an economy.

## Economy Information

Fetches information about an economy.

**Player Required**: `false`

**Permission**: `novaconomy.economy.info"

```
/econ info <economy>
```

<ins>**Required Arguments**</ins>

**Economy**: The Economy to query about its information.

## Economy Interest
Sets whether the economy allows interest for balances related to it.

**Player Required**: `false`

**Permission**: `novaconomy.economy.interest`

```
/econ interest <economy> (enable|disable)
```

<ins>**Required Arguments**</ins>

**Economy**: The economy to toggle the interest setting.

<ins>**Optional Arguments**</ins>

**Enabled**: Can be `enabled` or `disabled`. Whether the interest setting is enabled. Default is `enabled`.

## Set Economy Icon
Sets the new icon for this Economy.

**Player Required**: `false`

**Permission**: `novaconomy.economy.create`

```
/econ seticon <economy> <icon>
```

<ins>**Required Arguments**</ins>

**Economy**: The Economy to change it's icon for.

**Icon**: The Material Name for the new icon.

## Set Conversion Scale
Sets the new conversion scale, or conversion rate for this Economy.

**Player Required**: `false`

**Permission**: `novaconomy.economy.create`

```
/econ setscale <economy> <scale>
```

<ins>**Required Arguments**</ins>

**Economy**: The Economy to use when changing its conversion scale.

**Scale**: A decimal above `0.01` to use when setting the conversion scale for this Economy.

## Set/Enable Natural Increase
Sets or enables the natural increase setting for an Economy.

**Player Required**: `false`

**Permission**: `novaconomy.economy.create`

```
/econ setnatural <economy> (true|false)
```

<ins>**Required Arguments**</ins>

**Economy**: The Economy to use when changing whether it has natural increase in player balances.

<ins>**Optional Arguments**</ins>

**Second Argument** - Set to `true` to enable natural increase, or `false` to disable it. Default is `true`.

## Set Name
Changes the Economy's name.

**Player Required**: `false`

**Permission**: `novaconomy.economy.create`

```
/econ setname <economy> <name>
```

<ins>**Required Arguments**</ins>

**Economy**: The old name of the Economy.

**Name**: The new name of the Economy.

## Set/Enable Clickable Rewards
Sets whether this economy should be used as an award to the advertisee when a business is advertising.

**Player Required**: `false`

**Permission**: `novaconomy.economy.create`

```
/econ setclickablereward <economy> (true|false)
```

<ins>**Required Arguments**</ins>

**Economy**: The Economy to use when changing whether it allows it be used as a reward for an advertisee in business advertising.

<ins>**Optional Arguments**</ins>

**Second Argument**: Set to `true` to enable rewards, and `false` to disable them. Default is `true`.

## Set Economy Custom Model Data
Sets the custom model data integer for the EConomy's Icon.

**Player Required**: `false`

**Permission**: `novaconomy.economy.create`

```
/econ modeldata <economy> <custom-model-data>
```

<ins>**Required Arguments**</ins>

**Economy**: The Economy to set the custom model data integer on.

**Custom Model Data**: An integer for the custom model data on an Economy's icon.

# Economy Deletion/Removal
The command used to delete an economy.

<ins>**Deleting an economy is an irreversible and undoable move.**</ins>

**Player Required**: `false`
**Permission**: `novaconomy.economy.delete`

```
/econ delete <economy>
```

<ins>**Required Arguments**</ins>

**Economy**: The Economy to delete.