# Mod Call

If you want to add more tools to Mod Reloader, you've come to the right place. 

Mod Reloader provides support for `Mod.Call`, see the wiki for more info.

# Preview

![image](https://github.com/user-attachments/assets/f0ef4cd9-04c9-4078-b135-f94feb6f97c3)

# Steps

1. Extract the .dll file from ModReloader. You can find instructions on the wiki on how to do this.

2. Place the .dll file in your lib folder in your mod. 

3. Add a reference to the dll in your `.csproj`

4. See the following class for an example integration. Change with your own name and actions for the button as desired.

```
using System;

[JITWhenModsEnabled("ModReloader")]
public class ExampleModReloaderButtonIntegration : ModPlayer
{
    public override void OnEnterWorld()
    {
        if (ModLoader.TryGetMod("ModReloader", out Mod MR))
        {
            MR.Call(
                "AddButton",
                "Example", // name
                new Action(() => Main.NewText("Example")), // action
                Ass.DragonLensToolIcon, // asset
                "Example tooltip" // tooltip
            );
        }
    }
}
```
