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

![](https://imgur.com/XVRbD1b)

However, if this doesn't yield anything, using this fork of [ILSpy](https://github.com/steviegt6/ILSpy) allows `.tmod` files to be opened and extracted. After decompiling a `.dll` in ILSpy, its C# code can be saved (`File > Save Code`) for later viewing, and the IL can be viewed in ILSpy. You will need to do this with the mod's `.dll` file regardless of how it was acquired.
___
### Caution:
ILSpy must be used strictly for viewing purposes in most cases, as the license of the mod it is used on must be respected. If a mod does not have a visible license, it is All Rights Reserved.
___

## Defensive Design

Unless your mod confers a hard dependency on the mod you are editing (i.e., it is in your mod's `modReferences` list in `build.txt`), then you cannot always assume that the target mod will be enabled, and so your code must be written defensively in order to prevent crashes if the target mod is not enabled. This guide will assume that there is no hard dependency in place.

# Using `On`


![](https://i.imgur.com/XXp8JDC.png)

As you required the mod's dll to get the MMHook one, you will be able to view its source code. You can open the dll in [ILSpy](https://github.com/icsharpcode/ILSpy) and do `File > Save Code` to save a copy of the source. If you are IL editing, you can do the same thing with [dnSpy](https://github.com/0xd4d/dnSpy) to inspect IL code. Now that you have the source code, it's time to choose what you want to change. I have no particular goal in mind here, so I'll just pick something at random - let's say we want our mod to stop the Roxcalibur from spawning and replace it with the merchant NPC, if certain conditions are true.

You should have already found the method you desire, and noted its name, class and namespace. VS autocomplete can now do most of the work for us. Type in `On.` and it should bring up a list of namespaces. You can then simply type and navigate to the one you want. Once you've found the exact method you'd like to hook, type `+=` and VS will bring up a prompt to automatically generate a method. Press `TAB` to insert it:

![](https://i.imgur.com/4MCov6h.png)

The auto generated method should resemble this - the body containing only a `throw new NotImplementedException();`:

![](https://i.imgur.com/coyNORY.png)

The parameters of the method will always contain an `orig`, which is short for 'original' and represents the original method. Instance methods will also have a `self` object that represents their instance, although the method I am hooking does not have one, as it is static.

The name `WorldGenerationMethods_PlaceRoxShrine` is a little long-winded, so let's rename it to something simpler - `RoxShrinePatch`. Let's also add a boolean that controls whether we touch the method:

![](https://i.imgur.com/r4c6gbc.png)

Obviously, under real circumstances, this bool would not simply be set to true in our class - something else would likely control it, but this is just an example. Now let's add some more code to our method:

![](https://i.imgur.com/UPzGvhr.png)

The `orig()` call is extremely important here. As orig represents the original, we are going to simply call the original method if we are not applying the patch. If you do not intend to outright stop the method you hook from calling - **always remember to call orig!** Here, orig does not require any parameters, but you will need to supply the correct parameters with other methods (treat it as calling the `base` of a tML hook). If the return type of the method you hook is not void, you will need to write `return orig(...)` instead of simply calling it.

Now, you could write anything you wanted in the body of `if (doPatch)`, and it would execute when Calamity calls this method. As an example, I'll make it spawn a town NPC where it would normally spawn the Roxcalibur. To do this, I'll simply copy the code from Calamity and replace the tile placement with an NPC spawn. This is known as a method swap - because you are replacing a method with your own version of it.

Upon pasting the code in, it is likely that you may see errors; this is when you may realize it is a good idea to strong reference the mod you are editing, as reflection can be nasty.

![](https://i.imgur.com/yKyhlNq.png)

Due to my use of strong references, I can simply add a using directive to fix it. Once you have identified the exact code you want to change, it is simply a matter of replacing it. Luckily for us, this method is very small and it is easy to read, but some other methods are gargantuan and as a result, IL would be easier.

Aha! here's the line in question:

![](https://i.imgur.com/9r9bw0D.png)

Now that we've found it, commenting it out and replacing it was easy to do. Note that the coordinates for the NPC spawn were multiplied by 16, as we wish to convert from tile coordinates to world coordinates (see the [coordinates guide](https://github.com/tModLoader/tModLoader/wiki/Coordinates) for more details). The rest of the code is simply copied from the guide's spawning code in vanilla. Now that we're finished, let's build and run the mod, and generate a world to test out our changes. I'll use the Worldgen Previewer mod to watch the generation in real time.

And here it is! As expected, the merchant was spawned with the same conditions as the Roxcalibur shrine:

![](https://i.imgur.com/EFlh2YT.png)

The code was relatively simple, too - it only involved a small amount of [vanilla adaption](https://github.com/tModLoader/tModLoader/wiki/Advanced-Vanilla-Code-Adaption) and copying from the source of the mod in order to enact our method swap.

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