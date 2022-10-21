# Novaconomy - Placeholder API
Information about Novaconomy's Placeholder API.

## Placeholder Registry
All Current Placeholders are available [here](https://github.com/Team-Inceptus/Novaconomy/blob/master/plugin/src/main/java/us/teaminceptus/novaconomy/Placeholders.java) in the Maps provided.

**Placeholders are automatically registered if the plugin detects that Placeholder API is present.**

## Examples
### **`business_name`**

Fetches the Player's Business Name, if it exists. Will be blank if it doesn't exist.

```java
// Player player = ...
String businessName = PlaceholderAPI.setPlaceholders(player, "%novaconomy_business_name%");
```

---
### **`business_product_count`**

The number of products the player's business has. Will be **blank** (not 0) if the player does not have a business.

```java
// Player player = ...
String productCountS = PlaceholderAPI.setPlaceholders(player, "%novaconomy_business_product_count%");
int productCount = Integer.parseInt(productCountS.isEmpty() ? "0" : productCountS);
```

---
### **`last_deposit_amount`**

The last deposit amount this player has made to the bank. Will be **0** if no deposits yet.

```java
// Player player = ...
int lastDepositAmount = Integer.parseInt(PlaceholderAPI.setPlaceholders(player, "%novaconomy_last_deposit_amount%);
```

More Placeholder Documentation will soon follow.

## Examples with Inputs
Inputs can be added to some placeholders for things like balances.

### **`balance`**

The player's current balance.

```java
// Player player = ...
if (!Economy.exists("MyEconomy")) return; // Ensure Economy Exists
int balance = Integer.parseInt(PLaceholderAPI.setPlaceholders(player, "%novaconomy_balance[MyEconomy]%");
```