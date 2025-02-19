To avoid the need to make registry methods over and over again for several mods, Trashlib adds registry methods for blocks and items.

To register a block, you'll need to create a BlockInitializer object, like so:
```java
public static final BlockInitializer initializer = new BlockInitializer("mod_id");
```

Using this BlockInitializer, you'll be able to register as many blocks as you'd like using the registerBlock method.
```java
public static final Block MY_BLOCK = initializer.registerBlock(
       "my_block",
       Block::new,
       AbstractBlock.Settings.create()
);
```

This method will automatically register a block item for your block. If for whatever reason you don't want this, then you can add `false` as a fourth input to the registerBlock method.

If your block has a custom class with a unique set of parameters, you can replace ``Block::new`` with ``(settings) -> new Block(settings)``.

All of this same logic can be applied to registering an item, except you should be using an ItemInitializer instead of a BlockInitializer.