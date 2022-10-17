# Novaconomy - Addons
List of Novaconomy Addons and other additions for Novaconomy.

## Existing Addons / Dependencies

### Vault API
Novaconomy will automatically hook into Vault.

You can specify an economy to register in `functionality.yml`:

```yml
VaultEconomy: -1
```

If you set it to `-1`, **all economies will be registered**.

---
### Treasury
Novaconomy will automatically hook into Treasury as an EconomyProvider.

---
### Novaconomy API
You can integrate the Novaconomy API into your own plugins.
<details>
  <summary>Maven</summary>

```xml
	<project>
	    <repositories>
		    <repository>
		        <id>jitpack.io</id>
		        <url>https://jitpack.io</url>
		    </repository>
	    </repositories>
    
        <dependencies>
            <!-- Include just the API -->
            <dependency>
                <groupId>us.teaminceptus.Novaconomy</groupId>
                <artifactId>novaconomy-api</artifactId>
                <version>[LATEST]</version>
            </dependency>
            <!-- Include the Actual Plugin -->
            <dependency>
                <groupId>us.teaminceptus.Novaconomy</groupId>
                <artifactId>novaconomy</artifactId>
                <version>[LATEST]</version>
            </dependency>
        </dependencies>
</project>
```
</details>

<details>
  <summary>Gradle</summary>

```groovy
		repositories {
			maven { url 'https://jitpack.io' }
		}

	 	dependencies {
	   	     implementation 'us.teaminceptus.Novaconomy:novaconomy-api:[LATEST]'
	   	     // Include the Actual Plugin
	   	     implementation 'us.teaminceptus.Novaconomy:novaconomy:[LATEST]'
		}	
```
</details>

Current Latest Version: **1.6.2**

### PlaceholderAPI
Placeholder API Documentation is available [here](https://github.com/Team-Inceptus/Novaconomy/wiki/Placeholder-API).

## Requesting Addons / Dependencies
If you suggest something should be added, [request a feature](https://github.com/Team-Inceptus/Novaconomy/issues/new?assignees=&labels=enhancement&template=feature-request.yml).