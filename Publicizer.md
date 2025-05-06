Publicizes tModLoader.dll and any other reference you want.

Requires Krafs Publicizer, which is easily added to your .csproj like this:

Requires launching via Visual Studio (do not launch game normally and compile your mod via the in-game compiler).

```
<ItemGroup>
   <PackageReference Include="Krafs.Publicizer" PrivateAssets="true" Version="2.2.1" />
   <Publicize Include="tModLoader" IncludeVirtualMembers="false" IncludeCompilerGeneratedMembers="false" />
</ItemGroup>
```