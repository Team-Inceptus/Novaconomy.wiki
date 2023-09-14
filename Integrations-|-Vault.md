Novaconomy Integration for the [Vault API](https://github.com/milkbowl/Vault).

<ins>**Notes**</ins>

- **All Economies** will be registered into Vault if `VaultEconomy` in `functionality.yml` is set to `-1`
  - To learn how to set it up in the configuration file, look [here](https://github.com/Team-Inceptus/Novaconomy/wiki/Configuration-%7C-Functionality#vaulteconomy).
- Economies are always enabled and have bank support
- Players will always have accounts, making creation or deletion obselete
- Banks cannot be deleted or created, and do not have any owners

## Converting from Non-Novaconomy Providers to Novaconomy

To convert a Non-Novaconomy Economy (e.g. Essentials) to a Novaconomy Economy, we can use the `/vault-convert` command.
If `VaultEconomy` is set to `-1` in `functionality.yml`:

```yml
VaultEconomy: -1
```

All economies will be registered, meaning that all economies can be converted to. To convert them, simply input the old economy provider, then input the name of the Novaconomy Economy you want to convert to.

```
/vault-convert EssentialsEconomy Coins

/vault-convert OtherEconomyProvider Gems
```

