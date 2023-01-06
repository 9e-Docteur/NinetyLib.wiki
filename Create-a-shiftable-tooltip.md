# Informations
The lib provide a quick and easy method to have a "Press SHIFT to get more informations" tooltip.

## To start
When you create a item, a custom, you extend your class to Item from ```net.minecraft.world.item.Item```
But here, you will extend it to the class Item but from ```fr.ninedocteur.ninetylib.api.content.item.Item```

## Add the information
In your item's class constructor, add this line : 
```java
this.addShiftableInformation(Component);
```

Finished! See, quick and easy! Let's try it!