# Welcome

Welcome to the Mod Helper wiki!

This wiki aims to explain how to get started with this mod and get you to your goal, making modding faster and more efficient.

# Getting Started

### Use with CheatSheet, Heros Mod, DragonLens

Mod Helper integrates well with other mods. Simply open the hotbar in your choice of mod and the features Mod Helper offers will appear as clickable buttons.

For example, using Heros Mod with Mod Helper

![image](https://github.com/user-attachments/assets/40729910-57eb-4b73-a4ae-94454af1e3f9)

### Regular use

To use as a standalone mod, it works by collapsing and expanding a hotbar in the bottom of the screen and then use the features as you see fit.

# Features

Mod Helper offers a vast amount of features:

🔹Reload 

🔹Publicizer

🔹Main Menu Improvements

🔹Exception Menu Improvements

🔹Debug Text

## Reload

Choose the mods you wish to reload in the Config, and modify settings to your liking:

![image](https://github.com/user-attachments/assets/9e481be3-6b42-4896-b4dc-1b494fd04087)

Then click the Reload (green) button to refresh the selected mods!

### Multiplayer Reload

To test changes in multiplayer, follow these steps:

1. Start a second client using `C:\Program Files (x86)\Steam\steamapps\common\tModLoader\start-tModLoader.bat`

2. Join a multiplayer world with the first client using the "Host Multiplayer" option from the main menu.

3. Join a multiplayer world with the second client using the "Join Multiplayer" option from the main menu.

4. Use the "Reload" option (two red icons on the first client). This reloads both clients simultaneously and re-enters the world for you! 

## Publicizer

Publicizes tModLoader.dll and any other reference you want.

Requires Krafs Publicizer, which is easily added to your .csproj like this:

```
<ItemGroup>
   <PackageReference Include="Krafs.Publicizer" PrivateAssets="true" Version="2.2.1" />
   <Publicize Include="tModLoader" IncludeVirtualMembers="false" IncludeCompilerGeneratedMembers="false" />
</ItemGroup>
```

## Main Menu Improvements

Offers quick navigation to reduce waiting time

![image](https://github.com/user-attachments/assets/97cfc970-0191-48a4-8630-69f5d0510cba)

## Exception Menu Improvements

![XeTf3KX](https://github.com/user-attachments/assets/e72b2334-882f-4285-b8b2-ab37e3fa629f)









