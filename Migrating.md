## GUI build issues

### Error `MSB3822`

> 非字串資源在執行階段需要 System.Resources.Extensions 組件，但在這個專案的參考中找不到它。 \
> Non-string resources require the System.Resources.Extensions assembly at runtime, but it was not found in this project's references.

See <https://github.com/dotnet/msbuild/issues/5787>, adding reference to `System.Resources.Extensions` fixed it.
```xml
<ItemGroup>
	<PackageReference Include="System.Resources.Extensions" Version="6.0.0" />
</ItemGroup>
```

### Error `MSB3823`

> 非字串資源需要屬性 GenerateResourceUsePreserializedResources 設定為 true。 \
> Non-string resources require the property GenerateResourceUsePreserializedResources to be set to true

See <https://github.com/dotnet/msbuild/issues/4704>, adding `GenerateResourceUsePreserializedResources=true` property fixes it.
```xml
<PropertyGroup>
	<GenerateResourceUsePreserializedResources>true</GenerateResourceUsePreserializedResources>
</PropertyGroup>
```