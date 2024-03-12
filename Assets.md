# Asset Class
In tModLoader, we use the `Asset` class to work with assets such as textures (`Texture2D` class), shaders (`Effect` class), fonts (`DynamicSpriteFont` class), and sounds (`SoundEffect` class). The `Asset` class and corresponding systems facilitate many features of the game such as texture packs and on-demand (asynchronous) loading.

Modders should strive to used the `Asset` class wherever possible rather than using the contained data class directly. For example, modders should store references to `Asset<Texture2D>` rather than `Texture2D`. The rest of this guide shows how to work with the asset system for optimal performance.

### Asset.Value
To use the data contained within the `Asset` class, such as in a call to `Main.spriteBatch.Draw`, access the data via the `.Value` property:

```cs
Main.spriteBatch.Draw(chainTextureToDraw.Value, ...);
``` 

For `Asset<Texture2D>`, it is a good idea to use the `.Size()` method to safely access the dimensions of the texture.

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
Loading assets from other mods or Terraria is the same process as loading from your own mod, it just requires retrieving the Mod instance or adding the mod name to `ModContent.Request` calls. It is usually simplest to just type out the full path for `ModContent.Request` rather than deal with accessing the `Mod` classes of other mods. For Terraria assets, `Terraraia/` will be added to the path. Note that Terraria assets follow their path from the Contents folder in the install directory. Also note that most Terraria textures are already loaded into the `Terraria.GameContent.TextureAssets` class and can be used directly rather than loading a separate `Asset`. Many of these require calling special methods such as `Main.LoadItem` or `Main.LoadNPC` to fully load, however, as they might not yet be loaded.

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

# WIP