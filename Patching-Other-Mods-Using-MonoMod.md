___
[New to IL editing? Read our other guide about IL editing first, click here!](Expert-IL-Editing)
___

# Introduction
This guide will explore the use of MonoMod to patch the code of other mods - a very useful tool for compatibility reasons, as well as a means to allow your mod to better interact with others. Using this, you are essentially given complete freedom of choice as to what changes you wish to make. It involves using techniques that will be familiar to experienced modders - `On` and `IL`, and I recommend trying it with vanilla before moving on to other mods, so you get a grasp of how it works. The expert IL guide can be found [here](https://github.com/tModLoader/tModLoader/wiki/Expert-IL-Editing).

# Word of Warning
Note that the third rule of the Mod Browser outlines that: **Your mod will not do anything else deemed illicit, inappropriate, or harmful.
(Yes, we check the decompiled source of mods from time to time. If your code is obfuscated to prevent easy checking we may ban you if we decide to.) This also includes irresponsible use of reflection, Cecil, or other code that prevents harmonious mod coexistence.** This means that it is prohibited to use any of the techniques mentioned in this guide to deliberately prevent another mod from working, or otherwise compromise it. If you do, we will find out and you will be banned from the browser. There are some exceptions, for example deliberately disabling/alter a mechanic because it would crash the game etc. But don't play around!

# Prerequisites

## Mod Extraction
If you are going to be IL editing specifically, then the prerequisites for that are identical to those mentioned in the IL guide (linked above). However, as we are editing other mods, there are also a few more things that need to be done.

In order to make changes to another mod, we first need acquire its `.dll` file, as we cannot make changes without knowing what to target. The simplest way to do this is by extracting a mod in-game:

<p align="center">
  <img width="50%" height="50%" src="https://i.imgur.com/VKuDY6a.png">
  <img width="50%" height="50%" src="https://i.imgur.com/TVwOPO6.png">
</p>

However, if this doesn't yield anything, using this fork of [ILSpy](https://github.com/steviegt6/ILSpy) allows `.tmod` files to be opened and extracted. After decompiling a `.dll` in ILSpy, its C# code can be saved (`File > Save Code`) for later viewing, and the IL can be viewed in ILSpy. You will need to do this with the mod's `.dll` file regardless of how it was acquired.
___
### Caution:
ILSpy must be used strictly for viewing purposes in most cases, as the license of the mod it is used on must be respected. If a mod does not have a visible license, it is All Rights Reserved.
___

Lastly, if you want access to the classes contained within another mod (primarily for writing `On` hooks), then you will need to add the mod's `.dll` as a dependency to your project. Note that this is **not** the same as having a strong reference to another mod; it simply allows the compiler to resolve any references to classes from that mod.

In VS, you can easily add a dependency by right-clicking `Dependencies` underneath your mod's `.csproj` in the solution explorer, clicking `Add Project Reference`, `Browse`, and selecting the mod's `.dll` in the file explorer. The mod in this guide will have `CalamityMod.dll` added as a reference to allow types from that mod to be resolved.

If you add a mod's `.dll` as a reference, you either need to add it as a strong reference or as a weak reference (read about both of these [here](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content)). This guide will add Calamity (the mod I will be using as an example) as a weak reference (`weakReferences = CalamityMod` in `build.txt`), as when using `On` to apply patches a weak reference is required\*, and for `IL` it is recommended so that less reflection is required.

<sup>\* It is required in any case where you need to reference types from the target mod. This technically isn't always, as a `static` method whose parameters are only types not from the target can be patched without needing to reference the mod, but this doesn't apply to 99% of use cases.</sup>

## Defensive Design

You cannot always assume that the mod you're targeting will be loaded, unless your mod confers a strong reference to it (i.e., it is in your mod's `modReferences` list in `build.txt`). As a result, when using weak references or none at all, your code must be written such that it won't crash if the target mod is not enabled.

To start off, let's create a `ModSystem` class responsible for handling cross-mod changes to Calamity, making use of defensive features:

```cs
using Terraria.ModLoader;

namespace CrossmodTest;

public class CalamityCrossmodSystem : ModSystem
{
    public override void Load()
    {
        if (!ModLoader.HasMod("CalamityMod"))
        {
            return;
        }

        ApplyOnEdits();
        ApplyILEdits();
    }

    [JITWhenModsEnabled("CalamityMod")]
    private void ApplyOnEdits()
    {
    }

    [JITWhenModsEnabled("CalamityMod")]
    private void ApplyILEdits()
    {
    }
}
```
The notable features include the `[JITWhenModsEnabled("CalamityMod")]` attribute on each method. This prevents the JIT compiler from attempting to resolve the references in these methods unless Calamity is enabled, which prevents a [JIT Exception](https://github.com/tModLoader/tModLoader/wiki/JIT-Exception) from occurring if Calamity is not loaded. Additionally, we check if Calamity is enabled using `ModLoader.HasMod` before attempting to apply patches.

# Using `On`

One of the first things you might notice when trying to patch another mod is that, unlike with patches targeted at vanilla, there are no `On_X` or `IL_X` classes that provide events to apply your patches with. This is because these are pre-generated and supplied by the dependency `MMHook_Terraria.dll`. Additionally, if you are familiar with how `On` typically works, this might seem like an obstacle as there are no `orig_X` delegates that you can use as the `orig` parameter in your hook. Firstly though, let's decide on a change to make. 










### Example 2: Modifying other mods using `IL` editing
IL editing is the next step up from `On` hooking, and it creates almost complete freedom - a modder who can use IL well is able to do almost anything. However, as a trade-off, it is more complex and harder to understand. You must at least have knowledge of how stacks work ([this](https://en.wikipedia.org/wiki/Stack_(abstract_data_type)) article can help), and without being able to read and understand the code of what you are trying to edit, you will fail.

Once again, let's select a method that we'd like to IL edit. I'm going to choose Calamity's lava geysers, with the aim of preventing them from occurring at all. Let's go back to our Mod class. Upon identifying which method controls the geysers, we can hook our IL edit method onto it:

![](https://i.imgur.com/gr758f0.png)

The autocomplete here is identical to `On` hooking, in that it will generate a method with a body that throws a `new NotImplementedException();` - however, the parameters are different. All IL edits will only have one parameter, an `ILContext`. Knowing what it is doesn't particularly matter, but in short it simply gives our `ILCursor` object the correct context. Let's begin by creating that `ILCursor`, as you always should:

![](https://i.imgur.com/TvcQFea.png)

This code instantiates a new `ILCursor` object in the context of the method we wish to edit. Although single-character variable names are usually not good convention, cursor objects usually use them. As you can see, I have also changed the name of the method containing our IL code to make it more readable.

In order to successfully IL edit, you need to be able to view the instructions. This is done by opening the mod dll of the mod you wish to edit in dnSpy and changing the mode from C# to IL. Select the desired method on the drop-down menu on the left to view its IL code.

Now that we have a cursor, the next step is to position the cursor in the correct position such that we can emit our instructions. After examining the `NearbyEffects` method's IL code, we can find this:

![](https://i.imgur.com/JNupHTZ.png)

654 is the `ProjectileID` that represents the geyser fire, and in this instruction, the value is being pushed onto the stack - the instruction `LdcI4` represents an `int32` being pushed. To move the cursor, you should always attempt to use defensive programming such that it's not going to conflict with other possible edits or crash users' games if it does not work. `TryGotoNext` is a good method to use:

![](https://i.imgur.com/ONT0v9c.png)

This is a lot to unpack, so let's work through it slowly. Firstly, we attempt to move the cursor to an instruction that matches our predicate. The predicate is indicated by the lambda operator, `i => i.MatchLdcI4(ProjectileID.Geyser)`. This predicate will look for the instruction where an OpCode of LdcI4 is present, and its value is 654. If the instruction matches the predicate, the cursor will stop and return true. However, if it returns false, meaning it cannot find the instruction that matches the predicate, then it will execute our failsafe - logging the failure and safely exiting the method.

Due to this, we can assume that in any code that runs after the if statement, the cursor will be in the correct position. As those reading should know, stacks have 2 principal actions: push and pop. Our goal here is to pop 654 off the stack, and push onto it a value that will cause a projectile to not spawn when used as a type parameter in a `NewProjectile` call; in this case 0. Let's add some code that will do that for us:

![](https://i.imgur.com/7qmRTG9.png)

In our new code, the cursor index is first incremented by 1, which will move it directly in front of the 'push 654' instruction. Next, we will pop the value 654 off the stack. `OpCodes` are crucial, as they tell the computer what you are actually doing to the stack. The full OpCode documentation can be found [here](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes?redirectedfrom=MSDN&view=netcore-3.1#fields). For small edits like these, you will only need simple instructions. More complex actions such as branching will only be required on larger edits. 

Now that we've removed 654 from the stack, we can push our own value in place of it, since the code still expects a value. If you remember from before, the value pushed used the instruction `LdcI4`, which we know is for an `int32`. Therefore, we need to push our new number on using the same OpCode:

![](https://i.imgur.com/idEomMZ.png)

And now, we should be finished! To confirm, let's test it ingame. Geyser projectiles only spawn in the underworld with Calamity's deathmode enabled, but they're fairly frequent, so let's see if any spawn:

![](https://i.imgur.com/IZnG5V8.png)

As expected, none spawned with the edit active. Usually, a lot of debugging is necessary before IL edits will work, as they often do not, the first time. Errors thrown by it are almost meaningless, and so your best chance if you are stuck is asking somebody else, or attempting to use a different approach such as the simpler `On`.

### Alternative patch setup methods
If you don't want to use an external dll for patching, you can use `HookEndpointManager` method, which is described [here](https://github.com/tModLoader/tModLoader/wiki/Detouring-and-IL-Editing-using-HookEndpointManager). Note that it requires more Reflection knowledge.

### Addendum
In rare cases, the method you want to IL edit may not be in any namespaces. This could happen under certain conditions like the method being private, or you may not want your mod to depend on strong referencing other mods. If this happens, you can still IL edit using events and reflection, which I will give an example for below.

### Bonus Example: `IL` editing using only weak references and reflection
Here, I'll show an example of how one could apply an IL patch without having to strong reference a single thing. Principally, this is achieved by using reflection to get a `MethodInfo` from another mod's type, which we can then use to apply our patches to. I'll make a new mod file for this, simply to make it easier to identify what we are doing:

![](https://i.imgur.com/83UOtpw.png)

The method we are targeting in Calamity is called `Limits` internally, so I have named the `MethodInfo` object the same thing. It's null to start off with, as this lets us check whether we were actually able to find the method. In order to get this method, we must first get the type that it is present in. In order to do this, we must get the Calamity mod's `Assembly`, because it will contain, among other things, a list of every type present in the assembly. Let's add that to our code:

![](https://i.imgur.com/zgq2eKG.png)

This is quite a substantial addition of code, so let's analyse it. Firstly, we declare a variable of type `Type` and name `calamityPlayerMiscEffects`, which will represent the class of that name from Calamity. Next, we get the `Assembly` object mentioned from before, by assigning it to `Calamity.GetType().Assembly`. `Calamity` is the `Mod` variable that represents our weak referenced mod, and `GetType()` will return its type. We can then use the `Assembly` property to get the assembly, which contains a list of all the types.

Once we have the assembly, the `foreach` statement will iterate through `Assembly.GetTypes()`(`GetTypes()` returns a `Type[]` containing all the types in the assembly). When it hits a type with the name of the Calamity class in question, we will assign our previously null type variable the value of that type.

Lastly, we have prepared an if statement that checks if our type is not null, so that we can extract a method from it - let's do that now:

![](https://i.imgur.com/mHKPVoq.png)

This is quite a simple piece of reflection, and what it will do is get a method of name `Limits` from out type, that matches our `BindingFlags` binding attributes. In this case, the method is static and private, so we used `BindingFlags.Static` and `BindingFlags.NonPublic`. Now that we have the `MethodInfo` object, we can check if it is not null and then apply the patch using an `ILContext.Manipulator` event. I'll write one up now:

![](https://i.imgur.com/0j6NVl5.png)

Here's our event, but oh dear! It looks as though we have an error. Mouseovering it in VS will show us this: 

![](https://i.imgur.com/doHSrdP.png)

Ah, this makes sense. Our `MethodInfo` object is not static, which means we require an object reference. Let's fix this by changing our declaration of the object to make it static:

![](https://i.imgur.com/i0QMlgz.png)

As expected, the error has now disappeared. We're almost finished now! All that is required is to apply our patch by hooking our IL method onto our event, which is very simple indeed. Simply do `ModifyLimits +=`, which will prompt the insertion of an IL hook. Follow the same instructions as the IL example above to use it. Using the `+=` operand will call the `add` part of the event, while `-=` will call `remove` - useful for unloading it if you so choose. Let's see how this is done, then:

![](https://i.imgur.com/4njH0sL.png)

Now, you can IL edit as you normally would! Reflection is an incredibly powerful tool, as shown here, to branch out and deepen your mod's interactions with other mods - the sky is the limit.