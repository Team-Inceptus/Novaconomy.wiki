The `functionality.yml` Configuration File manages most Core Functionality Settings for Novaconomy. This page will help you understand what each setting is for.

# CommandVersion
The command version of the plugin.

This can either be `1`, for the default Bukkit Command parser (available on all versions), `2` for the Brigadier Command parser (available on 1.13 and up), or `auto` to auto-detect what command version the plugin should use.

```yml
CommandVersion: auto
```

# MaxConvertAmount
The maximum amount of money the player can convert **from**. This value **does not** control how much money the player will receive after converting.

Set to `-1` for no limit.

```yml
MaxConvertAmount: -1
```

## EconomyMaxConvertAmounts
`MaxConvertAmount` for specific economies. If one is not specified here, it will default to `MaxConvertAmount`.

```yml
EconomyMaxConvertAmounts:
  Dollarz: -1
  Coins: 100000
```

# VaultEconomy
Specify an Economy that the plugin will register into Vault, if Vault is currently loaded.

Put `-1` to register all of them, making the first economy alphabetically will be active.

```yml
VaultEconomy: -1
```