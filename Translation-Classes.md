In order to de-obfuscate some things for easier access in a compiled minecraft environment, I created some translation classes. Generally the names of these are similar to yarn names, and if a function you'd like access to is missing, either create a Pull-Request or make an Issue and I'll get around to it some time.
you can see my documentation of them here, or directly see them [here](https://github.com/wagyourtail/JsMacros/tree/master/src/main/java/xyz/wagyourtail/jsmacros/reflector).

## Translation Classes
I've written these docs in JavaScript, and haven't implemented functions because that would be stupid, but they are implemented in Java.

### BlockDataHelper
```javascript
class BlockDataHelper {
     constructor(net.minecraft.block.BlockState, net.minecraft.block.entity.BlockEntity, net.minecraft.util.math.BlockPos); //1.1.7+
     constructor(net.minecraft.block.Block, net.minecraft.block.entity.BlockEntity) // pre 1.1.7
     getX() // 1.1.7+
     getY() // 1.1.7+
     getZ() // 1.1.7+
     getId();             // returns a String.
     getName();           // returns a String.
     getNBT();            // returns a HashMap.
     getBlockState() // 1.1.7+ returns a HashMap.
     getRawBlock();       // returns the Block class that was passed in.
     getRawBlockEntity(); // returns the BlockEntity class that was passed in.
}
```

### EntityHelper
```javascript
class EntityHelper {
     constructor(net.minecraft.entity.Entity);
     getPos();  // returns a HashMap.
     getX() // 1.0.8+
     getY() // 1.0.8+
     getZ() // 1.0.8+
     getPitch() // 1.0.8+
     getYaw() // 1.0.8+
     getName(); // returns a String.
     getType(); // returns a String.
     setGlowing(bool) // 1.1.8+
     isGlowing() // 1.1.9+
     isInLava() // 1.1.9+
     isOnFire() // 1.1.9+
     getStatusEffects() // 1.2.4+
     getRaw();  // returns the Entity class that was passed in.
}
```

### PlayerEntityHelper
```javascript
class PlayerEntityHelper extends EntityHelper {
    constructor(net.minecraft.entity.player.PlayerEntity);
    getAbilities(); // returns a PlayerAbilitiesHelper. (1.0.3+)
    getMainHand() //1.2.0+
    getOffHand() //1.2.0+
    getHeadArmor() //1.2.0+
    getChestArmor() //1.2.0+
    getLegArmor() //1.2.0+
    getFootArmor() //1.2.0+
    getRaw(); // returns the PlayerEntity class that was passed in.
}
```

### ClientPlayerEntityHelper *1.0.3+*
```javascript
class ClientPlayerEntityHelper extends PlayerEntityHelper {
    constructor(net.minecraft.client.network.ClientPlayerEntity);
    lookAt(yaw, pitch); //1.0.8+, (pitch, yaw before 1.2.6)
    getFoodLevel() //1.1.2+
    getRaw();
}
```
### PlayerAbilitiesHelper *1.0.3+*
```javascript
class PlayerAbilitiesHelper {
    constructor(net.minecraft.entity.player.PlayerAbilities);
    getInvulnerable();
    getFlying();
    getAllowFlying();
    getCreativeMode();
    setFlying(bool);
    setAllowFlying(bool);
    getFlySpeed();
    setFlySpeed(float);
    getRaw(); // returns the PlayerAbilities class.
}
```
### ItemStackHelper
```javascript
class ItemStackHelper {
    constructor(net.minecraft.item.ItemStack);
    setDamage(int); // 1.2.0+ you should probably use `.copy()` first...
    isDamageable();  // 1.2.0+
    isEnchantable(); //1.2.0+
    getDamage();    // returns an Int.
    getMaxDamage(); // returns an Int.
    getName();      // returns a String.
    getDefaultName() //1.2.0+
    getCount();     // returns an Int.
    getMaxCount();  // returns an Int.
    getItemID();    // returns a String.
    getCreativeTab(); // 1.1.3+ returns a String.
    getNBT();       // 1.1.6+ returns string. 
    isEmpty();      // returns a boolean.
    isItemEqual(itemStack);  //1.2.0+
    isItemEqualIgnoreDamage(itemStack) //1.2.0+
    isNBTEqual(itemStack); //1.2.0+
    copy();         //1.2.0+
    getRaw();       // returns the ItemStack class that was passed in.
}
```

### PlayerListEntryHelper
previously called `PlayerListHelper` in 1.0.2
```javascript
class PlayerListEntryHelper {
    constructor(net.minecraft.client.network.PlayerListEntry);
    getName(); // returns a String.
    getUUID(); // 1.1.9+ string.
    getDisplayText() //1.1.9+ TextHelper
    getRaw();  // returns the PlayerListEntity class that was passed in.
}
```

### ButtonWidgetHelper *1.0.5+*
```javascript
class ButtonWidgetHelper {
    constructor(net.minecraft.client.gui.widget.ButtonWidget);
    getX(); // returns Int.
    getY(); // returns Int.
    setPos(x, y);
    getWidth(); // returns Int.
    setWidth(width);
    setText(message);
    getText() //1.2.3+
    getActive(); // is the button clickable.
    setActive(bool); // sets the button clickable
    getRaw(); // returns the ButtonWidget
}
```

### TextFieldWidgetHelper *1.0.5+*
```javascript
class TextFieldWidgetHelper {
    constructor(net.minecraft.client.gui.widget.TextFieldWidget);
    getX(); // returns Int.
    getY(); // returns Int.
    setPos(x, y);
    getWidth(); // returns Int.
    setWidth(width);
    getText(); // returns String.
    setText(str);
    setEditableColor(rgbhex); // use a hex like 0xFF0000 for red.
    setUneditableColor(rgbhex);
    setEditable(); //sets whether text field is editable.
    getRaw(); //returns a TextFieldWidget
}
```

### TextHelper *1.0.8+*
```javascript
    constructor(net.minecraft.text.Text)
    constructor(String) //json content
    replaceFromJson(String) //replace the inner net.minecraft.text.Text with a new one from the json string.
    replaceFromString(String) //replace the inner net.minecraft.text.Text with a new LiteralText(String)
    toJson() // json representation of the text element.
    toString() // inner string representation of the text element.
    getRaw() // returns the net.minecraft.text.Text
```

### OptionsHelper *1.1.7+*
```javascript
    constructor(net.minecraft.client.options.GameOptions);
    getCloudMode() // int 0:OFF 2:FANCY
    setCloudMode(int)
    getGraphicsMode() // int 0:FAST 2:FABULOUS
    setGraphicsMode(int)
    getResourcePacks() // arraylist.
    getEnabledResourcePacks(); // 1.2.0+
    setEnabledResourcePacks(str_array); // 1.2.0+ 
    isRightHanded() // boolean
    setRightHanded(bool)
    getFov() // double
    setFov(doub)
    getRenderDistance() //int
    setRenderDistance(int)
    getWidth() //1.2.6+
    getHeight() //1.2.6+
    setWidth(int) //1.2.6+
    setHeight(int) //1.2.6+
    setSize(int, int) //1.2.6+ 
    getRaw() // 1.2.0+ returns raw GameOptions class
```

### BossBarHelper *1.2.1+*
```javascript
    constructor(net.minecraft.entity.boss.BossBar);
    getUUID(); //string
    getPercent(); //float
    getColor(); //string
    getStyle(); //string
    getName(); //textHelper
    getRaw(); //returns the raw BossBar
```

### StatusEffectHelper *1.2.4+*
```javascript
    constructor(net.minecraft.entity.effect.StatusEffectInstance);
    getId();
    getStrength();
    getTime();
    getRaw();
```

## BlockPosHelper *1.2.6+*
```javascript
    constructor(net.minecraft.util.math.BlockPos);
    getX();
    getY();
    getZ();
```