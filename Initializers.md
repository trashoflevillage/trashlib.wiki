# Explanation
To avoid the need to make registry methods over and over again for several mods, Trashlib adds Initializer objects for several registries. The usage of them may vary between each class, but the basic idea is outlined below.

# Usage
To register a block, you'll need to create a BlockInitializer object, like so:
```java
public static final BlockInitializer initializer = new BlockInitializer("mod_id");
```

Using this BlockInitializer, you'll be able to register as many blocks as you'd like using the register method.
```java
public static final Block MY_BLOCK = initializer.register(
       "my_block",
       Block::new,
       AbstractBlock.Settings.create()
);
```

This method will automatically register a block item for your block. If for whatever reason you don't want this, then you can add `false` as a fourth input to the register method.

If your block has a custom class with a unique set of parameters, you can replace ``Block::new`` with ``(settings) -> new Block(settings)``.

# Initializers
- `BlockInitializer`
- `ItemInitializer`
- `FeatureInitializer`
- `ConfiguredFeatureInitializer`
- `PlacedFeatureInitializer`
- `ItemGroupInitializer`
- `EntityInitializer`
- `BlockEntityInitializer`

# Custom Initializers
If you want an initializer for something, but Trashlib doesn't provide one, then you can make your own Initializer class by extending `AbstractInitializer`.
If you need examples, look at the initializer classes that are built into Trashlib.