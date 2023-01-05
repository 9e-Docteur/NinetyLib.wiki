# Useful to know
The lib's custom cooldown system is better than the one from Minecraft.
It work with seconds, not ticks.
It does have method for having easely the cooldown, change, substract, add, etc...

# Add cooldown
Function to use :
```java
Cooldown.addCooldown(player, item, seconds);
```

## Remove cooldown
```java
Cooldown.removeCooldown(player, item);
```

## Add to current cooldown
```java
Cooldown.addToCooldown(int toAdd);
```

## Substract from the current cooldown
```java
Cooldown.substractCooldown(int toSubstract);
```