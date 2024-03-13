# Overview
In tModLoader, we use the `Asset` class to work with assets such as textures (`Texture2D`), shaders (`Effect`), fonts (`DynamicSpriteFont`), and sounds (`SoundEffect`). The `Asset` and `AssetRepository` classes provide on-demand (asynchronous) loading and resource pack support.

This guide shows how to work with the asset system for optimal performance and compatibility.

# General Guidelines
This section is a quick overview of various best practices. See the later sections for more details on each of these topics.    

**Store the Asset reference, not the contained data class:** You should always be working with the `Asset` class directly up until the contained data needs to be used. 

**Avoid requesting assets every frame:** You should strive to only request an asset once and store the reference in a field. This can be done on-demand via a null check or during mod loading.

**Avoid using `AssetRequestMode.ImmediateLoad`:** Loading assets with `AssetRequestMode.ImmediateLoad` is inefficient and unnecessary in most situations. Read the sections below to learn when it might be needed. 

# Retrieving Assets
The `ModContent.Request` method can be used to request any asset from any mod or Terraria, but there are other options that might slightly reduce code repetition. When using the `Request` method, the `Type` of the asset is passed in as a generic argument. For example, `ModContent.Request<Texture2D>(pathHere)` requests a texture (`Texture2D`) with the path specified. `ModContent.Request<Effect>(pathHere)` would do the same but for a shader (`Effect`) asset.

## Assets contained in the Mod
To load an asset contained in the current mod, simply call the `Assets.Request` method on the `Mod` class. Any `ModType` class will have access to the `Mod` instance via the `Mod` property, so `Mod.Assets.Request` would be written. Other classes not inheriting from `ModType` can use `ModContent.GetInstance<ModClass>()` to access the `Mod` instance. Alternately, the `ModContent.Request` method can be used if the modder provides the `ModName` as part of the asset path. 

Requesting an asset during mod loading, such as in a `ModType.Load` method, is a good idea as it will cause errors to be thrown right away rather than during gameplay. This allows the mod maker to fix typos and other asset related errors more quickly.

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

# AssetRequestMode
By default, assets are loaded asynchronously. Any asset requested during mod loading will be loaded completely by the time mod loading has completed. Asynchronous loading allows the computers to work on multiple things at once, allowing mods to load more quickly. Any asset requested during gameplay will be unloaded for at least a frame. For the majority of mods, this is the desired and intended behavior. 

There are situations where an asset might need to be loaded immediately. The most common usage of this is in user interface code, specifically user interface code using `UIElement`/`UIState` classes not manually drawn user interface code. In user interface code, the dimensions of some `UIElement` classes might be initialized to the dimensions of a corresponding `Asset<Texture2D>` instance. In this situation, the texture will be seen as a 1x1 image and the resulting user interface will be incorrectly laid out. One way this issue can be avoided is by requesting textures during mod loading and only initializing the `UIState` during gameplay, but many find it easier to fully initialize the `UIState` during mod loading.

To avoid the 1x1 texture issue, modders can pass in `AssetRequestMode.ImmediateLoad` into the `Request` method as the 2nd argument:

```cs
Asset<Texture2D> buttonTexture = ModContent.Request<Texture2D>("ExampleMod/UI/Button", AssetRequestMode.ImmediateLoad);
UIImageButton button = new UIImageButton(buttonTexture);
```

Do note that immediately loading a texture is usually not required in other situations, especially not for assets requested during mod loading that only need to be used in-game. Modders with special considerations may wish to do additional profiling to determine a suitable approach.

# Using Assets
After requesting an `Asset`, it can be used. 

### Asset.Value
Modders should strive to use (store) the `Asset` class wherever possible, and only access the contained data at the last possible moment. 

For example, instead of storing a `Texture2D sprite` and calling `spriteBatch.Draw(sprite)`, store an `Asset<Texture2D> sprite` and call `spriteBatch.Draw(sprite.Value)`.

For `Asset<Texture2D>`, it is a good idea to use the `.Size()` method to safely access the dimensions of the texture.


# WIP