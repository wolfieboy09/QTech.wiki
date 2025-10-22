# Installing QStorage
Inside your `build.gralde`, insert the following into the proper places:
```groovy
// Insert this into the repositories block
    maven {
        name = "InsertMyMavenNameHere"
        url = 'InsertMavenURLHere'
    }

// Insert things here
```


# Registering a plugin
Maybe a plugin??? I don't know a purpose for it anyways yet


# Data Generation
## Smeltery Fuels
```java
public class MyDataMapProvider extends DataMapProvider {
    protected QTDataMapProvider(PackOutput packOutput, CompletableFuture<HolderLookup.Provider> lookupProvider) {
        super(packOutput, lookupProvider);
    }

   // Function to return an item tag
    private @NotNull TagKey<Item> mcTag(String tag) {
        return ItemTags.create(ResourceLocation.withDefaultNamespace(tag));
    }

    // Creates a fuel from the class used for it
    private @NotNull SmelteryFuel fuel(int burnTime, int temperature) {
        return new SmelteryFuel(burnTime, temperature);
    }

    private @NotNull Holder.Reference<Item> mcItem(@NotNull Item item) {
        return item.builtInRegistryHolder();
    }

    @Override
    protected void gather(@NotNull HolderLookup.Provider provider) {
        // Here we tell the builder to use the fuel item map
        builder(QTDataMaps.SMELTERY_FUEL_ITEM)
                .add(mcTag("rods/wooden"), fuel(100, 200), false) // Allow any wooden rods (sticks), with a burn time of 100 ticks and a temperature of 200
                .add(ItemTags.COALS, fuel(1600, 1200), false) // Same as above, different values, and use an item tag that's built in (or make one)

        // Here we tell the builder to use the fuel fluid map
        builder(QTDataMaps.SMELTERY_FUEL_FLUID)
                .add(FluidTags.LAVA, fuel(20000, 1500), false);
    }
}
``` 

## Adding a tag to a gas
Here's an example class of one (with code from this mod)
```java
public class MyGasTagDataProvider extends GasTagProvider {
    public MyGasTagDataProvider (PackOutput output, CompletableFuture<HolderLookup.Provider> lookupProvider, String modId, @Nullable ExistingFileHelper existingFileHelper) {
        super(output, lookupProvider, modId, existingFileHelper);
    }

    @Override
    protected void addTags(@NotNull HolderLookup.Provider provider) {
        // Just like the normal way of adding tags, but using a TagKey<Gas>
        tag(QTGasTags.FLAMMABLE)
                .add(MyGasses.FLAMMABLE_GAS.get());

        tag(QTGasTags.OXYGEN_DEPRIVATION)
                .add(MyGasses.ANTI_AIR.get());
    }
}
```

## Creating a Multiblock via Datagen
> [!NOTE]
> Data gen for multiblocks does have it "simplified" from the MultiblockBuilder to make it easier to use

> [!CAUTION]
> There are special keys that do things with multiblocks: <br>
> ` ` - (A space), used to represent air (Will ONLY Allow air in that spot) <br>
> `*` - Wildcard, used to say "use any block in this spot" <br>
> `+` - Controller position, used to say where the controller will go. <br>

### Naming Structure
**Type** - General category (furnace, crusher, reactor, etc.)
* Format: `modid:type_name`
* Used to group related patterns
* One controller can accept multiple types if needed 

**Name** - Specific pattern variant
* Format: "tier_type_size" or "descriptive_name" (examples)
* Unique identifier for this specific pattern
* Used in data generation and pattern loading

**Relationship example**
* Type = `mymod:furnace`
  * Name = `basic_furnace_3x3`
  * Name = `advanced_furnace_5x5`
  * Name = `elite_furnace_7x7`

**Requirements**
* Multiblock type is provided
* There must be at least one layer given
* Controller must be defined
* All layer strings must be the same size


### Usage Example
```java
public class MyMultiblockProvider extends MultiblockPatternProvider {
    protected QTMultiblockProvider(PackOutput output, String modId) {
        super(output, modId);
    }

    @Override
    protected void registerPatterns() {
        // This will create a "brick_furnace" under the "modid:furnaces" type
        add(create("brick_furnace", "furnaces") // Second arg will get constructed as "modid:furnaces", so you do not need to add the modid at all.
                .controller(MyBlocks.FURNACE_CONTROLLER) // REQUIRED - Specify the controller to use
                .key('B', Blocks.BRICKS)
                .layer("BBBBB", "BBBBB")
                .layer("BB+BB", "BBBBB"));

         // This will create a "better_furnace" under the "modid:furnaces" type.
        add(create("better_furnace", "furnaces") 
                .controller(MyBlocks.FURNACE_CONTROLLER) // This furnace controller can use this type as well
                .key('B', MyBlocks.BETTER_BRICKS)
                .layer("BBBBB", "BBBBB")
                .layer("BB+BB", "BBBBB"));
    }
}

```