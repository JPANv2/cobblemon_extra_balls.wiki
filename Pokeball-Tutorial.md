On this page, I will tell you what you need to implement a simple Pokéball on Cobblemon as of version 1.7+. Please note that the method may (and will) change when they release custom pokeball support.

# Basic Pokeball
In order to make a pokeball, you will need:
 - 3 .pngs:
   - A pokeball item sprite. This is the thing you see when the item is in the player inventory.
   - A pokeball model texture. This is a file that represents the 
   - A pokeball "caught" UI sprite, that is shown when the pokemon is visible in the party screen.
 - An [pokeball_name].json, with the item generated model;
 - An [pokeball_name]_model.json, with the model definition for the pokeball item
 - An 0_[pokeball_name]_base.json, with the entity pokeball (ball when thrown) model variant.

Besides these resources, you will also need a class that registers the pokeball in the Pokeballs class. This tutorial will make that in java, but Kotlin is also fine.

You can find the base resources for building the ball in this repository, or in Cobblemon's repository.

## Item Definition 
In order to make a pokeball, you need to define a ResourceLocation with the name of the item. This can be either a flat, single level item (IE: cobblemon:poke_ball) or a multi-tiered, path based item (ie: cobblemon_mod:poke_balls/my_balls/basic_poke_ball). All balls added by my mod follow the path based pattern, so if you do not, just ignore all [path] variables following this.

###  Folder Structure
After you have a ResourceLocation for the item, place the following folders in your resource mod folder:

/resources/[mod_id]/textures/gui/ball/[path_to_pokeball]/[pokeball_name].png (with the UI image)

/resources/[mod_id]/textures/item/[path_to_pokeball]/[pokeball_name].png (with the pokeball inventory image)

/resources/[mod_id]/textures/item/[path_to_pokeball]/models/[pokeball_name].png (with the pokeball model texture)

/resources/[mod_id]/models/item/[path_to_pokeball]/[pokeball_name].json (with the pokeball inventory image definition)

/resources/[mod_id]/models/item/[path_to_pokeball]/[pokeball_name]_model.json (with the pokeball model definition)

/resources/[mod_id]/bedrock/poke_balls/variations/[path_to_pokeball]/0_[pokeball_name]_base.json (with the pokeball model variant definition)

### Templates for json
for [pokeball_name].json, use:
```
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "[mod_id]:item/[path_to_pokeball]/[pokeball_name]"
  }
}
```
for [pokeball_name]_model.json, use either:
```
{
 "parent": "cobblemon:item/ancient_poke_ball_model",
  "textures": {
    "layer0": "[mod_id]:item/[path_to_pokeball]/models/[pokeball_name]"
  }
}
```
for ancient-looking pokeballs, or
```
{
 "parent": "cobblemon:item/poke_ball_model",
  "textures": {
    "layer0": "[mod_id]:item/[path_to_pokeball]/models/[pokeball_name]"
  }
}
```
for regular pokeballs.

For 0_[pokeball_name]_base.json use
```
{
  "pokeball":"[mod_id]:[path_to_pokeball]/[pokeball_name]",
  "order":0,
  "variations":[
    {
      "aspects": [],
      "layers": [],
      "model": "cobblemon:ancient_poke_ball.geo",
      "poser": "cobblemon:ancient_poke_ball",
      "texture": "[mod_id]:item/[path_to_pokeball]/models/[pokeball_name].png"
    }]}
```
for ancient balls or 
```
{
  "pokeball":"[mod_id]:[path_to_pokeball]/[pokeball_name]",
  "order":0,
  "variations":[
    {
      "aspects": [],
      "layers": [],
      "model": "cobblemon:poke_ball.geo",
      "poser": "cobblemon:poke_ball",
      "texture": "[mod_id]:item/[path_to_pokeball]/models/[pokeball_name].png"
    }]}

```
for regular-styled pokeballs

== Java Side ==
Creating a simple pokeball can be done by calling new Pokeball with the given arguments:
```
new PokeBall(new ResourceLocation(MOD_ID, "[path_to_pokeball]/[pokeball_name]")
,new CatchRateModifier(),
List.of(new CaptureEffect()),
WaterDrag, //force that hinders movement underwater. Values above 1 result in wierdness, 0 makes it stop and fall when in contact with water 
new ResourceLocation(MOD_ID, "[path_to_pokeball]/[pokeball_name]") // model2d to item in inventory
new ResourceLocation(MOD_ID, "item/[path_to_pokeball]/[pokeball_name]_model") // model 3d for the item
throw power, // the power of the throwing of the pokeball, usually 1.25f, greater makes it fly farther.
isAncient))
```
This pokeball must be registerd in both Items registry and the Pokeball.default map, that contains all default pokeballs. While there is a "custom" value for custom pokeballs (and override existing ones), it is cleared before server startup and client join, so it's not very useful (for now).

To add the pokeball to the array, either use a mixin, or by reflection (the method I used), call the following:
```
Map<ResourceLocation, PokeBall> customBalls = null;
        try {
            //As the defaults field is not accessible (private) on Cobblemon, we need to use Reflection to get it.
            Field cst = PokeBalls.INSTANCE.getClass().getDeclaredField("defaults");
            cst.setAccessible(true);
            customBalls = ( Map<ResourceLocation, PokeBall>)cst.get(PokeBalls.INSTANCE);
        } catch (NoSuchFieldException e) {
            throw new RuntimeException(e);
        } catch (IllegalAccessException e) {
            throw new RuntimeException(e);
        }
```
From then on, add the pokeballs directly to this "customBalls" map. So, for registering the ball, do:
```
ResourceLocation pokeballResourceLocation = new ResourceLocation(MOD_ID, "[path_to_pokeball]/[pokeball_name]")
Pokeball pokeball = new Pokeball(pokeballResourceLocation, [...]);
customBalls.put(pokeballResourceLocation, pokeball);
pokeball.item = Registry.register(BuiltInRegistries.ITEM, pokeballResourceLocation ,new PokeBallItem(pokeball));
```
Finally, add a Tooltip generator somewhere it only runs once like the one below 
```
TooltipManager.INSTANCE.registerTooltipGenerator(new TooltipGenerator(){
            @Override
            public List<Component> generateTooltip(ItemStack stack, List<Component> tooltips){
                List<Component> extraballsTooltips = new ArrayList<>();
                Item itm = stack.getItem();
                Optional<ResourceKey<Item>> key = itm.builtInRegistryHolder().unwrapKey();
                if (key.isPresent() && Objects.equals(key.get().location().getNamespace(),CommonMain.MOD_ID)) {
                    Language lang = Language.getInstance();
                    String lkey = stack.getDescriptionId() + ".tooltip";
                    if (itm instanceof PokeBallItem pk) {
                        lkey = "item." + pk.getPokeBall().getName().getNamespace() + "." + pk.getPokeBall().getName().getPath().replace('/','.') + ".tooltip";
                    }
                    if (lang.has(lkey)) {
                        extraballsTooltips.add(Component.translatable(lkey).withColor(0x7f7f7f));
                    }
                    int i = 1;
                    while(lang.has(lkey + "_" + i)){
                        extraballsTooltips.add(Component.translatable(lkey + "_" + i).withColor(0x7f7f7f));
                        i++;
                    }
                }
                return extraballsTooltips;
            }

        });
```

And you're all set for adding a ball to the game. Don't forget to register the item according to the needs of Fabric or NeoForge, as explained somewhere else on the Internet.

## Custom effects
It is possible to change as you wish the capture rate mechanics and the effects after a ball captures the pokemon natively on the pokeball. For that, you need to extend the following classes:

### CatchRateModifier
```
 new CatchRateModifier() {
                    @Override
                    public float value(@NotNull LivingEntity livingEntity, @NotNull Pokemon pokemon) {
                       //the code for the catch rate modifier here. Can be anything based on player, pokemon or world
                        return 1;
                    }

                    @Override
                    public @NotNull Behavior behavior(@NotNull LivingEntity livingEntity, @NotNull Pokemon pokemon) {
                        return Behavior.MULTIPLY; //Can also be add, the function to be applied to the capture rate
                    }

                    @Override
                    public boolean isValid(@NotNull LivingEntity livingEntity, @NotNull Pokemon pokemon) {
                        return true;
                    }

                    @Override
                    public float modifyCatchRate(float v, @NotNull LivingEntity livingEntity, @NotNull Pokemon pokemon) {
//Internal function, usually exactly like this one below. this is the function that states the actual catch rate, with v beign the input, and returning the real catch rate
                        return this.behavior(livingEntity, pokemon).getMutator().invoke(v, value(livingEntity, pokemon));
                    }
                },
```
This function is run before the calculations, either in battle or outside of it, so you can plan accordingly. Cobblemon has some default implementations for simple multiplication and (of course) for each ball they implement from the original game. Feel free to look through the cobblemon repository for ideas.

### Capture Effect
```
(livingEntity, pokemon) -> {
                    //Effect you want here. can be pokemon related, or minecraft related. You can even spawn entities in here. The only thing you no longer have access is the pokemon.getEntity(), as the entity already disappeared. Plan accordingly.
                })
```
This function is placed inside a List.of(), as the constructor takes a list of CaptureEffects.

# Custom Models
It is possible, albeit harder, to create your own pokeball models, and implement them into the game. For that, you also need:

/resources/[mod_id]/bedrock/poke_balls/models/[pokeball_name].geo.json (with the pokeball model definition)
/resources/[mod_id]/bedrock/poke_balls/animations/[pokeball_name].json (with the pokeball animations definition)

You will also need to override the PokeballModel to add your new model. I'm not a modeler, so I can't help there, but if you have a model in bedrock format, you can adapt the PokeballModel.ks in Cobblemon repository to fit your needs.
Afterwards, you need to register the model in the "Poser" array. This must be done after Cobblemon clears the map to reload it, meaning that you either use a mixin or you call
```
  ResourceLocation ball = ResourceLocation.fromNamespaceAndPath(CommonMain.MOD_ID, [pokeball_model_name]);
        if(!VaryingModelRepository.INSTANCE.getPosers().containsKey(ball))
            VaryingModelRepository.INSTANCE.getPosers().put(oldBall,(bone) -> new PokeBallModel((ModelPart)(Object) bone));
```
Replacing PokeBallModel with your java/Kotlin representation of the model if you want. PokeBallModel is used for pokeballs, AncientPokeBallModel for ancient variant balls. Both are very similar, with only some different animations. There is also one for BeastBall.

You should call the above inside a mixin that tails CobblemonClient.reloadCodedAssets, so it will load after the cobblemon models and every time the resource packs are reloaded, so it can render your ball model.

# Conclusions
There is much that can be done with just this information, but feel free to look through my repository for clarification and inspiration for new balls.