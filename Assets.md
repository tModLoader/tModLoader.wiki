# Overview
In tModLoader, we use the `Asset` class to work with assets such as textures (`Texture2D`), shaders (`Effect`), fonts (`DynamicSpriteFont`), and sounds (`SoundEffect`). The `Asset` and `AssetRepository` classes provide on-demand (asynchronous) loading and resource pack support.

This guide shows how to work with the asset system for optimal performance and compatibility.

# General Guidelines
This section is a quick overview of various best practices. See the later sections for more details on each of these topics.    

### Store the Asset reference, not the contained data class
You should always be working with the `Asset` class directly up until the contained data needs to be used. 

### Preload Textures
tModLoader will request and load textures for most modded content during mod loading. This preloading reduces the need to request textures on demand at the cost of loading time and RAM utilization. 
* These assets are usually accessible in arrays found in the `Terraria.GameContent` static classes, such as `TextureAssets`, if needed.
* If you have extra textures, such as special effects for an NPC or Projectile, you can request them in `SetStaticDefaults` or one of the other Load hooks.
* Vanilla doesn't preload all textures. For Item, NPC, Projectile, Background, and some other types of content unloaded Assets are populated into the fields of the `TextureAssets` class. Using these textures require first calling the respective `Main.instance.LoadX` method to ensure that they are loaded. Vanilla textures without a corresponding `Main.instance.LoadX` are most likely preloaded.

After `PostSetupContent`, tModLoader will make sure all requested assets for the mod are fully loaded, so there is no need to `.Wait()` for them during gameplay.
* This also means there is no need to use `AssetRequestMode.ImmediateLoad` when requesting textures during loading. Doing so will only slow down the load process dramatically.

If you don't want to preload extra assets, either because it's inconvenient or because you'd like to save RAM or load time, you can `Request` them on demand at any time during the game.
* It is still recommended to use `AssetRequestMode.AsyncLoad` when requesting assets in-game to avoid reducing frame-rate. Loading a Texture immediately in-game, for example, might drop 2 or 3 frames.

### Avoid requesting assets every frame
You should strive to only request an asset once and then store the reference in a field for usage. It is more efficient to access the field than it is to call the `Request` method. This can be done on demand during mod loading or via a null check. For singleton classes, storing the asset in a instance field is sufficient. For classes with multiple instances such as `ModItem`, `ModProjectile`, and `ModNPC`, the asset will need to be stored in a static field and requested during `Load`. There is no need to set the reference to `null` in `Unload` or manually `Dispose` of the `Asset`.

### Avoid using `AssetRequestMode.ImmediateLoad`
Loading assets with `AssetRequestMode.ImmediateLoad` is inefficient and unnecessary in most situations. Read the sections below to learn when it might be needed. 

# Retrieving/Requesting Assets
The `ModContent.Request` method can be used to request any asset from any mod or Terraria, but there are other options that might slightly reduce code repetition. When using the `Request` method, the `Type` of the asset is passed in as a generic argument. For example, `ModContent.Request<Texture2D>(pathHere)` requests a texture (`Texture2D`) with the path specified. `ModContent.Request<Effect>(pathHere)` would do the same but for a shader (`Effect`) asset.

## Assets contained in the Mod
To load an asset contained in the current mod, simply call the `Assets.Request` method on the `Mod` class. Any `ModType` class will have access to the `Mod` instance via the `Mod` property, so `Mod.Assets.Request` would be written. Other classes not inheriting from `ModType` can use `ModContent.GetInstance<ModClass>()` to access the `Mod` instance. Alternatively, the `ModContent.Request` method can be used if the modder provides the `ModName` as part of the asset path. 

Requesting an asset during mod loading, such as in a `ModType.Load` or `SetStaticDefaults` method, is a good idea as it will cause errors to be thrown right away rather than during gameplay. This allows the mod maker to fix typos and other asset related errors more quickly.

```cs
public class ExampleHookProjectile : ModProjectile {
	private static Asset<Texture2D> chainTexture;

	public override void Load() {
		// Option 1: Load the asset directly from the Mod class. Mod name is NOT part of the asset path.
		chainTexture = Mod.Assets.Request<Texture2D>("Content/Items/Tools/ExampleHookChain");
		// Option 2: Load the asset directly from the Mod class retrieved via ModContent.GetInstance. ModName is NOT part of the asset path.
		chainTexture = ModContent.GetInstance<ExampleMod>().Assets.Request<Texture2D>("Content/Items/Tools/ExampleHookChain");
		// Option 3: Load the asset using ModContent.Request. ModName must be at the start of the asset path.
		chainTexture = ModContent.Request<Texture2D>("ExampleMod/Content/Items/Tools/ExampleHookChain");
	}
}
```

## Assets from Terraria or other mods
Loading assets from other mods or Terraria is the same process as loading from your own mod, it just requires retrieving the Mod instance or adding the mod name to `ModContent.Request` calls. It is usually simplest to just type out the full path for `ModContent.Request` rather than deal with accessing the `Mod` classes of other mods. For Terraria assets, `Terraria/` will be added to the path. Note that Terraria assets follow their path from the Contents folder in the install directory. 

Also note that most Terraria textures are already loaded into the `Terraria.GameContent.TextureAssets` class and can be used directly rather than loading a separate `Asset`. Many of these require calling special methods such as `Main.LoadItem` or `Main.LoadNPC` to fully load, however, as they might not yet be loaded.

```cs
public class AssetTest : ILoadable
{
	private static Asset<Texture2D> moddedTexture;
	private static Asset<Texture2D> terrariaTexture;

	void ILoadable.Load(Mod mod) {
		moddedTexture = ModContent.Request<Texture2D>("ExampleMod/Content/SomeTexture");
		moddedTexture = ModContent.GetInstance<ExampleMod>().Assets.Request<Texture2D>("Content/SomeTexture");

		terrariaTexture = Main.Assets.Request<Texture2D>("Images/UI/Settings_Toggle");
		terrariaTexture = ModContent.Request<Texture2D>("Images/UI/Settings_Toggle");
	}
}
```

## Asset Loading Timing
Mods can load additional assets in 2 ways, during mod loading or on demand. It is recommended to load additional assets during mod loading.

Assets loaded during mod loading will be fully loaded by the end of the mod loading process, ensuring that they are available to use immediately when needed in-game. The asset loading process will also cause the mod to fail to load if any asset fails to load. This will allow modders to quickly notice typos or formatting issues that would otherwise only appear as error messages in the in-game chat. 

Assets loaded on demand in-game have the benefit of not being in RAM unless needed. They will never unload during a game session, but for some content it might be useful to only load assets when needed. Assets loaded on demand might require a little more effort by the modder to account for the asset load state.

### Preloading Assets
The most common approach would be to have a `Asset<T>` field in a `ModType` and to request the asset in `ModType.Load`. If a `SetStaticDefaults` method is available that is also just as suitable. Most tModLoader classes modders use inherit from `ModType`, so modders would override the `Load` method in their classes. Note that with this approach, the field storing the `Asset` would need to be `static` for content that would load multiple instances of the same class, such as with `ModItem`, `ModProjectile, and `ModNPC`. In either case there is no need to set the Asset reference to `null` in `Unload` or manually `Dispose` of the Asset.

```cs
public class ExampleHookProjectile : ModProjectile
{
	private static Asset<Texture2D> chainTexture;

	public override void Load() {
		chainTexture = Mod.Assets.Request<Texture2D>("Content/Items/Tools/ExampleHookChain");
	}
}
```

### On-Demand Asset Loading
When loading an asset on demand, modders should try to call `Request` once and store the resulting `Asset` in a field. This can be done with a null check.

```cs
public class ExamplePlayerDrawLayer : PlayerDrawLayer
{
	private Asset<Texture2D> exampleItemTexture;

	protected override void Draw(ref PlayerDrawSet drawInfo) {
		// Option A: Regular null check approach
		if (exampleItemTexture == null) {
			exampleItemTexture = Mod.Assets.Request<Texture2D>("Content/Items/ExampleItem");
		}
		// Option B: null-coalescing assignment operator approach
		exampleItemTexture ??= Mod.Assets.Request<Texture2D>("Content/Items/ExampleItem");
		
		// other code
		drawInfo.DrawDataCache.Add(new DrawData(
			exampleItemTexture.Value,
			// other code
		));
	}
}
```

As an alternative to the `if (texture == null)` check, modders can use `exampleItemTexture ??= Mod.Assets.Request<Texture2D>("Content/Items/ExampleItem");` if they are familiar with the [null-coalescing assignment operator](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-coalescing-operator) syntax.

Note that when using this approach, it would be required to set these fields to `null` if they are `static` so that they do not error when the mod is reloaded.

## Server Considerations
Modders should remember that the server does not load any assets. Most hooks that would deal with assets are not called on the server. Requesting assets on the server is fine, the operation will simply succeed as if the asset loaded, resulting in a dummy `Asset`. There is no need to gate code attempting to load assets with checks for `!Main.dedServ`.

# AssetRequestMode
By default, assets are loaded asynchronously. Any asset requested during mod loading will be loaded completely by the time mod loading has completed. Asynchronous loading allows the computers to work on multiple things at once, allowing mods to load more quickly. Any asset requested during gameplay will be unloaded for at least a frame. Depending on the size of the asset, it could be unloaded for a few frames, but users would likely not be able to notice. For the majority of mods, this is the desired and intended behavior. 

There are situations where an asset might need to be loaded immediately. The most common usage of this is in user interface code, specifically user interface code using `UIElement`/`UIState` classes not manually drawn user interface code. In user interface code, the dimensions of some `UIElement` classes might be initialized to the dimensions of a corresponding `Asset<Texture2D>` instance. In this situation, the texture will be seen as a 1x1 image and the resulting user interface will be incorrectly laid out. One way this issue can be avoided is by requesting textures during mod loading and only initializing the `UIState` during gameplay, but many find it easier to fully initialize the `UIState` during mod loading.

To avoid the 1x1 texture issue, modders can pass in `AssetRequestMode.ImmediateLoad` into the `Request` method as the 2nd argument:

```cs
Asset<Texture2D> buttonTexture = ModContent.Request<Texture2D>("ExampleMod/UI/Button", AssetRequestMode.ImmediateLoad);
UIImageButton button = new UIImageButton(buttonTexture);
```

Do note that immediately loading a texture is usually not required in other situations, especially not for assets requested during mod loading that only need to be used in-game. Modders with special considerations may wish to do additional profiling to determine the most suitable approach.

# Using Assets
After requesting an `Asset`, it can be used. Note that the asset data might not technically be loaded yet for assets requested in-game, but the design of the asset system allows safely working with assets that have not loaded if used correctly.

## Asset.Value
We use `Asset.Value` to access the asset. Modders should strive to use (store) the `Asset` class wherever possible, and only access the contained data at the last possible moment. 

For example, instead of storing a `Texture2D sprite` and calling `spriteBatch.Draw(sprite)`, store an `Asset<Texture2D> sprite` and call `spriteBatch.Draw(sprite.Value)`.

For `Asset<Texture2D>`, it is a good idea to use the `.Size()` method to safely access the dimensions of the texture.

If `Asset.Value` is accessed while the asset is still loading, `null` will be returned. For `Asset<Texture2D>`, however, a transparent 1x1 texture will be returned. This dummy texture allows modders to write code without worrying about a texture being unloaded. For most usages of `Asset<Texture2D>` the dummy texture fallback should work perfectly well, the texture will potentially just not draw for a split second as the texture finishes loading. 

## Asset.IsLoaded
Use `Asset.IsLoaded` to check if the asset has finished loading.

## Asset.Wait()
The `Asset.Wait()` method can be used to force a texture previously requested to load immediately. 

# Miscellaneous
## AssetRequestMode.DoNotLoad
Do not use `AssetRequestMode.DoNotLoad`, it is not suitable for modded usage. Terraria uses this to populate the `Terraria.GameContent.TextureAssets` fields with `Asset<Texture2D>` entries that will be loaded only when needed. This usage requires Terraria code to utilize helper methods such as `Main.LoadItem/LoadNPC/LoadProjectile` to work properly.

## Vanilla Code Adaption Considerations
If you copy code from Terraria that uses an `Asset`, you might run into issues with the assets behaving differently. This discrepancy is due to behavioral differences between `ModContent.Request` when called from modded code vs Terraria code. To fix these issues, be sure to load the asset fully before using it or add additional checks for if the asset is not loaded yet.

## Creating Asset from bytes (AssetRepository.CreateUntracked)
Some mods need to generate assets dynamically, such as creating a `Texture2D` by drawing to a `RenderTarget2D`. This process will result in a `Texture2D`, but an `Asset<Texture2D` might be expected by other code elsewhere in the mod. Modders can use the `AssetRepository.CreateUntracked` method to create an `Asset` from the asset bytes directly. The resulting `Asset` is "untracked" in the sense that it can not be retrieved by name via `ModContent.Request`, so storing the result is required.