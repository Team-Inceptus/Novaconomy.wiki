Another core feature of Novaconomy is Corporations, or a collection of Businesses that offer additional perks and bonuses as being apart of one central brand. One player can own or be apart of one Corporation, but the Corporation can have a set amount of children, or Businesses under it.

This page will serve as a guide to the creation, querying, and management of one's own and external corporations, for both users and administrators alike.

# Corporation Creation
Command use to create a corporation, owned by the player that executed the command.

**Player Required**: `true`

**Permission**: `novaconomy.user.corporation.manage`

```
/corporation create <name> <icon>
```

<ins>**Required Arguments**</ins>

**Name**: The name of the corporation you want to create; Single Word.

**Icon**: The material name for what the corporation icon, displayed in GUIs should be.

# Corporation Querying
Command used to fetch a corporation that the player doesn't own, by its name. Added in v1.8.1.

**Player Required**: `true`

**Permission**: `novaconomy.user.corporation.query`

```
/corporation query <corporation>
```

<ins>**Required Arguments**</ins>

**Corporation**: The name of the corporation you want to fetch.

## View Own Corporation
The command(s) to view the corporation you own.

**Player Required**: `true`

**Permission**: none

```
/corporation

/corporation info
```